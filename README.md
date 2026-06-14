# aws-knowledge-mcp-skill

AIエージェント向けの **Agent Skill** です。AWS に関する質問・設計・IaC 作成の前に、**AWS Knowledge MCP** で公式ドキュメントを確認するワークフローをエージェントに従わせます。

推測や記憶だけで AWS の仕様・制限・ベストプラクティスを断定しないことを目的としています。

## 特徴

- AWS 公式ドキュメントを **検索 → 本文読取** してから回答・設計を行う
- 質問回答、設計検討、CloudFormation / CDK、Runbook 作成など幅広い AWS タスクに対応
- 参照した公式 URL を回答に含めるよう指示
- リージョン別提供状況や CDK / CloudFormation など、用途に応じた検索トピックの使い分けを定義

## 前提条件

- **AWS Knowledge MCP Server** が利用可能であること

## セットアップ

### 1. AWS Knowledge MCP Server を有効化

`mcp.json` 以下を追加します。

```json
{
  "mcpServers": {
    "aws-knowledge-mcp-server": {
      "url": "https://knowledge-mcp.global.api.aws"
    }
  }
}
```

### 2. 本 Skill をインストール

#### プロジェクトで使う場合

リポジトリをクローンするか、`.agents/skills/aws-knowledge-mcp/` をプロジェクトに配置します。

#### 個人 Skill として使う場合

```bash
mkdir -p ~/.agents/skills
cp -r .agents/skills/aws-knowledge-mcp ~/.agents/skills/
```

## 使い方

Skill が有効な状態で、Cursor Agent に AWS 関連の依頼を出します。例:

- 「CloudFront で〇〇はできるか教えて」
- 「ALB のタイムアウト上限は？」
- 「VPC / サブネット / セキュリティグループの設計を検討して」
- 「ECS タスク定義のヘルスチェックを CloudFormation で書いて」
- 「この AWS エラーコードの原因と対処を調べて」

エージェントは Skill に従い、おおよそ次の流れで動作します。

1. 要件を分解（サービス・機能・リージョン・IaC の有無）
2. `aws___search_documentation` で公式情報を検索
3. `aws___read_documentation` で関連ページの本文を読む
4. 必要に応じて `aws___recommend` / `aws___get_regional_availability` 等を利用
5. 確認内容に基づいて回答・設計・成果物を作成
6. 根拠となったドキュメント URL を回答に含める

## リポジトリ構成

```
.agents/
└── skills/
    └── aws-knowledge-mcp/
        └── SKILL.md    # Skill 本体（エージェント向け指示）
```

## Skill がカバーする主な MCP ツール

| ツール | 用途 |
|--------|------|
| `aws___search_documentation` | 公式ドキュメントの検索（最初に使用） |
| `aws___read_documentation` | 検索結果 URL の本文読取（必須） |
| `aws___recommend` | 関連ページの探索 |
| `aws___get_regional_availability` | リージョン別の提供状況確認 |
| `aws___list_regions` | リージョン一覧 |
| `aws___retrieve_skill` | 検索で見つかった AWS エージェント Skill の取得 |

## 検索トピック（topics）の例

| 用途 | topic |
|------|--------|
| アーキテクチャ・ベストプラクティス | `general` |
| API / SDK / CLI | `reference_documentation` |
| 新機能・What's New | `current_awareness` |
| トラブルシューティング | `troubleshooting` |
| CDK | `cdk_docs` / `cdk_constructs` |
| CloudFormation | `cloudformation` |

詳細は [SKILL.md](.agents/skills/aws-knowledge-mcp/SKILL.md) を参照してください。

## 参考リンク

- [AWS MCP Servers (awslabs/mcp)](https://github.com/awslabs/mcp)
- [AWS Agent Toolkit - AWS MCP Server セットアップ](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html)

## ライセンス

MIT
