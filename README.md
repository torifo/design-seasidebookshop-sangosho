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
| **Color** | Lime `#fff8df` + Reef `#1f8c8d` + Coral `#e66f5b` |
| **Display Font** | Kaisei Decol |
| **Body Font** | Zen Maru Gothic |

## Design Approach

- ヒーロー写真を有機的な島形に切り抜き、手描き地図のようなピンを置く
- 棚は絵本、民話、海図、手紙に分け、子どもと旅人が同じ場所で読めるようにする
- プログラム情報を読み聞かせ、観察帖、手紙の時間として表示
- 小さな市の情報を置き、観光土産ではなく読書の周辺物として扱う

## Tech

- Vanilla HTML / CSS — single file (`index.html`)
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
