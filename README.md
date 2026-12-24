# lark-inline-emoji-market

Public static JSON emoji market registry for [nwverse/lark-inline-emoji](https://github.com/nwverse/lark-inline-emoji) (Lark / Feishu Desktop macOS plugin).

- **Registry URL (jsDelivr CDN, recommended)**:
  `https://cdn.jsdelivr.net/gh/nwverse/lark-inline-emoji-market@main/registry.json`
- **Registry URL (GitHub Raw fallback)**:
  `https://raw.githubusercontent.com/nwverse/lark-inline-emoji-market/main/registry.json`

## Included Packs

Public packs (`scope: "public"`) are available to all Lark / Feishu accounts. Permission-gated community packs (`scope: "tenant"` with `probeKeys`) are automatically unlocked in `v0.3.1+` **only** when the currently logged-in Feishu account passes `im.v1.GetEmojisRequest` permission probing; they remain hidden otherwise.

| Pack | Scope | Contents | Count |
| --- | --- | --- | ---: |
| `packs/official-hidden.json` | `public` | Official limited / hidden / annual inline emojis | 16 |
| `packs/official-classic.json` | `public` | Standard Lark / Feishu inline reaction emojis | 120 |
| `packs/community-naiwa-dounai.json` | `tenant` | Naiwa, Dounai & AI meme inline emojis | 60 |
| `packs/community-ego.json` | `tenant` | Ego and Ego Meme inline emojis (2 groups) | 106 |
| `packs/community-bilibili.json` | `tenant` | bilibili inline emojis | 67 |
| `packs/community-moonshot.json` | `tenant` | Moonshot / 月之暗面 inline emojis | 65 |
| `packs/community-dagongmiao.json` | `tenant` | 打工喵 inline emojis | 134 |
| `packs/community-nailong.json` | `tenant` | 奶龙 inline emojis | 23 |
| `packs/community-nuan.json` | `tenant` | 暖暖 inline emojis | 41 |
| `packs/community-limao.json` | `tenant` | 礼貌系列 inline emojis | 33 |
| `packs/community-cats.json` | `tenant` | Cat inline emoji collections (4 groups) | 193 |
| `packs/community-pigs.json` | `tenant` | Pig inline emoji collection | 48 |
| `packs/community-birds.json` | `tenant` | Bird inline emoji collection | 72 |
| `packs/community-idioms.json` | `tenant` | Idiom & daily phrase inline emojis | 93 |

## Catalog Sources

目录来源致谢：参考 [nwverse/naiwa-emoji](https://github.com/nwverse/naiwa-emoji)（奶蛙表情）与飞书小表情浏览整理，感谢原目录与表情整理者。

## Protocol & Contributing

Pure static JSON (`registry.json` + lazy-loaded `packs/<id>.json`). Do not submit proprietary company branding, internal URLs, or personal data.

## License

MIT
