# NZHTTP Mini

Ultra-lightweight (~250 KB) single-file **HTTP file server** for Windows, built with Pure WinAPI + GDI+ + WinSock2 — now with built-in **CLI & Native MCP (`-mcp`)** support (zero Node.js / Python required).

Share any local folder over LAN/Wi-Fi via QR code and mobile browser — download, upload, and stream video/audio with zero mobile app installation.

## Features
- **Instant QR Code & Browser Sharing**: Access from any phone, tablet, or PC browser over Wi-Fi
- **Two-Way Transfer & Streaming**: Download, multi-file upload, and `HTTP 206` Range media streaming
- **Built-in CLI & Native MCP (`-mcp`)**: Connect directly to Claude Desktop, Cursor, Antigravity, or VS Code — see [docs/AI_MCP_GUIDE.md](docs/AI_MCP_GUIDE.md) and [docs/SKILL.md](docs/SKILL.md)
- **Security & UTF-8**: Optional Basic Auth (ID/PW) and full UTF-8 filename support
- **Tiny Single Portable EXE**: ~250 KB (32-bit) / ~330 KB (64-bit) — no install, no UPX packing

## Quick MCP Setup
```json
{
  "mcpServers": {
    "nzhttp-mini": {
      "command": "C:\\Tools\\NZHTTP_Mini.exe",
      "args": ["-mcp"]
    }
  }
}
```

## Download & Links
- **GitHub Releases**: [Latest Release (`v2.20.26.1215`)](../../releases/latest)
- **Official Page**: https://blog.nztools.dev/p/nzhttp-mini.html?lang=en
- **NZ Mini Server Suite (HTTP / FTP / DLNA / WebDAV)**: https://blog.nztools.dev/p/nz-mini-server.html?lang=en
- **Support Development**: https://ko-fi.com/nztools
