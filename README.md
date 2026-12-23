# RED QUEEN OS releases

This repository holds **release assets only** — the RED QUEEN live image and
its manifest — so an appliance away from the home LAN can update itself.

The source lives in a private repository and is not published here.

## Update channel

- `latest.json` — `{ latest, released, notes, artifacts[] }`
- `filesystem-v<NN>.squashfs` — the live image the updater stages
- `SHA256SUMS-v<NN>.txt` — checksums matching `latest.json`

The console calls this channel as `releases/latest/download/latest.json`.
Every image is built from the previous one and checksummed before publication.
