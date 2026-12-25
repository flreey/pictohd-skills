# PicToHD Agent Skills & n8n Template

Official agent skill (`skills.sh` / ClawHub / Claude Code / Cursor / OpenClaw), Remote MCP config, zero-dependency CLI helper, and zero-dependency native n8n HTTP template for [PicToHD](https://pictohd.com).

## Install via `skills.sh`

```bash
npx skills add flreey/pictohd-skills
```

## Connect via Remote MCP

```json
{
  "mcpServers": {
    "pictohd": {
      "url": "https://pictohd.com/mcp?via=mcp",
      "headers": {
        "Authorization": "Bearer ${PICTOHD_API_KEY}"
      }
    }
  }
}
```

## What PicToHD Does

- **Halo-free transparent PNG upscaling (2×/4×/8× up to 64 MP)**: raw transparent PNGs (RGBA, Gray+Alpha, or indexed PLTE+tRNS) automatically preserve their exact alpha channel via server-side RGB color bleed so edges never show white or black fringes.
- **AI Face Rebuild (20 credits)** and **Old Photo Restore & Colorize (25 credits)**.
- **Pay-once credits**: `$5.99` for 150 credits up to `$49.99` for 3,000 credits (1 credit per started 4 MP upscale; no subscription, credits never expire, failed jobs auto-refund). Create a key at [pictohd.com/app/api-keys](https://pictohd.com/app/api-keys).

## Included

- `skills/pictohd-upscale/SKILL.md` — Agent skill for transparent PNG 2×/4×/8× upscaling, face rebuild, and old photo restoration
- `skills/pictohd-upscale/scripts/upscale.sh` — Zero-dependency bash + curl helper with automatic `202` polling
- `mcp.json` — Ready-to-merge Remote MCP config
- `n8n/pictohd-upscale-transparent-png.workflow.json` — Importable zero-dependency native n8n HTTP Request workflow (`?via=n8n`)

## License

MIT
