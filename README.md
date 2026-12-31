# Running Headscale: A Self-Hosted Tailscale Control Plane

A practical guide to running [Headscale](https://headscale.net) — the open-source,
self-hosted implementation of the Tailscale control server — for a homelab or
small team. Written from operating experience; **every domain, IP, hostname,
and key in this guide is a placeholder** (`headscale.example.com`, `100.64.x.x`).
Replace them with your own.

> Headscale evolves quickly. Treat the examples here as a known-good shape,
> and check the [official docs](https://headscale.net/stable/) for your version's
> exact config keys before upgrading.

## Why self-host Headscale instead of using Tailscale?

Tailscale's hosted control plane is excellent and free for personal use.
Self-hosting makes sense when you want:

- **Sovereignty:** your node list, ACLs, and keys metadata live on your server,
  in your jurisdiction, under your retention policy.
- **No account dependency:** no third-party identity provider required for
  every device; pre-auth keys can onboard headless machines (servers, Pi's,
  routers) without a browser login.
- **Homelab control:** custom MagicDNS base domain, your own DERP relay
  placement, ACLs as code in git, and no per-user pricing surprises.
- **Learning:** running the control plane teaches you how WireGuard mesh
  networking actually works — coordination, NAT traversal, relays, ACLs.

The trade-offs are real: **you** are the on-call for the control plane,
upgrades and backups are yours, and some Tailscale features (Taildrop,
Funnel, some admin-console conveniences) are absent or rougher. If the
control plane is down, existing WireGuard tunnels keep working for a while,
but new nodes cannot join and key/ACL changes stop propagating.

## Architecture

```mermaid
flowchart TB
    subgraph Internet
        Clients["Tailscale clients<br/>laptop · phone · server · Pi"]
    end
    subgraph VPS["Your VPS (headscale.example.com)"]
        Proxy["Reverse proxy + TLS<br/>Caddy / nginx / Traefik"]
        HS["Headscale<br/>control plane :8080"]
        DB[("SQLite<br/>nodes · users · keys")]
        DERP["Embedded DERP relay<br/>UDP 3478 (STUN) + HTTPS"]
        ACL["ACL policy file<br/>versioned in git"]
    end
    Clients -->|"HTTPS: register, key exchange,<br/>netmap updates"| Proxy --> HS
    HS --> DB
    HS --> ACL
    Clients -.->|"WireGuard UDP direct<br/>(preferred)"| Clients
    Clients -.->|"DERP relay fallback<br/>when NAT blocks direct"| DERP
```

How it fits together:

- Clients run the **official Tailscale client**; only the login server changes.
- Headscale coordinates public keys, IP assignment (`100.64.0.0/10` CGNAT range),
  MagicDNS names, and ACL distribution. It never sees your traffic.
- Traffic flows **directly peer-to-peer over WireGuard UDP** when NAT allows,
  and falls back to a **DERP relay** when it does not.
- TLS terminates at your reverse proxy; Headscale itself listens on plain
  HTTP behind it.

## Prerequisites

- A small VPS (1 vCPU / 1 GB RAM is plenty) with a public IP.
- A domain you control, e.g. `headscale.example.com`, with an A/AAAA record
  pointing at the VPS.
- Docker + Docker Compose on the VPS.
- Firewall: allow `443/tcp` (HTTPS), `3478/udp` (STUN for embedded DERP),
  and `22/tcp` (SSH, ideally restricted). Headscale's `8080` stays private
  behind the proxy.
- A plan for backups before you need them (see below).

## Quick start with Docker Compose

See [`examples/docker-compose.yml`](examples/docker-compose.yml) and
[`examples/config.yaml`](examples/config.yaml). The shape:

```yaml
# docker-compose.yml (abridged — full file in examples/)
services:
  headscale:
    image: headscale/headscale:latest   # pin a version in real use
    container_name: headscale
    restart: unless-stopped
    command: serve
    volumes:
      - ./config:/etc/headscale
      - ./data:/var/lib/headscale
    ports:
      - "127.0.0.1:8080:8080"   # behind reverse proxy
      - "3478:3478/udp"         # embedded DERP STUN
```

```yaml
# config.yaml (abridged — full annotated file in examples/)
server_url: https://headscale.example.com
listen_addr: 0.0.0.0:8080
noise:
  private_key_path: /var/lib/headscale/noise_private.key
prefixes:
  v4: 100.64.0.0/10
  v6: fd7a:115c:a1e0::/48
derp:
  server:
    enabled: true
    region_id: 999
    region_code: "homelab"
    region_name: "Homelab DERP"
    stun_listen_addr: "0.0.0.0:3478"
  urls:
    - https://controlplane.tailscale.com/derpmap/default
dns:
  magic_dns: true
  base_domain: tailnet.example.com
  nameservers:
    global:
      - 1.1.1.1
database:
  type: sqlite
  sqlite:
    path: /var/lib/headscale/db.sqlite
policy:
  mode: file
  path: /etc/headscale/acl.hujson
```

Put a reverse proxy with automatic TLS in front (Caddy is two lines):

```
headscale.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

> ⚠️ The DERP `urls` line above matters more than it looks — see
> [DERP relay options](#derp-relay-options-and-the-custom-only-trap).

## Users, nodes, and registration

Create a user (namespace) per person or purpose:

```bash
docker exec headscale headscale users create alice
docker exec headscale headscale users list
```

Two ways to register a node:

**Interactive registration** — the client prints a URL; you approve it:

```bash
# on the client
sudo tailscale up --login-server https://headscale.example.com
# it prints a registration URL containing a node key, then:
docker exec headscale headscale nodes register --user alice --key nodekey:EXAMPLE...
```

**Pre-auth keys** — better for servers and automation:

```bash
docker exec headscale headscale preauthkeys create \
  --user alice --reusable --expiration 24h
# on the client
sudo tailscale up --login-server https://headscale.example.com \
  --authkey <the-key>
```

> ⚠️ **Expiry gotcha:** pre-auth keys expire, and node keys expire too
> (default node expiry is finite). A headless box that silently falls off
> the tailnet months later is usually an expired key, not a network fault.
> For infrastructure nodes, disable key expiry deliberately
> (`headscale nodes expire --disable` / `--expiry 0` depending on version)
> and document which nodes you did it for. Treat reusable auth keys like
> passwords: short-lived, scoped, and never committed to git.

## ACL policy: least privilege with tags

Default-allow is fine for a weekend; it is not fine for a network that
includes servers. Tag infrastructure, group humans, and write explicit
rules. Full example in [`examples/acl.hujson`](examples/acl.hujson):

```jsonc
{
  "groups": {
    "group:admins": ["alice@example.com"]
  },
  "tagOwners": {
    "tag:server": ["group:admins"],
    "tag:jump": ["group:admins"]
  },
  "acls": [
    // Admins can SSH to servers and the jump host
    { "action": "accept", "src": ["group:admins"],
      "dst": ["tag:server:22", "tag:jump:22"] },
    // Jump host can reach RDP on the LAN workstation range (example)
    { "action": "accept", "src": ["tag:jump"],
      "dst": ["192.168.1.50:3389"] },
    // Everyone in the tailnet can use MagicDNS + HTTPS services
    { "action": "accept", "src": ["autogroup:member"],
      "dst": ["tag:server:443"] }
  ],
  "ssh": [
    { "action": "accept", "src": ["group:admins"],
      "dst": ["tag:server"], "users": ["root", "alice"] }
  ]
}
```

Apply tags when joining: `tailscale up --advertise-tags=tag:server`.
Remember ACLs are **default-deny once a policy file exists**, and drops are
silent — see troubleshooting.

## MagicDNS

With `magic_dns: true` and `base_domain: tailnet.example.com`, nodes resolve
as `hostname.tailnet.example.com` (and usually just `hostname`). Pick a base
domain you control but do not use for public services, and never reuse your
real LAN domain — split-DNS confusion is a rite of passage you can skip.
For LAN names, add split-DNS nameservers for your internal domain pointing
at your LAN resolver.

## DERP relay options and the custom-only trap

DERP relays carry traffic when direct WireGuard UDP cannot punch through
NAT (strict firewalls, CGNAT, hotel Wi-Fi, some mobile carriers). Options:

1. **Embedded DERP** in Headscale (enabled in the example): one relay,
   colocated with your control plane. Simple; a single point of relay failure
   and possibly far from some clients.
2. **Public Tailscale DERP map** (`derp.urls` pointing at the default map):
   dozens of relays worldwide as fallback. Traffic through them is still
   WireGuard-encrypted end to end; relays see metadata, not content.
3. **Your own standalone DERP servers** in regions you care about.

> ⚠️ **Lesson learned the hard way:** configuring *only* a custom DERP and
> removing the public map can strand restricted clients. Some clients
> (notably iOS on certain networks) fail to establish paths when the only
> relay is yours and something about its reachability, region metadata, or
> UDP path is off — while laptops on the same network work fine, which makes
> it miserable to debug. **Keep the public DERP map as backup** alongside
> your embedded relay unless you have a specific reason not to. Encryption
> is end-to-end either way.

## Joining clients

```bash
# Linux
sudo tailscale up --login-server https://headscale.example.com

# macOS / Windows: install the Tailscale app, then from a terminal:
tailscale up --login-server https://headscale.example.com
# (GUI: hold the account menu / use "Use custom coordination server"
#  where supported, entering https://headscale.example.com)

# Android: Tailscale app → settings → "Use custom coordination server"
#          → https://headscale.example.com, then sign in / use auth key.
# iOS: same custom-server setting in the app; test DERP fallback early
#      (see the custom-only DERP trap above).
```

Useful client checks: `tailscale status`, `tailscale ping <peer>`,
`tailscale netcheck` (shows UDP/NAT/DERP reachability — start here when
"it works on Wi-Fi but not on cellular").

## Exit nodes and subnet routers (briefly)

- **Exit node:** a node that routes your internet traffic:
  `tailscale up --advertise-exit-node`, approve the route in Headscale
  (`headscale routes enable ...` / node route approval per version), then
  clients select it. Great for untrusted Wi-Fi; your VPS bandwidth pays.
- **Subnet router:** expose a LAN range to the tailnet without installing
  Tailscale on every device:
  `tailscale up --advertise-routes=192.168.1.0/24`, approve the route, and
  make sure ACLs permit the destinations you intend — a subnet router plus
  a permissive ACL quietly exposes the whole LAN.

Both need IP forwarding enabled on the advertising node
(`net.ipv4.ip_forward=1`).

## Backups and upgrades

Back up, at minimum, on a schedule and before every upgrade:

- `data/db.sqlite` (nodes, users, keys) — use SQLite's online backup or
  stop the container briefly; copying a live DB file can corrupt it.
- `data/noise_private.key` and the DERP private key — losing the noise key
  means clients must re-register.
- `config/` (config.yaml + ACL policy) — keep these in git, secrets excluded.

Upgrades: pin image versions, read release notes (config keys and CLI
commands do change between releases), snapshot first, upgrade, then verify
with `headscale nodes list` and a client `tailscale status` before declaring
victory. Test restores occasionally; an untested backup is a rumor.

## Troubleshooting checklist

**Node shows offline**
- [ ] Is the client actually running? `tailscale status` on the node itself.
- [ ] Did its key expire? Check node expiry in `headscale nodes list`.
- [ ] Can it reach `https://headscale.example.com` (DNS, TLS, proxy) from
      its current network?
- [ ] Clock skew on the node (breaks TLS and WireGuard handshakes).

**Peers cannot connect / "DERP does not know the peer" style errors**
- [ ] `tailscale netcheck` on both ends: UDP reachable? Which DERP region?
- [ ] Is UDP 3478 open to your embedded DERP, and is the public DERP map
      still configured as backup?
- [ ] Both nodes registered to the *same* Headscale and visible in
      `headscale nodes list`?
- [ ] Try `tailscale ping --tsmp <peer>` vs plain ping to separate
      coordination problems from data-path problems.

**Traffic silently dropped**
- [ ] ACLs are default-deny with a policy file, and drops are silent.
      Temporarily test with a narrow allow rule for the exact src/dst/port.
- [ ] Tags actually applied to the node? (`headscale nodes list` shows tags;
      `--advertise-tags` needs tagOwners permission.)
- [ ] Subnet routes approved *and* ACL-permitted? Both gates must pass.
- [ ] MagicDNS name resolving to the tailnet IP, not a stale LAN IP?

**Jump-host fallback pattern**
When a target is only reachable from inside a LAN (or a client is too
restricted for direct paths), keep one always-on, well-maintained node —
a small server or Raspberry Pi — as a tagged jump host (`tag:jump`):
SSH to the jump host over the tailnet, then hop to LAN targets
(SSH/RDP/internal web UIs) from there. Restrict who can reach the jump host
in ACLs, keep it patched, and treat it as production: it is the door
everyone will use when everything else is broken, including you at 2 a.m.

**Control plane down**
- Existing tunnels usually keep working short-term; do not restart clients
  "to fix it" — they may not rejoin until Headscale is back.
- Check container logs, disk space (SQLite + logs), TLS certificate expiry
  at the proxy, and DNS.

## Security notes

- Headscale admin access = network access. Protect the VPS and the Docker
  socket accordingly; never expose port 8080 or the gRPC admin port publicly.
- Short-lived, single-use pre-auth keys where possible; rotate anything leaked.
- ACLs in git with review, even solo — future-you is a different person.
- Keep the host patched; the control plane is internet-facing by design.

## License

MIT — see [LICENSE](LICENSE). Not affiliated with Tailscale Inc. or the
Headscale project; placeholders throughout, adapt to your setup.
