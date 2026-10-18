A tunnel forwards a TCP port over SSH. The cases below are grouped by who runs the SSH server: if you run it, the whole configuration is yours to change; if a vendor runs it, you work with the access they grant.

## Where the tunnel runs

The SSH connection is opened by the engine, from the engine host. The Administrator only configures, starts, and monitors tunnels. No traffic passes through the workstation you are sitting at.

```
Local forward (-L)

  engine host                                    SSH server     target network
  channel TCP Sender ──► 127.0.0.1:6661 ══SSH══► sshd ────────► hl7.internal:6661

Reverse forward (-R)

  engine host                                      SSH server             partner network
  channel TCP Listener ◄── 127.0.0.1:6662 ◄══SSH══ 10.20.30.40:6662 ◄──── partner app
```

The engine dials outbound in both directions, so a reverse forward needs no inbound firewall opening on the engine host.

Three consequences. `127.0.0.1` in a local forward is the engine host's loopback, reachable by channels and not by your workstation. The engine host is what needs outbound access to the SSH server, so reaching that server with `ssh` from your laptop proves nothing. **Key File Path** is a path on the engine host's filesystem. Test Connection runs server-side for the same reason: its DNS, TCP, and host-key results are the engine's view of the network, not yours.

## Choosing the bind address

The two directions take opposite defaults.

On a **local** forward, use `127.0.0.1`. The consumer is a channel inside the same engine, so a wider bind exposes the forwarded port to every host on the engine's network. Test Connection warns when a local forward binds a non-loopback address.

On a **reverse** forward, loopback is usually wrong. The application that needs the forwarded port runs elsewhere on the network, not on the SSH server, so a loopback bind is reachable by nothing. Bind the SSH server's address on the segment the consumer lives on. There is no warning for this, by design. The plugin defaults a new forward to `127.0.0.1` regardless of direction, so expect to change it here.

Configure the specific address even though the server may not honor it, for the reasons below. It records which segment the forward serves, rather than leaving you to read the server's interface list. It is not a security control: whether it takes effect is the server's decision.

## What the SSH server has to allow

A reverse forward needs two directives in the server's `sshd_config`, plus an sshd restart to pick them up.

- **`AllowTcpForwarding yes`.** This is OpenSSH's own default, but hardened baselines routinely disable it, so it is often the first blocker.
- **`GatewayPorts`** set to something other than the default. The default `no` permits a loopback bind only, and the application connecting to the forwarded port almost never runs on the SSH server itself, so it leaves you with a tunnel that tests clean and receives nothing.

Expect `GatewayPorts yes`, since that is what a sysadmin handed this ticket sets. It forces every remote forward to the wildcard address, so the address you configured is discarded and the listener comes up on every interface the server has. Neither substitution is reported: `no` narrows your bind, `yes` widens it.

`clientspecified` is the only value that honors a client-chosen address. It is a larger request, since it lets anyone with forwarding rights choose the address, and bounding it means pairing it with `PermitListen`. Worth asking for when one bastion serves several segments and which one you land on matters.

If the exposure of that listener matters, control it where it is enforced: the SSH server's firewall, its network position, or `PermitListen`.

Check what was bound once the tunnel is up:

```
ss -lnt | grep :6662
```

A `0.0.0.0` where you configured a specific address means `GatewayPorts yes`. Test Connection cannot report this. Its "server granted remote listen" message echoes the address you requested, not the one sshd bound, and the SSH protocol's reply to a forward request carries only a port, and only when the client asked for port 0.

## When the server shuts the engine out for a while

OpenSSH 9.8 and later penalise a client address for failed logins (`PerSourcePenalties`, on by default). Once an address's penalties pass 15 seconds, sshd drops every new connection from it until they run out, up to the server's maximum, 10 minutes by default. The engine is one address, so every tunnel to that server is refused until then, reconnects included. Tunnels already connected stay up and keep carrying traffic.

Testing by hand is what sets it off. A Test Connection with a wrong password counts twice: once for the password, and once for its host-key check, which connects as a user that does not exist. Two failed tests in a row were enough. Fetching the host key counts the same way: four fetches in a row were enough. A saved tunnel with a wrong password, retrying on its own, did not set it off, because its retries are far enough apart for the penalty to run out in between.

A refused tunnel shows only `connection is closed by foreign host`, because that is all the server sends. If it appears right after failed tests, wait for the penalty to run out and try again. On the server, sshd logs `activating ipv4 penalty` and `drop connection ... penalty` for the engine's address. If the engine's address should never be penalised, the server's admin can add it to `PerSourcePenaltyExemptList`.

Measured against OpenSSH 10.3 with its default settings, on Open Integration Engine 4.6.0 with plugin 1.1.0.

# You run the SSH server

You control a bastion, jump host, or edge server, and the engine reaches through it into a network it cannot address directly.

## 1. A database with no public endpoint

