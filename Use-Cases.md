A tunnel forwards a TCP port over SSH, so almost every use case is some variation on "two systems that should talk to each other are separated by a network boundary, and SSH is the one thing allowed across it."

The cases below are grouped by who runs the SSH server, because that is usually the real constraint. If you run it, the whole configuration is yours to change. If a vendor runs it, you work with the access they grant you.

## Where the tunnel runs

Before anything else: the SSH connection is opened by the engine, from the engine host. The Administrator only configures, starts, and monitors tunnels. No traffic passes through the workstation you are sitting at.

```
Local forward (-L)

  engine host                                    SSH server     target network
  channel TCP Sender ──► 127.0.0.1:6661 ══SSH══► sshd ────────► hl7.internal:6661

Reverse forward (-R)

  engine host                                      SSH server             partner network
  channel TCP Listener ◄── 127.0.0.1:6662 ◄══SSH══ 10.20.30.40:6662 ◄──── partner app
```

The engine dials outbound in both directions. A reverse forward does not require an inbound firewall opening on the engine host, which is usually the reason it gets approved.

The practical consequences: `127.0.0.1` in a local forward is the engine host's loopback, reachable by channels and not by your workstation; the engine host is what needs outbound access to the SSH server, so being able to `ssh` there from your laptop proves nothing; and **Key File Path** is a path on the engine host's filesystem. Test Connection runs server-side for exactly this reason, so its DNS, TCP, and host-key results are the engine's view of the network rather than yours.

## Choosing the bind address

The two directions want opposite defaults, and the plugin's own diagnostics reflect that.

On a **local** forward, `127.0.0.1` is almost always right. The consumer is a channel inside the same engine, so binding anything wider exposes the forwarded port to every host on the engine's network for no benefit. Test Connection raises a warning when a local forward binds a non-loopback address.

On a **reverse** forward, loopback is usually wrong. The SSH server is typically a bastion or appliance, and the application that needs the port runs somewhere else on the network, so a loopback bind is reachable by nothing. Bind the SSH server's actual address on the segment the consumer lives on. There is no warning for this, by design. Note that the plugin defaults a newly added forward to `127.0.0.1` regardless of direction, so a reverse forward is one of the few places you should expect to change that default rather than accept it.

Reach for `0.0.0.0` only if you have a specific reason. A named address is self-documenting, since the tunnel config then records which segment the forward serves instead of leaving you to go read the appliance's interface list. It also fails visibly: if the address is not present on the server, sshd refuses the forward and Test Connection reports it, where a wildcard bind quietly succeeds no matter how many networks it lands on.

## GatewayPorts on the SSH server

Any non-loopback remote bind depends on `GatewayPorts` in the SSH server's `sshd_config`, and the three values are not a permissive-to-restrictive scale. Per `sshd_config(5)`, the argument may be `no` to *force* forwardings to the local host only, `yes` to *force* them to the wildcard address, or `clientspecified` to let the client choose the address.

**Use `clientspecified`.** It is the only value that honors the address you configured. The other two override it silently in opposite directions:

- `no`, the default, narrows your bind to loopback. The forward tests clean and no traffic ever arrives.
- `yes` widens it to every interface on the server. The forward works, and the exposure is larger than the tunnel config says.

Test Connection cannot catch either one. Its "server granted remote listen" message echoes the address you requested, not the address sshd bound, and there is nothing better available: the SSH protocol's reply to a forward request carries only a port, and only when the client asked for port 0. So this is a question to settle with whoever administers the SSH server, before you configure the tunnel.

# You run the SSH server

You control a bastion, jump host, or edge server, and the engine reaches through it into a network it cannot address directly.

## 1. A database with no public endpoint

The engine needs a database that only listens inside a private subnet or VPC. Rather than giving it a public endpoint and allowlisting the engine's address, put a bastion in the subnet and forward to it.

Local forward `127.0.0.1:3306` to `mysql.internal:3306`. The Database Reader or Database Writer connector points at `localhost:3306`. Credentials never cross the open internet, and the database keeps no public exposure at all.

## 2. A cloud-hosted engine reaching on-prem systems

The engine runs in AWS or Azure. The LIS, RIS, or EHR interface lives on-prem behind a firewall, with one SSH server exposed at the edge. Add a local forward per on-prem port.

This is the alternative to standing up a site-to-site VPN for one or two integrations. The tunnel is scoped to the ports you configure rather than joining two networks together.

## 3. An engine in the DMZ reaching the core network

The firewall permits SSH from the DMZ to the core network and very little else. Forward what the channels actually need: LDAP on 636, SMTP on 587, an internal REST API. Each new destination is a forward you add in the Administrator rather than a firewall change request.

## 4. A service that only listens on loopback

Some applications bind `127.0.0.1` exclusively: an admin API, a local FHIR facade, a management port. No firewall rule can reach those, because the service is not listening on any address the network can route to.

