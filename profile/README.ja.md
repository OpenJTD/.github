# OpenJTD

[English](https://github.com/OpenJTD/.github/blob/main/profile/README.md)

**一太郎の文書を、世代を超えて読み継げるように。**

OpenJTD は、一太郎で使われる文書形式 JTD・JTT・JTTC の調査、文書化、保存に取り組むオープンソースコミュニティです。

共同研究、公開仕様、再現可能な検証、独立したソフトウェア実装を通じて、さまざまなプラットフォームやアプリケーションからこれらの文書形式を利用できるようにすることを目指しています。

## プロジェクト

| プロジェクト | 概要 |
|---|---|
| [spec](https://github.com/OpenJTD/spec) | 文書形式に関する共同研究、仕様書、RFC。 |
| [corpus](https://github.com/OpenJTD/corpus) | 検証用文書、参考資料、再現可能なテストケース。 |
| [rjtd](https://github.com/OpenJTD/rjtd) | 文書の解析、抽出、描画、編集を行う独立した Rust 実装。 |
| [Nihime (二姫)](https://github.com/OpenJTD/nihime) | 一太郎文書に対応するオープンソースのデスクトップ・Web ワープロ。 |

[rjtd ビューアを試す](https://openjtd.github.io/rjtd/) · [Nihime を見る](https://openjtd.github.io/nihime/) · [仕様を読む](https://github.com/OpenJTD/spec)

## OpenJTD の意義

文書は、私たちが共有する文化的・歴史的な記録の一部です。作成された当時のソフトウェアやプラットフォームに依存することなく、将来もアクセスできることが望まれます。

OpenJTD は、一太郎文書を理解するための知見を公開し、デジタル保存、アクセシビリティ、相互運用性、新たなツールの開発を支えることを目指しています。

## 私たちの原則

- **知見の公開：** 文書形式の調査結果や技術的な知見を公開する。
- **再現可能な研究：** 検証可能な根拠に基づいて仕様を記述し、未解明の点も明記する。
- **独立した実装：** 技術や目的の異なるプロジェクト同士の共存と協力を促す。
- **コミュニティによる協力：** 議論、貢献、相互レビューによって知見を育てる。
- **先行研究への敬意：** このエコシステムを可能にした研究と貢献を尊重する。

## Beyond OpenJTD

先行研究を受け継ぎながら、OpenJTD の研究や実装は、コード、知見、検証資料をさまざまな方向へ発展させる独立したプロジェクトのエコシステムの一部となっています。

| プロジェクト | OpenJTD との関わり |
|---|---|
| [Shiki Platform](https://github.com/imanect-labs/shiki-platform/blob/main/docs/jtd/fork-policy.md) | Rust 実装のフォークを維持。 |
| [Tika JTD+](https://github.com/KHiyowa/tika-jtd) | rjtd をフォークし、JVM 向けの文書抽出用に再設計。 |
| [jtdlib](https://github.com/omote-masahito/jtdlib) | 共有仕様を参考にした独立した Python 実装。 |
| [EZPZ File JTD](https://github.com/ezpzfile/ezpzfile-jtd/blob/main/NOTICE) | OpenJTD の仕様を参照する独立した JTD 実装。 |
| [ibisOffice](https://github.com/ibisjp/ibis-office/issues/80) | 公開された形式研究を参考にした独自の JTD 対応。 |
| [KUKAN](https://github.com/kukan-project/kukan/blob/main/docs/adr/jp/051-ichitaro-text-extraction.md) | OpenJTD の仕様を参考にしたテキスト抽出。 |
| [Qolédé](https://github.com/qolede/qolede/commit/fe8dff615cad459766f2fec2b64324a6db99966e) | 描画研究に OpenJTD の検証資料を利用。 |
| [Weavon](https://github.com/weavon/weavon/blob/main/plugins/packs/regional/NOTICE.md) | 公開された JTD 形式研究を参照。 |

このエコシステムを広げる独立したプロジェクトや貢献を歓迎します。上記のプロジェクトはそれぞれ独自の運営方針、目的、開発プロセスを持っています。掲載は所属関係や推奨を意味するものではありません。

## コントリビューション

一太郎文書の理解と保存に関心を持つすべての方の参加を歓迎します。

- **spec** で形式に関する知見を共有し、RFC を提案する。
- **corpus** に再配布可能なサンプル文書や検証ケースを提供する。
- 実装やアプリケーションを改善する、あるいは独自の実装を開発する。
- Issue の報告、調査結果の共有、技術的な議論に参加する。

各リポジトリの貢献ガイドラインとライセンスをご確認ください。

OpenJTD は独立したオープンソース活動であり、株式会社ジャストシステムとは関係ありません。
