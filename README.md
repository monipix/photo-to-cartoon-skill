# Monipix: Cartoonize Photo (`monipix-cartoonize-photo`)

Transform uploaded photos into anime, 3D animated, comic book, watercolor, painterly, or flat vector cartoons while preserving likeness via Monipix.

Powered by **Monipix** Remote MCP (`https://cartoonize-photo.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/photo-to-cartoon-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/photo-to-cartoon-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-cartoonize-photo": {
      "url": "https://cartoonize-photo.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Cartoonize this selfie in pixar_3d style with high likeness`
- `Quote how many credits it costs to transform my uploaded pet photo into watercolor cartoon art`
- `Turn this portrait into a crisp anime illustration with a clean studio background`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
