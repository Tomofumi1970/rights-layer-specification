# Rights Layer

**デジタル権利を記述するための、一つのオープン標準。**

Rights Layer は、権利 — 誰が保有し、何を許可し、何を根拠とし、どの要件の下にあるか —
を、単一の機械可読でベンダー中立なモデルで表現するためのオープン仕様です。
デジタル資産（AI データセット、ソフトウェア、画像、映像、3D モデル）にも、
制度に根ざした権利（免許、保険金請求、株式）にも、同じように適用できます。

**ステータス: ドラフト v0.1.0** · [仕様書](docs/index.md) ·
[クイックスタート](#クイックスタート) · [サンプル](examples/) ·
[English README](README.md)

---

## なぜ Rights Layer が必要か

HTTP は機械同士の通信を標準化しました。OAuth は認可を、JSON Schema は
データ検証を標準化しました。いずれも、互換性のない製品固有の慣行の乱立を、
一つの中立で共有されたモデルに置き換えたものです。

権利情報には、そのようなモデルがまだ存在しません。このプロジェクトは、
それを定義するために存在します。

*（これらの比較は、Rights Layer が果たそうとする「役割」を説明するための
ものであり、同等の普及度を主張するものではありません。）*

## 課題

「これを使ってよいか、その根拠は何か」という単純な問いへの答えが、今日は
機械が確実に読めない形式に分散しています。ライセンス、契約、利用規約、
AI 学習許可、著作権表示、商用利用条件は、PDF・利用規約ページ・製品独自の
JSON・組織内データベースのそれぞれに、それぞれの語彙で（あるいは散文で
のみ）存在します。「何が許可されているか」を知る必要のあるシステムは、
毎回独自の表現を作っています。権利の共通機械可読モデルが存在しないのです。

## 解決

Rights Layer はその共通モデルを定義します。あらゆる分野のあらゆる権利を、
同じ少数の概念で表現します。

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

Rights Layer は権利を**記述**します。執行はしません。既存の登記・台帳・
ライセンスシステム・契約が引き続き正であり、Rights Layer の表現はそれらを
参照します — 置き換えることはありません。

## 位置づけ

| 標準 | 目的 |
|---|---|
| HTTP | 通信 |
| OAuth | 認可 |
| JSON Schema | データ検証 |
| JSON-LD | リンクトデータ |
| **Rights Layer** | **権利記述** |

Rights Layer はこれらと競合せず、組み合わせて使います。文書は JSON Schema で
検証できる素の JSON であり、必要なら JSON-LD として解釈でき、任意のトランス
ポート・認可方式の上を流れます。OAuth、Verifiable Credentials、DID、ODRL、
XACML など14標準との[詳細比較](docs/comparison.md)があります。

## 特徴

- **ベンダー中立** — 特定の企業・製品・クラウド・データベース・認証方式・
  ブロックチェーン・セキュリティ技術に依存しません
- **JSON ネイティブ** — 公開 [JSON Schema](schema/rights-layer.schema.json) で検証できる素の JSON
- **JSON-LD 互換** — 任意で使える [Context](context/rights-layer.jsonld) が全用語を安定 IRI に対応付け
- **機械可読かつ人間可読** — すべての要件は平文の記述と、Boolean で答えられる構造の組
- **検証可能性を前提とした設計** — 外部応答は真正性・完全性を確認可能でなければならない（方式は自由）
- **曖昧さなき拡張性** — プロファイルと `extensions` で語彙を拡張、コア概念の意味は一つ（[原則 P0](docs/core-principles.md)）
- **実装独立** — 適合性は文書に対してのみ定義され、API やアーキテクチャには課されません
- **オープン標準** — 本文 CC BY 4.0、スキーマ・サンプル CC0、公開 [RFC プロセス](docs/rfc-process.md)

## ユースケース

同一モデルがデジタル資産の権利と制度上の権利の両方を記述します。
AI データセット（`train-model` 等の Action と「非商用研究に限る」等の要件）、
ソフトウェアライセンス、デジタルコンテンツ、医療データ、特許、研究データ、
3D モデル、CAD、画像、映像、契約 — 詳細は [README（英語）](README.md#use-cases)
の一覧表を参照してください。

制度分野の完全なワークスルー7件（スキーマ検証済み）:
[運転免許](docs/use-cases/driving-licence.md) ·
[医療](docs/use-cases/healthcare.md) ·
[建設](docs/use-cases/construction.md) ·
[保険](docs/use-cases/insurance.md) ·
[不動産](docs/use-cases/real-estate.md) ·
[株式](docs/use-cases/shares.md) ·
[サブスクリプション](docs/use-cases/subscription.md)

## クイックスタート

5分で試せます（Python または任意の JSON Schema 2020-12 バリデータ）。

```bash
git clone https://github.com/Tomofumi1970/rights-layer-specification.git
cd rights-layer-specification
pip install check-jsonschema
check-jsonschema --schemafile schema/rights-layer.schema.json examples/driving-licence.json
```

続いて [Introduction](docs/introduction.md) と
[サンプルガイド](docs/examples.md) を読み、自分の分野の権利を記述して
同じコマンドで検証してください。最小の文書例は
[README（英語）のクイックスタート](README.md#quick-start)にあります。

## バリデータと SDK（予定）

- **バリデータ**: ホスト型バリデータと専用 CLI を計画中（現状は汎用 JSON Schema ツールで検証可能）
- **SDK**: Python / TypeScript / Rust / Java / Go を計画中（未着手、コントリビューション歓迎）

仕様は SDK なしでも使えるよう設計されています（素の JSON + CC0 スキーマ）。

## ロードマップ

| バージョン | 内容 |
|---|---|
| **v0.1**（現在） | ドラフト公開: 用語・概念モデル・データモデル・JSON Schema・JSON-LD・検証済みサンプル7件 |
| **v0.2** | コミュニティレビュー、プロファイル機構の精緻化、バリデータ CLI プロトタイプ |
| **v0.5** | 適合性テストスイート、リファレンスバリデータ、最初の SDK（Python / TypeScript）、追加プロファイル |
| **v1.0** | 安定版: 複数分野の独立実装、セキュリティ・プライバシーレビュー完了、以後の後方互換性保証 |

詳細: [ROADMAP.md](ROADMAP.md)

## 設計原則

仕様自体が[11の明示的な原則](docs/core-principles.md)に統治されています。
中立（P1）・単純（権利は「ある／ない」、1 Eligibility = 1 要件、応答は
Boolean）・曖昧さなき拡張性（P0）・人間と機械の両方が読める・記述であって
執行ではない（P7）・長期安定（追記専用履歴、公開 RFC プロセス、v1.0 以降の
後方互換性保証）。原則に反する変更は却下されるか、先に原則自体を公開の場で
改定する必要があります。

## FAQ / 貢献

よくある質問（DRM なのか？ 既存レジストリを置き換えるのか？ なぜ Boolean
応答なのか？）は [FAQ](FAQ.md) へ。参加方法は [CONTRIBUTING.md](CONTRIBUTING.md)
へ — クイックスタートを試して詰まった点を報告するだけでも立派な貢献です。

## ステータスとライセンス

本仕様はドラフトです。プロジェクトドメインは `rights-layer.org` であり、
名前空間 URI `https://rights-layer.org/ns/v0` は確定済みです。

ライセンスは、仕様書本文が **CC BY 4.0**、JSON Schema・JSON-LD Context・
サンプルが **CC0 1.0**（パブリックドメイン提供）です。
詳細は [LICENSE.md](LICENSE.md) を参照してください。
