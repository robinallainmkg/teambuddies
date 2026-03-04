# Blender MCP Setup Guide

## Prerequisites (verified on this machine)

| Component | Required | Installed |
|-----------|----------|-----------|
| Python    | 3.10+    | 3.11.14   |
| Node.js   | any      | v22.22.0  |
| uv/uvx    | latest   | 0.8.17    |
| Blender   | 4.2+     | **Not installed on server — install locally** |

## Claude Desktop Configuration

The MCP server config has been written to `~/.config/claude/claude_desktop_config.json` (Linux).

For **macOS**, the config should be at:
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

For **Windows**, the config should be at:
```
%APPDATA%\Claude\claude_desktop_config.json
```

Config content:
```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"],
      "env": {
        "DISABLE_TELEMETRY": "true"
      }
    }
  }
}
```

## Install the Blender Add-on (manual steps)

1. Open Blender (4.2+)
2. Go to **Edit > Preferences > Add-ons**
3. Click **Install...**
4. Select the `addon.py` file from this repository
5. Enable the "Blender MCP" add-on (check the box)
6. In the 3D Viewport, open the **N panel** (press N)
7. Find the **BlenderMCP** tab
8. Click **Start MCP Server**

## Test the Setup

1. Restart Claude Desktop
2. Type: **"Crée un cube rouge"**
3. Claude should create a red cube in Blender via the MCP connection
