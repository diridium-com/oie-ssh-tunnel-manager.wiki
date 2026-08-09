SSH Tunnel Manager keeps persistent SSH tunnels connected from inside the Open Integration Engine, so a channel can reach a vendor over an SSH tunnel without running a separate `ssh` process under systemd or an NT service. You manage every tunnel from the Administrator, and the engine keeps them up.

![The status board](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/1.png)

## What it does

- Maintains **local (`-L`) and reverse (`-R`) port forwards** for as long as a tunnel is enabled.
- **Reconnects automatically** with exponential backoff when a link drops, re-establishing every forward.
- Runs entirely from the Administrator. No shell access to the engine host is needed to add, edit, start, or stop a tunnel.
- Surfaces tunnel **up and down transitions as engine events**, so an outage shows up where you already watch for problems.

## Tunnels and forwards

A tunnel is one SSH connection to a server, carrying one or more forwards.

- A **local forward** listens on a port on the engine host and sends anything that connects to it through the tunnel to a destination reachable from the SSH server. Point a normal TCP Sender at the local port.
- A **reverse forward** listens on a port on the SSH server and sends connections back through the tunnel to a destination reachable from the engine, such as a channel's TCP Listener.

Channels are untouched. A tunnel just exposes a forwarded port.

## Authentication and host keys

- Authenticate with a **password** or a **private key**. The key can be a file on the engine host or pasted directly into the UI, with passphrase support.
- Stored secrets are encrypted at rest and masked when sent to the Administrator. A **Reveal** control fetches a stored key on demand when you need to check it.
- **Verify Key and Show Public Key** derives the public key from a private key, confirms the passphrase, and shows the line to add to the server's `authorized_keys`.
- **Host-key verification** pins the server's identity: fetch the host key, review its fingerprint, accept it once, and connections are pinned to it thereafter. Leaving it on is strongly recommended for anything carrying PHI.

![Editing a tunnel](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/2.png)

## Monitoring and diagnostics

The status board shows each tunnel's connection state, uptime, failed-attempt count, next-retry countdown, host-key status, its forwards broken out by direction, and its last error.

**Test Connection** runs a staged diagnostic rather than a single pass/fail, reporting DNS resolution, TCP reachability, host-key match, authentication, and per-forward reachability as separate steps. A destination that is simply not listening is reported as a warning, not a tunnel failure, and the message names both possible causes (the destination being down, or the server's forwarding policy).

![Staged connection test](https://raw.githubusercontent.com/wiki/diridium-com/oie-ssh-tunnel-manager/images/3.png)

Each tunnel also keeps a rolling connection-event log for after-the-fact troubleshooting.

## Access control

The plugin ships two role permissions: a **view** permission for seeing tunnels and their status, and a **manage** permission for creating, editing, starting, and stopping them and for revealing stored keys. Assign them per role like any other engine permission.

## Versions

| | |
|---|---|
| Plugin | 1.0.0 |
| Open Integration Engine | 4.6.0 |
| Java | 17 |
| License | MPL-2.0 |
