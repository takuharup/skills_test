# CLAUDE.md

## このリポジトリについて

Claude Code用のカスタムスキルを管理するリポジトリ。
anthropics/skills からフォークし、プロプライエタリなコンテンツを全削除済み。

## 構造

- `skills/` - カスタムスキルを配置するディレクトリ
- `skills/template-skill/` - 新規スキル作成用のテンプレート
- `spec/` - Agent Skills仕様（参考用）

## スキルの追加方法

1. `skills/スキル名/SKILL.md` を作成
2. フロントマター（name, description）を記述
3. 本文に手順を記述
4. 必要に応じて references/ や scripts/ をスキルフォルダ内に追加

## コミット規約

- feat(skill): 新スキル追加
- fix(skill): スキル修正
- docs: ドキュメント更新
