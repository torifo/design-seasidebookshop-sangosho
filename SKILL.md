---
name: design-seasidebookshop-sangosho
description: "seaside bookshop landing-page design study — 'sangosho' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'sangosho'-style seaside bookshop site aesthetic. 珊瑚の白に、頁をひらく. seaside bookshopの「sangosho」テーマLPのデザイン参照スキル。"
---

# design-seasidebookshop-sangosho

A landing-page **design study** for a fictional **sangosho**-theme seaside bookshop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「sangosho」テーマのseaside bookshop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'sangosho'-style seaside bookshop site — match its palette, typography and layout discipline.
- **JP:** 「sangosho」系のseaside bookshopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**seaside bookshop design research series** の「南西諸島の珊瑚礁」ペルソナ作品。

旅人と島の子どもが混ざる小さな店として、絵本、民話、海図、自然観察、紙ものを明るく配置する。

### Brand
| | |
|--|--|
| **Brand** | 珊瑚礁の頁 |
| **Tagline** | 珊瑚の白に、頁をひらく。 |
| **Aesthetic** | 石灰白 × 珊瑚色 × 手描き地図 |
| **Target Persona** | 旅人、親子連れ、島の自然を知りたい人 |
| **Books** | 絵本、民話、海図、自然観察、旅の記録 |
| **Color** | Lime `#fff8df` + Reef `#1f8c8d` + Coral `#e66f5b` |
| **Display Font** | Kaisei Decol |
| **Body Font** | Zen Maru Gothic |

### Design Approach
- ヒーロー写真を有機的な島形に切り抜き、手描き地図のようなピンを置く
- 棚は絵本、民話、海図、手紙に分け、子どもと旅人が同じ場所で読めるようにする
- プログラム情報を読み聞かせ、観察帖、手紙の時間として表示
- 小さな市の情報を置き、観光土産ではなく読書の周辺物として扱う

## Tech / 技術
- Vanilla HTML / CSS — single file (`index.html`)
- Google Fonts: Kaisei Decol, Zen Maru Gothic
- ビルドツール不要

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
