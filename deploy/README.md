# Orca tailnet deployment (hs.oml-p2p.cc)

Fork-local deployment files for the Headscale control plane used by Orca
multi-PC + mobile remote control.

- `headscale/config.yaml` — based on upstream `config-example.yaml` (v0.29.9), with:
  - `server_url: https://hs.oml-p2p.cc` (TLS terminated by Caddy)
  - `listen_addr: 127.0.0.1:8080`, `trusted_proxies: [127.0.0.1/32]`
  - embedded DERP enabled: region 901 (`aliyun`), STUN `0.0.0.0:3478`, `ipv4: 47.238.157.152`
  - DNS: MagicDNS `orca.internal`, nameservers `223.5.5.5` / `119.29.29.29`
- `Caddyfile` — TLS (Let's Encrypt) + reverse proxy to Headscale.

Install on ECS:
```bash
sudo install -m 640 -o root -g headscale deploy/headscale/config.yaml /etc/headscale/config.yaml
sudo chown -R headscale:headscale /var/lib/headscale
sudo install -m 644 deploy/Caddyfile /etc/caddy/Caddyfile
sudo systemctl reload caddy
sudo systemctl restart headscale
```
