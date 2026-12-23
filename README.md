# lark-inline-emoji-market

Public static JSON emoji market registry for [Juns-g/lark-inline-emoji](https://github.com/Juns-g/lark-inline-emoji) (Lark / Feishu Desktop macOS plugin).

- **Registry URL (jsDelivr CDN, recommended)**:
  `https://cdn.jsdelivr.net/gh/Juns-g/lark-inline-emoji-market@main/registry.json`
- **Registry URL (GitHub Raw fallback)**:
  `https://raw.githubusercontent.com/Juns-g/lark-inline-emoji-market/main/registry.json`

## Included Public Packs

- `packs/official-hidden.json` — Official limited / hidden / annual inline emojis (`DULLSTARE`, `EATING`, `DONNOTGO`, `RAINBOWPUKE`, `2021`–`2026`, etc.)
- `packs/official-classic.json` — Standard Lark / Feishu inline reaction emojis

## Protocol & Contributing

Pure static JSON (`registry.json` + lazy-loaded `packs/<id>.json`). Pull requests adding **public, non-proprietary, redistributable** inline emoji or sticker packs are welcome. Do not submit private/tenant-restricted IDs or internal URLs.

## License

MIT