SSH to that host and forward to its own loopback. Local forward `127.0.0.1:8080` to `127.0.0.1:8080`, where the destination side resolves on the SSH server. This is the case where a tunnel is not a convenience but the only available path.

## 5. Reaching the Administrator when the engine has no inbound access

The engine sits in a segment that accepts no inbound connections, so you cannot reach its Administrator port from where you work. A reverse forward publishes it on a server you can reach.

Reverse forward binding the SSH server's management-segment address on 8443 to `127.0.0.1:8443` on the engine host. Administrators connect to the SSH server on that port.

Bind the management-segment address specifically, as with any reverse forward, and be aware that this is the case where getting it wrong costs the most. Publishing an engine administration console is exactly as sensitive as it sounds, and a server running `GatewayPorts yes` will widen your bind to every network the appliance can see no matter what address you configure.

Note the bootstrapping problem too: you need the Administrator to create the tunnel in the first place, so configure it before the engine moves into the restricted segment, or set it up from the engine host itself.

## 6. A partner SFTP reachable only from your bastion

The partner allowlists your bastion's address, not the engine's. Local forward `127.0.0.1:2222` to `sftp.partner.com:22`, and point the File Reader or File Writer connector's SFTP settings at `localhost:2222`.

# A vendor or partner runs the SSH server

They issue you credentials. You configure the engine side and work within the forwarding policy their server enforces.

## 7. An HL7 or MLLP endpoint behind their bastion

The most common case. The vendor gives you an SSH account, their interface engine sits on their internal network, and a local forward carries MLLP to it. Local forward `127.0.0.1:6661` to `hl7.vendor.internal:6661`, with a TCP Sender pointed at `localhost:6661`.

This is what gets used while a VPN request works its way through two organizations' change processes, and often what stays in place afterward.

## 8. A vendor pushing into your channel listener

The vendor needs to send you messages, and you would rather not open an inbound firewall port for them. A reverse forward inverts it: the engine dials out to their SSH server, which listens on a port there and carries connections back to your channel's TCP Listener.

Reverse forward binding the vendor SSH server's own address, say `10.20.30.40:6662`, to `127.0.0.1:6662` on the engine host. Your perimeter stays closed inbound.

**Settle `GatewayPorts` with the vendor before you promise anyone a date.** It is a prerequisite on their server, not a detail, and it is the one part of this design you do not control. The default of `no` permits only a loopback bind, and their application almost certainly does not run on the SSH server itself. You need `clientspecified`, for the reasons in the section above.

This is worth raising early because the failure is quiet. Test Connection will report the remote listen as granted either way, so a tunnel that looks healthy and passes every diagnostic can still receive nothing at all. If a reverse forward tests clean and no traffic ever arrives, `GatewayPorts` is the first thing to ask about.

Separately, a vendor's `sshd_config` may restrict forwarding with `AllowTcpForwarding` or `PermitOpen`. Test Connection names both when a forward cannot be opened.

## 9. A REST or FHIR API allowlisted to their network

The vendor's API only accepts calls originating inside their network. A local forward through their bastion satisfies that, since the request leaves their SSH server.

One caveat this case has and the others do not: HTTP and TLS care about names, not just ports. The HTTP Sender still has to send the correct `Host` header, and the server certificate validates against the real hostname rather than `localhost`. Configure the connector's URL with the real hostname and resolve it to the forwarded port, rather than pointing it at `https://localhost:8443` and expecting TLS to work.

# Either arrangement

## 10. Short-lived connectivity for a go-live or support window

A cutover weekend, a data migration, or a vendor support session needs a path that should not exist permanently. Enable the tunnel, do the work, disable it.

No firewall ticket, reversible from the Administrator, and the connection-event log records exactly when the path was open. That record is worth as much as the connectivity when someone asks later what was reachable and when.

## Encrypting a link that has no encryption of its own

Worth calling out separately because it applies to several of the cases above rather than being one of them. Most legacy MLLP and plain TCP integrations have no TLS available. Carrying one inside SSH gives it authenticated, encrypted transport without touching either application, and without the overhead of IPSec or a site-to-site VPN. Keep host-key verification on, or the traffic is encrypted but the far end is not authenticated, which does not meet the bar for anything carrying PHI.

## Why this instead of a VPN or a shell script

A VPN joins networks; a tunnel exposes ports. When one integration needs one port, the tunnel is the smaller change and the easier approval.

Against `ssh -L` under systemd or an NT service, the difference is operational. Tunnels are configured and started from the Administrator with no shell access to the engine host, each carries its own key and its own pinned host key, reconnection with backoff is built in, and up and down transitions surface as engine events where you already watch for problems. Ten vendor connections are ten rows in a table instead of ten unit files nobody remembers writing.
