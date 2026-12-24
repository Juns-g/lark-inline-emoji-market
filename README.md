# lark-inline-emoji-market

Public static JSON emoji market registry for [nwverse/lark-inline-emoji](https://github.com/nwverse/lark-inline-emoji) (Lark / Feishu Desktop macOS plugin).

- **Registry URL (jsDelivr CDN, recommended)**:
  `https://cdn.jsdelivr.net/gh/nwverse/lark-inline-emoji-market@main/registry.json`
- **Registry URL (GitHub Raw fallback)**:
  `https://raw.githubusercontent.com/nwverse/lark-inline-emoji-market/main/registry.json`

## Included Packs

- **Public Packs** (`scope: "public"`, available to all Lark / Feishu accounts):
  - `packs/official-hidden.json` — Official limited / hidden / annual inline emojis (16)
  - `packs/official-classic.json` — Standard Lark / Feishu inline reaction emojis (120)
- **Permission-Gated Community Packs** (`scope: "tenant"` with `probeKeys`, automatically unlocked in `v0.3.1+` **only** when the currently logged-in Feishu account passes `im.v1.GetEmojisRequest` permission probing; hidden otherwise):
  - `packs/community-naiwa-dounai.json` — Naiwa, Dounai & AI meme inline emojis (50)
  - `packs/community-cats.json` — Cat inline emoji collections (193)
  - `packs/community-pigs.json` — Pig inline emoji collection (48)
  - `packs/community-birds.json` — Bird inline emoji collection (72)
  - `packs/community-idioms.json` — Idiom & daily phrase inline emojis (93)

## Protocol & Contributing

Pure static JSON (`registry.json` + lazy-loaded `packs/<id>.json`). Do not submit proprietary company branding, internal URLs, or personal data.

## License

MIT