The engine needs a database that only listens inside a private subnet or VPC. Put a bastion in the subnet and forward to it, rather than giving the database a public endpoint and allowlisting the engine's address.

Local forward `127.0.0.1:3306` to `mysql.internal:3306`. The Database Reader or Database Writer connector points at `localhost:3306`.

## 2. A cloud-hosted engine reaching on-prem systems

The engine runs in AWS or Azure. The LIS, RIS, or EHR interface lives on-prem behind a firewall, with one SSH server exposed at the edge. Add a local forward per on-prem port. The tunnel is scoped to the ports you configure rather than joining the two networks.

## 3. An engine in the DMZ reaching the core network

The firewall permits SSH from the DMZ to the core network and little else. Forward what the channels need: LDAP on 636, SMTP on 587, an internal REST API. Each new destination is a forward you add in the Administrator rather than a firewall change request.

## 4. A service that only listens on loopback

Some applications bind `127.0.0.1` exclusively: an admin API, a local FHIR facade, a management port. No firewall rule reaches those, because the service is not listening on an address the network can route to.

SSH to that host and forward to its own loopback. Local forward `127.0.0.1:8080` to `127.0.0.1:8080`, where the destination resolves on the SSH server.

## 5. Reaching the Administrator when the engine has no inbound access

The engine sits in a segment that accepts no inbound connections, so you cannot reach its Administrator port from where you work. A reverse forward publishes it on a server you can reach.

Reverse forward binding the SSH server's management-segment address on 8443 to `127.0.0.1:8443` on the engine host. Administrators connect to the SSH server on that port.

`GatewayPorts yes` widens that bind to every network the SSH server can see, whatever address you configure. This is the case to spend the ask on `clientspecified` and `PermitListen`, or to put the listener behind the server's firewall.

You also need the Administrator to create the tunnel in the first place, so configure it before the engine moves into the restricted segment, or set it up from the engine host.

## 6. A partner SFTP reachable only from your bastion

The partner allowlists your bastion's address, not the engine's. Local forward `127.0.0.1:2222` to `sftp.partner.com:22`, with the File Reader or File Writer connector's SFTP settings pointed at `localhost:2222`.

# A vendor or partner runs the SSH server

They issue you credentials. You configure the engine side and work within the forwarding policy their server enforces.

## 7. An HL7 or MLLP endpoint behind their bastion

The vendor gives you an SSH account, and their interface engine sits on their internal network. Local forward `127.0.0.1:6661` to `hl7.vendor.internal:6661`, with a TCP Sender pointed at `localhost:6661`.

## 8. A vendor pushing into your channel listener

The vendor needs to send you messages without you opening an inbound firewall port. The engine dials out to their SSH server, which listens on a port there and carries connections back to your channel's TCP Listener.

Reverse forward binding the vendor SSH server's own address, say `10.20.30.40:6662`, to `127.0.0.1:6662` on the engine host. Your perimeter stays closed inbound.

Settle the server side with the vendor first. They need `AllowTcpForwarding` and `GatewayPorts` set as described above, and an sshd restart. Assume you will get `GatewayPorts yes` and a wildcard listener, and that the address you configure is documentation rather than a constraint.

The failure is quiet. Test Connection reports the remote listen as granted either way, so a tunnel that passes every diagnostic can still receive nothing. If a reverse forward tests clean and no traffic arrives, ask about the server side first.

Their `sshd_config` may also restrict which destinations a forward can reach, with `PermitOpen`. Test Connection names it when a forward cannot be opened.

## 9. A REST or FHIR API allowlisted to their network

The vendor's API only accepts calls originating inside their network. A local forward through their bastion satisfies that, since the request leaves their SSH server.

HTTP and TLS care about names, not just ports. The HTTP Sender still has to send the correct `Host` header, and the server certificate validates against the real hostname rather than `localhost`. Configure the connector's URL with the real hostname and resolve it to the forwarded port, rather than pointing it at `https://localhost:8443`.

# Either arrangement

## 10. Short-lived connectivity for a go-live or support window

A cutover weekend, a data migration, or a vendor support session needs a path that should not exist permanently. Enable the tunnel, do the work, disable it. The connection-event log records when the path was open.

## Encrypting a link that has no encryption of its own

An unencrypted TCP integration, MLLP or otherwise, can be carried inside SSH. Neither application changes. Point the sender at a local forward and the tunnel supplies the encryption.

Keep host-key verification on. Without it the traffic is encrypted but the far end is not authenticated.

## Why this instead of a VPN or a shell script

A VPN joins networks; a tunnel exposes ports. When one integration needs one port, the tunnel is the smaller change.

Against `ssh -L` under systemd or an NT service: tunnels are configured and started from the Administrator with no shell access to the engine host, each carries its own key and its own pinned host key, reconnection with backoff is built in, and up and down transitions surface as engine events.
