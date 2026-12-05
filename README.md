# Monipix AI Logo Maker (`monipix-logo-maker`)

Design brand logos, icons, wordmarks, emblems, mascots, and geometric marks with Monipix AI Logo Maker.

Powered by **Monipix** Remote MCP (`https://logo-maker.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works out of the box across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/arkyu2077/monipix-logo-maker-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/arkyu2077/monipix-logo-maker-skill
```

### Direct Remote MCP (Any MCP Client)
```json
{
  "mcpServers": {
    "monipix-logo-maker": {
      "url": "https://logo-maker.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Design 2 minimalist geometric logo concepts for 'Northstar Coffee' in navy and warm copper on white (quote first)`
- `Create a 1K wordmark logo for 'Lumina Audio' in warm gold on a dark slate background using Seedream 5.5`
- `Show all 6 Monipix logo models and quote a transparent-ready emblem logo for 'Harbor Roasters'`

## Links
- Product page: https://monipix.com/tools/ai-logo-generator
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
