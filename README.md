# 珊瑚礁の頁 — design-seasidebookshop-sangosho

> **架空ブランド注記**: 珊瑚礁の頁は本デザイン研究のために作成した架空書店です。実在の店舗・商品ではありません。

**Live**: https://design.seasidebookshop-sangosho.riumu.net/

## Overview

**seaside bookshop design research series** の「南西諸島の珊瑚礁」ペルソナ作品。

旅人と島の子どもが混ざる小さな店として、絵本、民話、海図、自然観察、紙ものを明るく配置する。

## Brand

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

## Design Approach

- ヒーロー写真を有機的な島形に切り抜き、崖・海・木陰の上に札を立てる。札は棚へつながり、着いた棚で同じ色の珊瑚の花が咲く
- 棚は絵本、民話、海図、手紙に分け、子どもと旅人が同じ場所で読めるようにする
- プログラム情報を読み聞かせ、観察帖、手紙の時間として表示し、点線の道でつなぐ
- 小さな市の情報を置き、観光土産ではなく読書の周辺物として扱う
- 写真は 5 枚。石灰岩の崖と浅瀬、木に付けた本箱、赤瓦の集落、珊瑚のかけら、月桃。どれも南西諸島の景色か、文に出てくる物にする
- スマホのメニューは、浅瀬の地に行き先を点線でつないだ案内図として開く

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Kaisei Decol, Zen Maru Gothic
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```


## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-seasidebookshop-sangosho
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-seasidebookshop-sangosho
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-seasidebookshop-sangosho`). / エージェント再起動後、`description` に基づき自動マッチします。
