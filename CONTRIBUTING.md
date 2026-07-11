# Contributing

privacy-by-design-skills へのご協力ありがとうございます。

## 参加のしかた

| やりたいこと | 場所 |
| --- | --- |
| 新しいスキルの提案 | [Issue](../../issues/new?template=skill-proposal.md) |
| 既存スキルの改善提案 | Issue |
| 原則の解釈・適用範囲の議論 | Discussions |
| 誤り・不具合の報告 | Issue |
| 実装・修正の提出 | Pull Request |

## スキルを追加する

1. `skills/<skill-name>/SKILL.md` を作成する（`skill-name` は kebab-case）
2. YAML frontmatter に `name` と `description` を必ず記載する
   - `description` には「いつこのスキルを使うか」を含める（エージェントの自動起動判定に使われる）
3. `README.md` の Skills / Status セクションを更新する
4. Pull Request を送る

### SKILL.md の書き方

```markdown
---
name: skill-name
description: What this skill does. Use when <具体的な状況>.
license: Apache-2.0
---

# タイトル

## 適用範囲の判定
（対象外なら明示して終了する条件）

## 手順
（STEP 形式で具体的に）

## 出力の原則
（推測で断定しない、指摘なしなら「なし」と書く、等）

## 免責
（法的助言ではない旨を出力に含める指示）
```

## レビュー方針

- **法解釈に関わる記述の変更**は、当法人の専門家によるレビューを経てからマージします。反映まで時間を要する場合があります。
- **断定的な法令適合性の判定を出力させる変更は受け入れません。** スキルは「観点の提示」と「専門家への接続」を行うものであり、判定を代替しません。
- ダークパターンの推奨、同意取得の形骸化に資する内容は受け入れません。

## Code of Conduct

本プロジェクトは [Contributor Covenant](./CODE_OF_CONDUCT.md) を採用しています。
