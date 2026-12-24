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
- `index.html` — the whole page in one file: design tokens (CSS custom properties in `:root`), layout CSS, markup and a few lines of vanilla JS at the end
- `spec.md` — fixed values for the button, header, spacing, text colors, photos and motion
- `DESIGN_LEARNINGS.md` — why it is built this way, and pitfalls to avoid
- `README.md` — brand context and install guide

## Design reference / デザイン参照
_Lifted from the repo README and spec.md._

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
| **Color** | Lime `#fff8df` + Reef `#1f8c8d` + Coral `#e66f5b`（点と花びら）。文字は、小さい字が `#116d6f`、節の見出しが `#dc5c47`、市の地は Leaf `#3b6840` |
| **Display Font** | Kaisei Decol（見出しと時刻 700、店名 400） |
| **Body Font** | Zen Maru Gothic（400、札 700） |

### Design Approach
- ヒーロー写真を有機的な島形に切り抜き、崖・海・木陰の上に札を立てる。札は棚へつながり、着いた棚で同じ色の珊瑚の花が咲く
- 棚は絵本、民話、海図、手紙に分け、子どもと旅人が同じ場所で読めるようにする
- プログラム情報を読み聞かせ、観察帖、手紙の時間として表示し、点線の道でつなぐ
- 小さな市の情報を置き、観光土産ではなく読書の周辺物として扱う
- 写真は 5 枚。石灰岩の崖と浅瀬、木に付けた本箱、赤瓦の集落、珊瑚のかけら、月桃。どれも南西諸島の景色か、文に出てくる物にする
- スマホのメニューは、浅瀬の地に行き先を点線でつないだ案内図として開く
- 頭の帯は 64px・1 行で上に留まる（861px 以上は 72px）。600px 以上は行き先 3 つを横に並べる
- ボタンは島の札と「メニュー」の 1 種類（文字 14px・高さ 46px・太さ 700・角丸 999px・2px の枠）。節の間隔は 4rem / 6.5rem の 2 段
- 目立つ動きは珊瑚の花 1 つだけ（つぼみの点から六枚の花びらが順に開き、中心が灯る。0.55 秒、1 回）

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Kaisei Decol, Zen Maru Gothic
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` block of `index.html` (color / type / spacing / header / island-shape tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name, content and photos (also `canonical`, `og:*` and the favicon, which carry this site's URL and mark).
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **見出しの折れ方 / Line breaks** — 大見出しは行ごとに `inline-block` で包み、字の大きさを列の幅の割合（6 字の行なら `16cqi`）で決める。本文は `word-break: keep-all` と `<wbr>` で折れる所を書き、短い文は `text-wrap: balance` で文の切れ目に折らせる。 / Wrap each headline line in an `inline-block` and size it by its column (`16cqi` for six characters); write body break points with `keep-all` and `<wbr>`, and use `balance` on short copy.
- **珊瑚の色は 3 つに分ける / Three corals** — 点と花びらは `--coral`、節の見出しは `--coral-head`、文字をのせる札の地は `--coral-text`。青緑も、小さい字は `--reef-text`。 / Split coral into decoration, headline and label ground; small teal text uses `--reef-text`.
- **島と札 / Island and pins** — 島の形は `--isle` の 1 か所で決め、スマホでも四角に戻さない。札は写真の中の合う場所に立て、必ず行き先の棚へつなぐ。札と棚は同じ色の花にする。 / Keep the island shape on phones; stand each pin where it makes sense in the photo, link it to a shelf, and give both the same flower color.
- **写真 / Photos** — 南西諸島の景色か、文に出てくる物だけを、1 枚ずつ目で見て選ぶ。リゾートのプールや椰子の浜、土産物は使わない。濃い写真は影を起こして淡い地に合わせる。 / Use only real scenes of the Nansei Islands or objects named in the copy; no resort shots; lift the shadows.
- **動きとメニュー / Motion and menu** — 花が咲くのは、見えたとき・触れたとき・札から着いたときの 1 回ずつ。ほかは下線・持ち上がり・縮みだけにする。メニューは点線の道でつないだ案内図を `popover` で出す。 / Bloom once on view, touch or arrival, and keep everything else to underline, lift and press. The menu is a dotted-path map in a `popover`.
- **やらないこと / Don't** — 半透明の帯（写真の上で濁る）、影で浮かせたカードの多用、値段やカートの強調、「ペルソナ」「UI」のような作る側の言葉。 / No translucent header, piles of floating cards, cart UI or designer jargon in the copy.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
