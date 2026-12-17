---
layout: docs-ja
title: URIテンプレート
category: Manual
permalink: /manuals/1.0/ja/uri_template.html
---

# URIテンプレート

BEARのURIテンプレートは[RFC 6570](https://datatracker.ietf.org/doc/html/rfc6570)に従います。`uri_template()`関数が変数を値に置き換えてURIを作ります。

```php
echo uri_template('app://self/tag{?id}', ['id' => 7]);
// app://self/tag?id=7
```

## 使われる場所

| 場所 | 変数に入る値 |
|---|---|
| `#[Link]`の`href` | リソースの`$body` |
| `#[Embed]`の`src` | リクエストメソッドの引数 |
| `uri_template()`の直接の呼び出し | 第2引数の配列 |
| `#[Pager]`の`template` | ページ番号 |
| `#[DependsOn]`・`#[Purge]`・`#[Refresh]`のURI | [キャッシュ](cache.html)を参照 |

## 記法

BEARでよく使うのは`{x}`と`{?x}`です。値がないかもしれないパラメーターには`{?x}`を使います。

| 記法 | テンプレート | 値がない | x=7 |
|---|---|---|---|
| `{x}` | `tag?id={x}` | `tag?id=` | `tag?id=7` |
| `{+x}` | `/{+x}` | `/` | `/7` |
| `{?x}` | `tag{?x}` | `tag` | `tag?x=7` |
| `{&x}` | `tag?a=1{&x}` | `tag?a=1` | `tag?a=1&x=7` |
| `{/x}` | `tag{/x}` | `tag` | `tag/7` |
| `{.x}` | `tag{.x}` | `tag` | `tag.7` |
| `{;x}` | `tag{;x}` | `tag` | `tag;x=7` |
| `{#x}` | `tag{#x}` | `tag` | `tag#7` |

（`app://self/`は省略しています）

値がない（キーがない、または`null`の）とき、`{x}`と`{+x}`は空の文字列になり、前後の文字は残ります（`?id=`）。それ以外の記法は、記法の文字（`?`、`&`、`/`、`.`、`;`、`#`）ごと消えます。空の文字列は値として扱われます（`tag{?x}`で`x`が`''`なら`tag?x=`）。

`{?x,y}`のように変数をコンマで並べると、値のあるものだけがクエリーになります。

## 値がないときのPurgeとRefresh

BEAR.QueryRepository 1.22.0（[#363](https://github.com/bearsunday/BEAR.QueryRepository/pull/363)）から、`#[Purge]`と`#[Refresh]`の変数が`{x}`または`{+x}`で、bodyにもリクエストにも値がないとき、書き込みの後に`PurgeNotExpandable`がスローされます。値をbodyに入れるか、`{?key}`と書きます。`{?key}`は値がなければURIから消えます。
