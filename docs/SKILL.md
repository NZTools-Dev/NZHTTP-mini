---
name: nzhttp-mini
description: Share local Windows folders over LAN/Wi-Fi using NZHTTP Mini (v2.20.26.1215) via MCP or CLI for instant browser download, upload, QR sharing, and media streaming.
---

# NZHTTP Mini Agent Skill

Use this skill when the user wants to share a local Windows folder with a phone, tablet, or another PC on the same LAN/Wi-Fi without installing mobile apps.

## Preferred Method: MCP (`nzhttp-mini`)
1. Call `http_start` with `dir` (absolute local folder path) and optional `port`, `username`, `password`.
2. Return the exact `url` (`http://<LAN_IP>:<port>`) to the user.
3. Call `http_status` to check active sharing, or `http_stop` when finished.

## Fallback Method: CLI
- GUI + auto-start: `NZHTTP_Mini.exe --dir "<folder>" --port 8080 --start`
- Headless mode: `NZHTTP_Mini.exe --dir "<folder>" --port 8080 --headless`
