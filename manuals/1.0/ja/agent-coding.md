---
layout: docs-ja
title: エージェントコーディング
category: Manual
permalink: /manuals/1.0/ja/agent-coding.html
---

# エージェントコーディング <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

利用者が書いたユーザーストーリーを、コーディングエージェントが BEAR.Sunday のアプリにします。エージェントは [BEAR.Kata](https://github.com/bearsunday/BEAR.Kata) の手順に沿って進み、ストーリーに足りない決まりは利用者に訊くか、補って知らせます。利用者が承認するのは、ストーリーと画面の 2 か所です。

## 流れ

```mermaid
flowchart TD
  S[ストーリー] --> Q[足りない決まりを訊く・補う]
  Q --> A1{ストーリーの承認}
  A1 --> P[ALPS と画面の絵]
  P --> A2{画面の承認}
  A2 --> I[Kata に沿った実装]
  I --> T[ストーリーのテスト]
  T --> App[動くアプリ]
```

ひし形が、利用者が承認するところです。

## はじめかた

1. [チュートリアルの前提](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md#前提)にあるツールを入れます。
2. BEAR.Kata を clone します。

    ```bash
    git clone https://github.com/bearsunday/BEAR.Kata.git
    cd BEAR.Kata
    ```

3. そのディレクトリでコーディングエージェントを開き、次の文に続けてストーリーを渡します。

    ````text
    利用者から受け取ったストーリーを、BEAR.Sunday のアプリにしてください。
    作り方は examples/apps/todo/tutorial/README.md にあります。

    ```
    # アプリの名前

    困っていること。

    - 〇〇として、〜したい。
    - 〇〇として、〜したい。
    ```
    ````

進め方の詳細は、[ストーリー駆動チュートリアル](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md)にあります。
