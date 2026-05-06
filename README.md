# hackathon-aidlc

AWSハッカソン用プロジェクト。AI-DLC (AI-Driven Development Life Cycle) ワークフローに沿って開発します。

## 概要

(プロジェクトの目的・解決したい課題をここに記載)

## 開発ワークフロー

このリポジトリは [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) v0.1.8 を取り込んでいます。
Claude Code 上で `Using AI-DLC, ...` と入力して開発を開始してください。

- `CLAUDE.md` - メインワークフロー規則 (Claude Code が自動読込)
- `.aidlc-rule-details/` - 段階別の詳細規則
- `aidlc-docs/` - AI-DLC が生成する仕様書・設計書 (実行時に作成)

## ライセンス

このリポジトリには以下のサードパーティ由来物が含まれます:

- `CLAUDE.md` および `.aidlc-rule-details/` 配下: [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) v0.1.8 由来 (MIT-0)。ライセンス本文は `LICENSES/awslabs-aidlc-workflows-MIT-0.txt`
- 詳細は `THIRD_PARTY_NOTICES.md` を参照

プロジェクト本体のコードのライセンスは後日決定します。それまでは root に `LICENSE` ファイルを置かないことで、リポジトリ全体のライセンスを未定として明示します。