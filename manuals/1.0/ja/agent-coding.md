---
layout: docs-ja
title: エージェントコーディング
category: Manual
permalink: /manuals/1.0/ja/agent-coding.html
---

# エージェントコーディング <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

ユーザーストーリーをコーディングエージェントに渡して、BEAR.Sunday のアプリを作ります。エージェントは [BEAR.Kata](https://github.com/bearsunday/BEAR.Kata) の手順書に沿って 10 の手順を進みます。BEAR.Kata では、この進め方を**ストーリー駆動**と呼びます。

利用者に技術の質問はしません。URL やテーブルはエージェントが決め、利用者には「同じ名前のリストは作れないことにしました」のように、決めたことを報告します。利用者が承認するのは、ストーリーと画面のスクリーンショットです。

## 流れ

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 32
    wrappingWidth: 400
---
flowchart TD
  U(["利用者のストーリー"]) --> A

  subgraph A["ストーリー"]
    direction LR
    S1["1 校正<br/>stories.md"] --> OK1(("承認"))
  end

  subgraph B["設計"]
    direction LR
    S2["2 フロー<br/>tags.html"] --> S3["3 ALPS・Kata<br/>alps.json / kata.md"] --> S4["4 ワイヤーフレーム<br/>mock/"] --> OK2(("承認"))
    S4 -.-> S3
  end

  subgraph C["データの形"]
    direction LR
    S5["5 Fake データ<br/>var/fake/"] --> S6["6 JSON Schema<br/>var/json_schema/"] --> S7["7 クエリーインターフェイス<br/>src/Query/"]
  end

  subgraph D["テストと実装"]
    direction LR
    S8["8 ストーリーのテスト<br/>Stories.php / golden"] --> S9["9 SQL・実 DB<br/>var/db/sql/"] --> S10["10 ページ<br/>templates/"]
  end

  A --> B --> C --> D --> APP(["動くアプリと Story Docs"])
  D -. "応答の形" .-> C
  D -. "決め忘れたこと" .-> B
  D -. "決まりが変わる" .-> A

  classDef approve fill:#fff3cd,stroke:#d39e00,stroke-width:2px,color:#333
  class OK1,OK2 approve
```

実線は進む向き、破線は戻る向きです。黄色の丸が、利用者の承認を待つところです。各手順の 2 行目は、その手順が残すファイルです。

先の手順で決め忘れが見つかると、エージェントは前の成果物に戻って直します。利用者に見える決まりが変わるときはストーリーまで戻り、変えた決まりをもう一度承認してもらいます。

## 手元に残るもの

残るのはコードだけではありません。図の 4 つの段が残したものは、どれもアプリと同じリポジトリに入ります。

- **ストーリー** — 承認したストーリーと決まり、作らないもの（`stories.md`）
- **設計ドキュメント** — フローの目的（`tags.html`）、画面と遷移の語彙（`alps.json`）、選んだ Kata と決めたこと（`kata.md`）、承認した画面のスクリーンショット（`mock/approved/`）
- **データの形** — Fake データ、JSON Schema、クエリーインターフェイス（`src/Query/`）、SQL とマイグレーション
- **テスト** — ストーリーごとのテスト（`tests/Story/Stories.php`）と、通ったリンクの記録（golden）
- **コード** — リソースとテンプレート
- **生成する文書** — ストーリーごとのページ（Story Docs）。HTML でもたどったストーリーには、画面のスクリーンショットが付きます。コミットせず、コマンドで作り直します

それぞれの中身は、[成果物](agent-coding-artifacts.html)のページで、ToDo アプリのファイルを例に見られます。

アプリを変えるときも、ストーリーを直すところから始めます。エージェントに変更を頼むと、`stories.md` を直して承認を求め、そこから下の成果物を順に直します。

## Fake データを先に作る

Fake データは、SQL やデータベースより先に作ります。エージェントは、いつ実行しても同じ代表データを出すスクリプトを書き、`var/fake/` に JSON で出力します。項目の名前は ALPS で決めた名前です。ページを送れるだけの件数、空のリスト、すべて完了したリストのように、決まりの境目が分かる行も入れます。JSON Schema はこのデータから作り、ストーリーのテストも最初はこのデータで走ります。

この JSON は、エージェントと開発者、開発者どうしの共通言語になります。エージェントはこの手順では止まらずに先へ進みます。開発者は、リポジトリかレビューの差分で Fake データを読み、項目の名前と値がストーリーの決まりに合っているかを確かめてください。`var/fake/` はコミットするので、変わったところはレビューの差分に出ます。

## テストが確かめること

ストーリーのテストは、最初の URI から、アプリが返すリンクをたどって進みます（ハイパーメディア）。画面や API にリンクが無ければ、たどれずに落ちます。テストが通れば、利用者がそのストーリーを実際にたどれることが分かります。

同じテストを、3 つの土台で走らせます。

| 土台 | 走らせ方 | 確かめること |
|---|---|---|
| Fake データ | PHP のリソースを直接呼ぶ | 最後の状態コードとページ、応答の値、golden |
| 実 SQLite | 同じリソースを実 DB で呼ぶ | 同じく。Fake と同じ golden になること |
| HTML | HTTP サーバーを立て、ページのリンクとフォームをたどる | 最後の状態コードとページ |

golden は、たどったリンク、送ったリクエスト、状態コードを木にした、承認済みのテキストです。変わった木はテストを落とし、エージェントか開発者が読んで `story-accept` で承認するまで golden になりません。golden はコミットするので、変わり目はレビューの差分に出ます。

見た目はテストでは確かめません。承認した画面のスクリーンショットと、Story Docs のスクリーンショットで人が見ます。

テストを手で書くときは、[テスト](test.html#story-test)の「ストーリーテスト」を見てください。

> **仕様書駆動との違い**
>
> コードの前に文書を書き、人の承認を得てから作るところは、仕様書駆動と変わりません。違うのは次の 2 点です。
>
> - 利用者が見るのは、ストーリーと画面のスクリーンショットだけです。設計はエージェントが ALPS に書き、決めたことを報告します。
> - ストーリーがテストになります。ストーリーごとにリンクをたどるテストを作り、通るまで実装を続けます。Story Docs はテストを走らせて作り直すので、コードとずれません。

## ストーリーの書き方

1 本を「（誰）として、（したいこと）。（理由）のため。」の 1 文で、普段の言葉で書きます。

- 1 本には、したいことを 1 つだけ書きます。
- 知っている決まりがあれば、ストーリーの下に書き添えます（例: 同じ名前のリストは 2 つ作れない）。
- 画面の作りや技術の言葉は書きません。得たいことだけを書きます。

理由や決まりが足りなくても、エージェントが補って `stories.md` に書き、補ったところを報告します。エージェントが訊くのは、使う人とログインについてだけです。校正したあとの例は、ToDo アプリの [stories.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/stories.md) にあります。

## はじめかた

空のディレクトリでコーディングエージェントを開き、次の文に続けてストーリーを渡します。

```text
https://github.com/bearsunday/BEAR.Kata を clone し、
examples/apps/todo/tutorial/README.md と docs/ja/story-driven.md を読んで、
次のストーリーを BEAR.Sunday のアプリにしてください。
アプリはこのディレクトリに作り、足りないツールはインストールしてください。

# ToDo

やることを忘れたくない。

- 利用者として、やることをリストに分けたい。仕事と私用を混ぜないため。
- 利用者として、期日と優先度を付けて ToDo を書き留めたい。忘れずに着手するため。
- 利用者として、終わった ToDo に印を付けたい。進み具合を把握するため。
```

BEAR.Kata の clone とツールのインストールは、エージェントが行います。エージェントが使うツールは次のとおりです。

- PHP 8.5 以上と Composer
- [asd](https://github.com/alps-asd/app-state-diagram) 2.4.0 と `jq`
- ヘッドレス Chrome（スクリーンショットを撮るときだけ）

そのあと利用者がすることは、次の 3 つです。

1. 使う人やログインについての質問に答えます。
2. `stories.md` を読み、承認します。
3. 画面のスクリーンショットを見て、承認します。

空のディレクトリから始めるこの手順は、まだ通しで試していません。エージェントが clone やインストールでつまずいたときは、[チュートリアルの前提](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md#前提)を見てください。

## 詳細

- [ストーリー駆動チュートリアル](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md) — ToDo アプリを 10 章で作ります。図の手順 1〜10 が章に対応します。
- [エージェント向け手順書](https://github.com/bearsunday/BEAR.Kata/blob/1.x/docs/ja/story-driven.md) — エージェントが従う手順と、成果物の一覧です。
