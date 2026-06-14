---
name: aws-knowledge-mcp
description: Answers AWS questions, design reviews, and implementation guidance using AWS Knowledge MCP to verify against official AWS documentation. Use when the user asks about AWS services, architecture, IAM, networking, CDK, CloudFormation, troubleshooting, regional availability, quotas, best practices, or requests AWS resource or infrastructure design or creation.
---

# AWS Knowledge MCP による公式ドキュメント確認

AWS に関する**質問への回答**、**設計検討**、**設計書・IaC・設定の作成指示**では、回答や成果物を書く**前に**必ず **AWS Knowledge MCP** で公式情報を確認する。記憶・推測だけで AWS の仕様・制限・ベストプラクティスを断定しない。

## 対象

- **質問への回答**: 仕様、挙動、制限、料金・クォータ、トラブルシューティング
- **設計・検討**: アーキテクチャ、セキュリティ、ネットワーク、可用性、コスト
- **作成・更新**: 設計書、Runbook、CloudFormation / CDK、タスク定義、ポリシー、構成例

## 省略禁止

- MCP による公式情報の照合を省略しない
- 検索結果の `context`（抜粋）だけで回答を確定しない — 必ず `read_documentation` で本文を読む
- 「おそらく」「一般的には」だけで AWS の設計や回答を確定させない

## MCP サーバー

- **設定名**: `aws-knowledge-mcp-server`（`~/.cursor/mcp.json`）
- **CallMcpTool の server**: 多くの環境では `user-aws-knowledge-mcp-server`。呼び出し前に MCP ツール記述子のスキーマを確認する
- **使用前**: 各ツールの JSON スキーマを読んでから `CallMcpTool` を呼ぶ

## 基本ワークフロー

```
Task Progress:
- [ ] 1. 要件を分解（サービス・機能・リージョン・IaC 有無）
- [ ] 2. aws___search_documentation で公式情報を検索
- [ ] 3. aws___read_documentation で関連 URL の本文を読む
- [ ] 4. 必要なら追加検索・recommend・regional 確認
- [ ] 5. 確認内容に基づき回答・設計・成果物を作成
- [ ] 6. 根拠となったドキュメント URL を回答に含める
```

### Step 1: 検索（必須）

`aws___search_documentation` を最初に使う。

```json
{
  "search_phrase": "ECS Fargate task definition container health check",
  "topics": ["general"],
  "limit": 5
}
```

- 1 回で不十分なら、別のキーワードや topic で再検索する
- 検索結果に `skill_name` がある場合のみ、後段で `aws___retrieve_skill` を使う（推測で skill 名を作らない）

### Step 2: 本文読取（必須）

`aws___read_documentation` で上位 URL を 2〜5 件まとめて読む。

```json
{
  "requests": [
    {
      "url": "https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html",
      "max_length": 8000
    }
  ]
}
```

- 長文は `start_index` / ToC の文字位置で続きを読む
- 切り詰められただけで回答できない場合は、読み取りを続ける

### Step 3: 補助ツール（必要時）

| 状況 | ツール |
|------|--------|
| 関連ページの探索 | `aws___recommend` |
| リージョン別の提供状況（既知の製品名・API・CFN 型） | `aws___get_regional_availability` |
| リージョン一覧 | `aws___list_regions` |
| 検索で見つかった AWS エージェント Skill | `aws___retrieve_skill`（`search_documentation` 後のみ） |

## トピック選択（topics）

| 用途 | topic |
|------|--------|
| アーキテクチャ・ベストプラクティス・概要 | `general` |
| API / SDK / CLI の実装 | `reference_documentation` |
| 新機能・What's New | `current_awareness` |
| エラー・障害調査 | `troubleshooting` |
| CDK 概念・CLI | `cdk_docs` |
| CDK サンプル・パターン | `cdk_constructs` |
| CloudFormation テンプレート | `cloudformation` |
| Amplify | `amplify_docs` |
| 手順付きドメイン Skill の探索 | `agent_skills` |

最大 3 topic まで指定可。迷ったら `general` から始め、不足分を追加検索する。

## 回答・設計の書き方

1. **公式情報を優先** — MCP で確認した内容を根拠にする
2. **出典を明示** — 参照した docs.aws.amazon.com 等の URL を列挙
3. **不確実性を分離** — ドキュメントに無い点は「未確認」と明記し、追加調査や AWS サポート確認を提案
4. **リージョン・時点に注意** — 機能提供や制限はリージョン・時期で変わる場合がある

## MCP が使えない場合

- ユーザーに AWS Knowledge MCP の有効化を案内する
- WebFetch 等の代替は最終手段とし、公式ドキュメント URL を明示して取得する
- それでも確認できない場合は推測で確定せず、不明点を伝える

## 対象例

- 「CloudFront で〇〇はできるか」「ALB のタイムアウト上限は？」
- VPC / サブネット / セキュリティグループ設計
- ECS / Lambda / S3 / RDS / IAM ポリシーの設計・記述
- CDK / CloudFormation のリソース定義
- AWS エラーコードの原因調査と対処
