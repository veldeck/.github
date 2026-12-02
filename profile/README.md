# Veldeck — Ultra-lightweight Rust server deck.

Manage NAT, homelab, and cloud hosts via a 10MB reverse-tunnel agent or zero-install SSH.

```text
NAT/Internal Hosts (veldeck-agent)
             |
             | outbound WSS :443 / Yamux
             v
Veldeck Control Plane (Desktop App or Linux Web Server)
             |
             | SSH using an existing host key and login
             v
         SSH Hosts
```

| Repository | Role |
| --- | --- |
| [veldeck/deck](https://github.com/veldeck/deck) | **Control Plane.** One Rust engine and web UI for managing a fleet. |
| [veldeck/agent](https://github.com/veldeck/agent) | **Reverse-Tunnel Rust Agent.** Connects private Linux hosts to the control plane. |

**Design principles**

- **Under 10 MB at idle.** The agent targets a ~5 MB static binary and less than 10 MB of idle RAM.
- **Zero open inbound ports on agent hosts.** The agent initiates the connection. Reachable hosts can use their existing SSH service instead.
- **Files are the source of truth.** Compose, proxy, and systemd files stay on the host, ready to edit, version, or roll back with Git.
- **Desktop and web.** Run the console on a workstation or a Linux server. Both forms share the same engine and interface.
