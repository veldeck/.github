# Veldeck — Ultra-lightweight Rust server deck.

Manage NAT, homelab, and cloud hosts via a standalone `<10 MB` reverse-tunnel agent or zero-install SSH.

```text
NAT/Internal Hosts (veldeck-agent)
             |
             | outbound WSS :443 -> Noise XX/Ed25519 -> Yamux -> Protobuf
             v
Veldeck Control Plane (veldeck-server or Tauri 2 Desktop App)
             |
             | SSH using an existing host key and login
             v
         SSH Hosts
```

| Repository | Role |
| --- | --- |
| [veldeck/veldeck](https://github.com/veldeck/veldeck) | **Unified Monorepo.** Houses the Rust control plane (`veldeck-server`), standalone static Linux agent (`veldeck-agent`), shared wire protocol, web UI, and Tauri 2 desktop app — built and released as independent binaries. |

**Design principles**

- **Under 10 MB at idle.** `veldeck-agent` is packaged independently from the control plane, targeting a ~5 MB static musl binary and less than 10 MB of idle RAM.
- **Zero open inbound ports on agent hosts.** Agents dial out over standard WSS :443 (compatible with Nginx, Caddy, and Cloudflare Tunnel) with application-layer Noise XX / Ed25519 end-to-end encryption. Reachable hosts can use existing SSH instead.
- **Files are the source of truth.** Compose, proxy, and systemd files stay on the host as the sole write source, ready to validate, version, and roll back with Git.
- **Desktop and web.** Run the Tauri 2 desktop app locally (SSH / LAN / VPN) or connect it to a remote `veldeck-server`. Both forms share the same Rust engine and web UI.
