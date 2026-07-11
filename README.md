# PbD Skills — Privacy by Design Skills for AI Coding Agents

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Status: Early Development](https://img.shields.io/badge/Status-Early%20Development-orange.svg)](#status)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-8A2BE2.svg)](https://code.claude.com/docs/en/plugins)

一般社団法人 **Privacy by Design Lab** が公開する、プライバシー・バイ・デザイン（PbD）の7原則を AI コーディングエージェントの設計・実装・レビュー工程に組み込むための **Agent Skills** 集です。

> ⚠️ **本リポジトリの成果物は法的助言ではありません。** 実務適用にあたっては必ず有資格の専門家の確認を受けてください。詳細は [DISCLAIMER.md](./DISCLAIMER.md) を参照してください。

---

## Why

LLM コーディングエージェントは「動くコード」を高速に書きます。しかし、

- 個人データを**必要以上に収集・保持するスキーマ**を平然と提案する
- ログに**個人識別子を素通し**で出力する
- 同意フローを**チェックボックス1つ**で済ませる
- プライバシー保護を**デフォルトでオフ**にする

といった設計を、明示的に指示しない限り止めることはありません。**セキュリティには linter があるのに、プライバシーには無い。** 本プラグインはその欠落を埋め、PbD の観点をエージェントのワークフローに常駐させることを目的とします。

## Status

🚧 **Early development (v0.1.0)**

| Skill | 状態 |
| --- | --- |
| `pbd-review` | 🟡 Draft — 初版を実装中 |
| `data-minimization` | ⚪ Planned |
| `dpia-assist` | ⚪ Planned |
| `consent-design` | ⚪ Planned |
| `privacy-notice` | ⚪ Planned |

## Skills

### `pbd-review`
設計ドキュメント・データモデル・実装コードを PbD 7原則の観点でレビューし、原則ごとの指摘と改善案を提示します。

### `data-minimization`（予定）
DB スキーマ、API レスポンス、ログ出力に含まれる個人データを棚卸しし、目的に照らして不要なフィールドを特定します。

### `dpia-assist`（予定）
DPIA / PIA のドラフトを、対象システムの設計情報から構造化して生成します。

### `consent-design`（予定）
同意取得の UI / フローを、有効な同意の要件（自由・特定・十分な情報・不明確でない）に照らして評価します。

### `privacy-notice`（予定）
プライバシーポリシー草案と、実際のデータ処理実態との整合性を突き合わせます。

## Installation

Claude Code:

```bash
/plugin marketplace add Privacy-by-Design-Lab-jp/privacy-by-design-skills
/plugin install privacy-by-design-skills@pbd-lab
```

ローカルで試す場合:

```bash
git clone https://github.com/Privacy-by-Design-Lab-jp/privacy-by-design-skills.git
claude --plugin-dir ./privacy-by-design-skills
```

## Usage

インストール後、スキルはタスク内容に応じて自動的に呼び出されます。明示的に指定する場合:

```
> このユーザー登録APIの設計を privacy-by-design-skills:pbd-review でレビューして
```

## Principles

Ann Cavoukian による Privacy by Design の7原則に準拠します。

| # | 原則 | 対応スキル |
| --- | --- | --- |
| 1 | Proactive not Reactive; Preventative not Remedial | `pbd-review` |
| 2 | Privacy as the Default Setting | `pbd-review`, `consent-design` |
| 3 | Privacy Embedded into Design | `pbd-review` |
| 4 | Full Functionality — Positive-Sum, not Zero-Sum | `pbd-review` |
| 5 | End-to-End Security — Full Lifecycle Protection | `data-minimization` |
| 6 | Visibility and Transparency — Keep it Open | `privacy-notice` |
| 7 | Respect for User Privacy — Keep it User-Centric | `consent-design` |

## Repository Structure

```
privacy-by-design-skills/
├── .claude-plugin/
│   ├── plugin.json          # プラグイン manifest
│   └── marketplace.json     # マーケットプレイス登録
├── skills/
│   └── pbd-review/
│       └── SKILL.md
├── docs/                    # 原則マッピング・参考文献
├── DISCLAIMER.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## Contributing

Issue / Discussion / Pull Request を歓迎します。スキルの提案、既存スキルの改善、原則マッピングの議論など、どなたでもご参加ください。詳細は [CONTRIBUTING.md](./CONTRIBUTING.md) を参照してください。

法解釈に関わる記述の変更については、当法人の専門家によるレビューを経てからマージします。

## Governance

本リポジトリは一般社団法人 Privacy by Design Lab が維持管理します。スキルの内容に関する最終的な責任は当法人が負いますが、[DISCLAIMER.md](./DISCLAIMER.md) に記載の免責事項が適用されます。

## Disclaimer

本リポジトリが提供するスキルおよびその出力は、情報提供を目的とするものであり、**法的助言を構成するものではありません**。GDPR、個人情報保護法その他の法令への適合性について、いかなる保証も行いません。詳細は [DISCLAIMER.md](./DISCLAIMER.md) を参照してください。

## License

[Apache License 2.0](./LICENSE) © Privacy by Design Lab

ドキュメント（`docs/` 配下および各 `SKILL.md` の解説部分）は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) でも利用できます。
