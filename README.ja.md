# Rights Layer 仕様（日本語概要）

**ステータス: ドラフト v0.1.0 — 未公開。内容はすべて確定前です。**

Rights Layer は、社会に存在する**権利**を共通に表現するための、公開の概念レイヤー仕様です。
行政・医療・建設・教育・不動産・保険・金融・ソフトウェアライセンス・会員サービス・
サブスクリプション・株式・著作権・特許権・国家資格・運転免許など、
それぞれ独自のデータモデルで管理されている「権利」を、同じ構造で表現できるようにします。

English version: [README.md](README.md)

## Rights Layer とは

各制度は今後もそれぞれのシステムで権利を管理し続けます。Rights Layer はそれらを
**置き換えません**。あらゆる権利を同じ形で表現できる**共通概念レイヤー**を定義します。

> **権利（Right）** は **主体（Subject）** が保有し、**根拠（Source）** に基づいて存在する。
> 権利は **行使事項（Action）** を通じて行使される。各 Action は0件以上の
> **適格要件（Eligibility）** を持ち、各 Eligibility はちょうど一つの要件を表す。
> 各 Eligibility には外部から一対一で Boolean の **適格要件応答（Eligibility Response）**
> が提示され、すべてが true のときにのみ **判定（Decision）** が成立する。
> **行使（Exercise）** は Decision 成立後に Action が実際に行われた事実であり、
> すべては追記専用の **イベント（Event）** 履歴として記録される。

```mermaid
flowchart LR
    S[Source 根拠] --> R[Right 権利] --> A[Action 行使事項] --> E["Eligibility 適格要件 0..n"] --> ER["Eligibility Response 適格要件応答 1:1"] --> D[Decision 判定] --> X[Exercise 行使] --> XE[Exercise Event 行使イベント]
```

設計上の基本方針:

- 権利は究極的には「**ある／ない**」の存在として扱う。種類は権利の分類ではなく
  **Action** に存在する。
- **一つの Eligibility はちょうど一つの適格要件**を表す。10件の要件が必要なら
  10件の Eligibility を定義する。
- 各 Eligibility への応答は外部から提示される **Boolean（true / false）** であり、
  中間値は存在しない（応答が無い場合は「未応答」として扱う）。応答は
  **真正性（Authenticity）と完全性（Integrity）** を確認可能でなければならないが、
  その実現方式は規定しない。
- **Decision** は、Action に関連するすべての Eligibility に検証可能な応答が存在し、
  すべて true の場合にのみ成立する（AND のみ）。
- コアモデルに **Context は存在しない**。評価材料の収集・環境情報・評価ロジックは
  すべてレイヤーの外部責務である。
- すべての権利は少なくとも1つの**根拠**（法律・契約・登記・判決・行政処分・相続・
  資格付与・条例）を参照する。Rights Layer は根拠そのものではなく、
  **根拠を参照できる構造**を定義する。
- 現在の状態は**履歴（追記専用イベント）**によって説明される。

## Rights Layer でないもの

- 製品・ライブラリ・サービスではありません。
- 記録の原本（System of Record）ではありません。既存の登記・台帳・レジストリが
  引き続き正であり続けます。
- 執行・認証・トラストの仕組みではありません。
- 特定のベンダー・製品・クラウド・データベース・認証方式・ブロックチェーン・
  セキュリティ技術に依存しません（[Core Principles](docs/core-principles.md) 参照）。

## ドキュメント構成

主要文書は英語で記述されています。全体の一覧は [README.md](README.md) の
Documents 表を参照してください。中心となるのは次の4つです。

1. [Terminology（用語定義・規範）](docs/terminology.md)
2. [Conceptual Model（概念モデル・規範）](docs/conceptual-model.md)
3. [Data Model（データモデル・規範）](docs/data-model.md)
4. [JSON Schema（機械可読スキーマ）](schema/rights-layer.schema.json)

同一モデルで7分野（運転免許・医療・建設・保険・不動産・株式・サブスクリプション）を
表現した[ユースケース集](docs/use-cases/index.md)と、スキーマ検証済みの
[JSON サンプル](examples/)があります。

## ステータスとライセンス

本仕様はドラフトです。プロジェクトドメインは `rights-layer.org` であり、
名前空間 URI `https://rights-layer.org/ns/v0` は確定済みです。

ライセンスは、仕様書本文が **CC BY 4.0**、JSON Schema・JSON-LD Context・
サンプルが **CC0 1.0**（パブリックドメイン提供）です。
詳細は [LICENSE.md](LICENSE.md)、選定の比較検討は
[License Guide](docs/license-guide.md) を参照してください。
