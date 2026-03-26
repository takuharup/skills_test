---
name: template-skill
description: 新しいスキルを作成するためのテンプレート。スキルの雛形が必要なときに参照する。
---

# テンプレートスキル

このファイルをコピーして新しいスキルを作成してください。

## 手順

1. `skills/` に新しいフォルダを作成: `skills/your-skill-name/`
2. このファイルをコピー: `cp skills/template-skill/SKILL.md skills/your-skill-name/SKILL.md`
3. name, description, 内容を書き換える

## SKILL.md の書式

フロントマター（--- で囲む部分）:
- name: スキル名（英語、ケバブケース）
- description: いつ・何のために使うか（トリガー条件を明記すると自動発動しやすい）

本文:
- やること（目的）
- 手順（ステップバイステップ）
- 補足があれば references/ にファイルを置いてSKILL.mdから参照
