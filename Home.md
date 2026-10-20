SSH Tunnel Manager gives the Open Integration Engine SSH tunnels that it opens and keeps connected on its own, with no separate `ssh` process under systemd or an NT service. A tunnel forwards a TCP port over SSH, so the engine can reach a TCP service across a network, firewall, or NAT boundary, or be reached across one. You manage every tunnel from the Administrator, and the engine keeps them up.

![The status board](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/1.png)

## Common uses

- Reach a **database** (MySQL, Postgres, SQL Server, Oracle) that only listens on a private network or inside a cloud VPC.
- Reach an **HL7/MLLP endpoint, a REST or FHIR API, an SMTP or LDAP server**, or any other TCP service that sits behind a bastion or jump host.
- **Carry an unencrypted link** such as MLLP or plain TCP inside SSH, instead of a site-to-site VPN or IPSec.
- Let a **vendor or partner push into one of your channel listeners** through a reverse forward, without opening an inbound firewall port to them.
- Connect a **cloud-hosted engine to on-prem systems**, or an on-prem engine to cloud services, over a single authenticated SSH connection.

See [Use Cases](Use-Cases) for ten worked examples, grouped by whether you or a vendor runs the SSH server, with the configuration for each.

## What it does

- Maintains **local (`-L`) and reverse (`-R`) port forwards** for as long as a tunnel is enabled.
- **Reconnects automatically** with exponential backoff when a link drops, re-establishing every forward.
- Runs entirely from the Administrator. No shell access to the engine host is needed to add, edit, start, or stop a tunnel.
- Surfaces tunnel **up and down transitions as engine events**.

## Tunnels and forwards

A tunnel is one SSH connection to a server, carrying one or more forwards.

- A **local forward** listens on a port on the engine host and sends anything that connects to it through the tunnel to a destination reachable from the SSH server. Point a normal TCP Sender at the local port.
- A **reverse forward** listens on a port on the SSH server and sends connections back through the tunnel to a destination reachable from the engine, such as a channel's TCP Listener.

Channels are untouched. A tunnel exposes a forwarded port.

## Where the tunnel runs

The SSH connection is opened by the engine, from the engine host. You manage tunnels from the Administrator, but no traffic passes through the workstation you are sitting at, and closing the Administrator does not affect a running tunnel.

This matters most for local forwards. A forward listening on `127.0.0.1:6661` is listening on the engine host's loopback, so a channel in the engine can connect to it and your workstation cannot. The engine host is also what needs outbound access to the SSH server, which is why Test Connection runs server-side rather than from the Administrator, and why **Key File Path** refers to a path on the engine host's filesystem.

## Authentication and host keys

- Authenticate with a **password** or a **private key**. The key can be a file on the engine host or pasted directly into the UI, with passphrase support.
- Stored secrets are encrypted at rest and masked when sent to the Administrator. A **Reveal** control fetches a stored key on demand when you need to check it.
- **Verify Key and Show Public Key** derives the public key from a private key, confirms the passphrase, and shows the line to add to the server's `authorized_keys`.
- **Host-key verification** pins the server's identity: fetch the host key, review its fingerprint, accept it once, and connections are pinned to it thereafter. Leave it on. Without it the tunnel is encrypted but the far end is not authenticated.

![Editing a tunnel](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/2.png)

## Monitoring and diagnostics

The status board shows each tunnel's connection state, uptime, failed-attempt count, next-retry countdown, host-key status, its forwards broken out by direction, and its last error.

**Test Connection** runs a staged diagnostic rather than a single pass/fail, reporting DNS resolution, TCP reachability, host-key match, authentication, and per-forward reachability as separate steps. A destination that is not listening is reported as a warning, not a tunnel failure, and the message names both possible causes: the destination being down, or the server's forwarding policy.

![Staged connection test](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/3.png)

Each tunnel also keeps a rolling connection-event log.

## Access control

The plugin ships two role permissions: a **view** permission for seeing tunnels and their status, and a **manage** permission for creating, editing, deleting, starting, and stopping them, running Test Connection, fetching host keys, verifying keys, and revealing stored keys. Assign them per role like any other engine permission. In the Swing Administrator, a role with view but not manage sees the tunnels and only the Refresh button.

## Versions

| | |
|---|---|
| Plugin | 1.2.0 |
| Open Integration Engine | 4.7.0 (for 4.6.0, use [1.1.0](https://github.com/diridium-com/oie-ssh-tunnel-manager/releases/tag/v1.1.0)) |
| Java | 17 or 21 |
| Web administrator | An OIE web administrator plus a [Web Support plugin](https://github.com/gibson9583/oie-web-support-plugin/releases) release for OIE 4.7.0 |
| License | MPL-2.0 |
