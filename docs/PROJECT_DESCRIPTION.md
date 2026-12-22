# Hybrid Edge Backup Appliance

## Goal

Hybrid Edge Backup Appliance is a plug-and-play backup appliance for people who do not want to run a NAS. A small Arch Linux live image and a Go agent turn spare hardware or a thin client into a local backup server with simple drive handling, safe updates, and optional cloud sync. The goal is "enterprise-grade backup that just works": local privacy, a simple experience, and no server administration.

## Existing Features

- Go backup agent daemon with JSON configuration in `/etc/backup-agent/config.json`, sensible defaults, and graceful shutdown on system signals.
- First-boot provisioning with three paths: USB `provisioning.json`, cloud self-registration (`POST /api/devices/register`), and an offline local device ID fallback.
- USB drive detection through `udevadm monitor` and `lsblk` metadata (UUID, label, file system, and size).
- UUID-based mounting under `/mnt/backup/<uuid>` with NTFS support, so identical drives do not swap mount points after a reboot.
- Safe eject through the local API: flush with `sync`, unmount, and remove the mount directory.
- Local HTTP API: `GET /api/drives`, `POST /api/drives/eject`, `GET /api/status`, and `GET /health`, with CORS limited to local and private-network origins.
- Docker Compose orchestrator that starts and stops the stack and runs blue-green OTA updates: config dry-run, image pre-pull, file swap, health polling, and automatic rollback on failure.
- Cloud link client with HMAC-SHA256 request signing, periodic status push (drives, health, version), update checks with SHA-256 verification, backup manifest download, log upload, and update-failure reports.
- S3-compatible cloud upload helper that runs `rclone sync` with an encrypted remote and S3 credentials.
- Arch Linux ISO build script and package list, plus product requirements, architecture, and technical design documents.

## Next Steps

- **Add the local web UI**: Build the setup screen, drive list, backup wizard, and safe-eject buttons described in the PRD. Non-technical users need a browser flow, not raw API calls.
- **Add setup hotspot and captive portal**: Create a temporary Wi-Fi hotspot when no network is found, then let the user pick home Wi-Fi from a phone. This removes the need for an Ethernet cable.
- **Build the backup engine**: Execute schedules and targets from the synced manifest: copy files, verify checksums, keep snapshots, and restore. Today the agent manages drives and containers, not the backup jobs themselves.
- **Connect the cloud control plane**: Provide the Cloudflare Workers and D1 API for device registration, claiming with a PIN, manifest sync, update publishing, and telemetry, and wire `FetchManifest` and `S3Uploader` into the agent loop.
- **Harden the local API**: Bind to the local interface and LAN only, add a claim token and CSRF protection, and check request bodies. Drive eject and updates must not be open to every device on shared networks.
- **Add drive health and freshness alerts**: Report SMART status, free space, and time since the last good backup. Early warnings prevent silent data loss.
- **Add verification and restore drills**: Schedule test restores of sample files and report success. This proves backups actually work before a real failure.
- **Add device recovery and CI tests**: Let a user move drives and config to a new box and restore the manifest in seconds, and cover mount logic, update rollback, signing, and provisioning with automated tests and an ISO build job.
