# NZHTTP Mini — AI Agent & MCP Integration Guide (`v2.20.26.1215`)

**NZHTTP Mini** is a single-file (~250 KB) native Windows HTTP file server with built-in **GUI + CLI + MCP** support — zero Node.js, zero Python, zero external runtime required.

## 1. MCP Server Setup (`-mcp`)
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

### Available MCP Tools
| Tool | Parameters | Description |
|---|---|---|
| `http_start` | `dir` (required), `port?`, `username?`, `password?` | Starts the HTTP file server for a local folder and returns the LAN URL. |
| `http_stop` | *(none)* | Stops the running HTTP server. |
| `http_status` | *(none)* | Returns running state, version, LAN URL, port, and shared directory. |

## 2. CLI Mode Reference
```powershell
NZHTTP_Mini.exe --dir "D:\Share" --port 8080 --start
NZHTTP_Mini.exe --dir "D:\Share" --port 8080 --user admin --pass 1234 --start
NZHTTP_Mini.exe --dir "D:\Share" --port 8080 --headless
```

## Links
- **Official Page**: https://blog.nztools.dev/p/nzhttp-mini.html?lang=en
- **Support**: https://ko-fi.com/nztools
