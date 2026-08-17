# Services Snapshot: lab-host

Captured 2026-08-14 directly from `docker ps` / `docker inspect` on the live host, not from cached notes. Sanitized: real hostname and LAN/Tailscale IPs replaced with placeholders.

| Service | Container | Port(s) | Notes |
|---|---|---|---|
| Homelab Wiki | `homelab-wiki` (mkdocs-material) | 8090→8000 | Documentation site, auto-rebuilds on docs changes |
| Homepage Dashboard | `homepage` (gethomepage) | 3000→3000 | Landing page. Mounts the Docker socket, flagged during RMF review as a CM-8 concern |
| Vaultwarden | `vaultwarden` | 8080→80 | Password manager, Bitwarden-compatible |
| Nextcloud | `nextcloud` | 8081→80 | File sync/storage |
| Nextcloud DB | `nextcloud_db` (MariaDB 10.11) | 3306 | Internal only, not published to the host |
| Jellyfin | `jellyfin` | 8096 | Media server, runs in host-network mode, not port-mapped like the others |
| SSH | (host) | 22 | Server management access |

## Notes from the capture

- The RMF evidence collection pipeline (six unprivileged collectors, running hourly via systemd timer) is not its own network service. Its output surfaces through the wiki, not a separate port.
- All web services above are plain HTTP on the LAN and Tailscale addresses, no TLS, no reverse proxy, no certificate in front of any of them. A reverse proxy remains a target-stack item, not yet deployed, despite an earlier project log marking that phase complete: this snapshot is what's actually running, not what a status label claimed.
