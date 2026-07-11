# PbD Skills — Privacy by Design Skills for AI Coding Agents

一般社団法人 Privacy by Design Lab が公開する、
プライバシー・バイ・デザイン（PbD）の7原則を AI エージェントの
設計・実装・レビュー工程に組み込むための Agent Skills 集です。

## Why
LLMコーディングエージェントは「動くコード」は書けますが、
個人情報の最小化・目的外利用の防止・デフォルトでのプライバシー保護は
明示的に指示しない限り考慮されません。本プラグインはその欠落を埋めます。

## Status
🚧 Early development (v0.0.1) — スキル定義はこれから追加します。

## Roadmap (予定スキル)
- `pbd-review` : 設計・コードのPbD観点レビュー
- `dpia-assist` : DPIA / PIA のドラフト支援
- `data-minimization` : スキーマ・ログの個人データ最小化チェック
- `consent-design` : 同意取得UI/フローの設計レビュー
- `privacy-notice` : プライバシーポリシー草案の整合性チェック

## Installation
（Claude Code）
/plugin marketplace add privacy-by-design-lab/pbd-skills
/plugin install pbd-skills@pbd-lab

## Principles
Ann Cavoukian の PbD 7原則に準拠。（各原則へのマッピング表は今後追加）

## Disclaimer
本リポジトリの出力は法的助言ではありません。実務適用にあたっては
必ず有資格の専門家の確認を受けてください。→ DISCLAIMER.md

## License
Apache-2.0 / © Privacy by Design Lab

## Contributing
Issue / Discussion を歓迎します。
