---
layout: docs-ja
title: Cache
category: Manual
permalink: /manuals/1.0/ja/cache.html
---

# Cache

> There are only two hard things in Computer Science: cache invalidation and naming things.
>
> -- Phil Karlton

## 概要

優れたキャッシュシステムは、ユーザー体験の質を本質的に向上させ、資源利用コストと環境負荷を下げます。BEAR.Sundayは従来のTTLによる単純なキャッシュに加えて、以下のキャッシュ機能をサポートしています：

* イベント駆動のキャッシュ無効化
* キャッシュの依存解決
* ドーナッツキャッシュとドーナッツの穴キャッシュ
* CDNコントロール
* 条件付きリクエスト

### 分散キャッシュフレームワーク

REST制約に従った分散キャッシュシステムは、計算資源だけでなくネットワーク資源も節約します。PHPが直接扱うRedisやAPCなどの**サーバーサイドキャッシュ**、コンテンツ配信ネットワーク（CDN）として知られる**共有キャッシュ**、WebブラウザやAPIクライアントでキャッシュされる**クライアントサイドキャッシュ**、BEAR.SundayはこれらのキャッシュとモダンCDNを統合したキャッシングフレームワークを提供します。

<img src="https://user-images.githubusercontent.com/529021/137062427-c733c832-0631-4a43-a6ee-4204e6be007c.png" alt="distributed cache">

## タグベースでのキャッシュ無効化

<img width="369" alt="dependency graph 2021-10-19 21 38 02" src="https://user-images.githubusercontent.com/529021/137910748-b6e95839-eeb7-4ade-a564-3cdcd5fdc09e.png">

コンテンツキャッシュには依存性の問題があります。コンテンツAがコンテンツBに依存し、BがCに依存している場合、Cが更新されるとCのキャッシュとETagだけでなく、Cに依存するBのキャッシュとETag、Bに依存するAのキャッシュとETagも更新されなければなりません。

BEAR.Sundayはそれぞれのリソースが依存リソースのURIをタグとして保持することで、この問題を解決します。`#[Embed]`で埋め込まれたリソースに変更があると、そのリソースを依存として登録しているリソースのキャッシュとETagが無効化され、次のリクエストのためにキャッシュの再生成が行われます。

`#[Embed]`で埋め込んだリソースのうち、ページが保存されるまでに実行されたもの（ページの`onGet()`が読み取った場合など）は、キャッシュ対象かどうかに関わらずページの依存になります。そのリソースへの書き込みやURIのパージで、ページが無効化されます。穴はページの保存時にはまだ実行されておらず、保存されるテンプレートの依存にはなりません。

依存と穴は、`#[Embed]`がリクエストを置く`body`の最上位でだけ見つかります。`onGet()`で配列の中へ移したり、置き換えたり、取り除いたりしたリクエストは、どちらにもなりません。`#[CacheableResponse]`や`#[DonutCache]`のページでは、配列の中のリクエストはテンプレートの描画中に実行され、その出力が保存されるテンプレートに書き込まれます。そのため、そのリソースの変更はページに届かず、ユーザー固有の内容が含まれていれば全ての訪問者に配信されます。データからリクエストの一覧を作る場合は、`#[Cacheable]`の子リソースで組み立ててリクエストをその`body`の最上位に置き、ページはその子リソースを埋め込んでください。

`#[Embed]`で埋め込まれたリソースの使われ方によって、挙動は次の3通りに分かれます（`#[DonutCache]`と穴については後述します）：

| 埋め込まれたリソースの用途 | 使うもの | リソースをパージした時の挙動 |
|---|---|---|
| ユーザー固有のコンテンツ（共有不可） | `#[DonutCache]`のページで穴として描画する非キャッシュのリソース | その穴だけがHITのたびに再実行される |
| イベントで変化する共有コンテンツ | キャッシュ対象のリソースを穴として描画する（`onGet()`では読まない） | 外殻（シェル）が保存済みのテンプレートから再構成される |
| ページの`onGet()`が読み取る値 | 埋め込んだリソース（依存として扱われる） | 保存済みのキャッシュ全体が破棄され、次のGETはキャッシュミスになる |

### #[DependsOn]

上の依存が自動で働くのは、`#[Embed]`で埋め込んだリソースだけです。クエリやサービスの呼び出しなど、埋め込まずに読んだデータは依存になりません。そうしたデータは、そのデータを持つリソースのURIを`#[DependsOn]`で宣言してください。依存を作るためだけに`#[Embed]`を足さなくても、そのURIへの書き込みでこのリソースが無効化されます。

```php
use BEAR\RepositoryModule\Annotation\DependsOn;

#[Cacheable]
class ChannelEntries extends ResourceObject
{
    #[DependsOn(uri: 'app://self/taxonomy?ulid={channelId}')]
    public function onGet(string $channelId): static
    {
        $this->body = ['entries' => $this->query->entries($channelId)];

        return $this;
    }
}
```

宣言したURIへの書き込みか、そのURIを指定した`#[Purge]`/`#[Refresh]`で、このリソースが無効化されます。宣言したURIのリソースがキャッシュ対象かどうかは問いません。

一覧の各行に依存するときは、行を持つ`body`の最上位のキーを`key`で指定します。`#[DependsOn(uri: 'app://self/article?id={id}', key: 'articles')]`で`$this->body['articles'] = [['id' => 1], ['id' => 2]]`を返すと、`?id=1`と`?id=2`に依存します。行のリソースの`onGet()`に`#[Link(rel: 'collection', href: 'app://self/articles')]`で所属する一覧を書く方法もあります。この場合は行への書き込みで一覧がパージされるので、一覧に行の`#[DependsOn]`は要りません。

テンプレート変数は、`key`で指定した行、`onGet()`が返す`body`の最上位、リクエストの引数の順に読みます。`#[ResourceParam]`で束縛した引数は読み戻さないので、その値は`body`に入れてください。展開できない宣言があると、GETは`DependsOnNotExpandable`で失敗し、何も保存されません。

`#[DependsOn]`、`#[Purge]`、`#[Refresh]`のURIには、指定するリソースの`onGet()`の必須の引数を、既定値のないクラス型の引数や`#[Input]`オブジェクトの必須のフィールドも含めて入れてください。欠けていると、宣言を最初に読んだときに`TemplateLacksRequiredParameter`が投げられます。

依存は推移的です。エントリは依存先がさらに依存するもののタグも、キャッシュ対象かどうかに関わらず持つので、そのどれへの書き込みでも無効化されます。`#[ResourceParam]`で読むリソースが依存するものも同じように持ちます。依存先が何に依存しているかを読めない場合、たとえば依存先の`onGet()`が`#[CookieParam]`のようなWebコンテキストの引数を取る場合や、ログインしていないと依存先のコンストラクタが例外を投げる場合は、レスポンスは`Cache-Control: no-store`で送られ、保存されません。

`bear/query-repository` 1.21以降が必要です。

## ドーナッツキャッシュ

<img width="200" alt="donut caching" src="https://user-images.githubusercontent.com/529021/137097856-f9428918-5b76-4c0e-8cea-2472c15d82e9.png">

ドーナッツキャッシュは、キャッシュの最適化のための部分キャッシュ技術の1つです。コンテンツをキャッシュ可能な箇所とそうでない箇所に分けて合成します。

例えば「`Welcome to $name`」というキャッシュできないリソースが含まれるコンテンツを考えてみてください。キャッシュできない（do-not cache）部分と、その他のキャッシュ可能な部分を合成して出力します。

<img width="557" alt="image" src="https://user-images.githubusercontent.com/529021/139617102-1f7f436c-a1f4-4c6c-b90b-de24491e4c8c.png">

この場合、コンテンツ全体としては動的なので、ドーナッツ全体はキャッシュされません。そのため、ETagも出力されません。

## ドーナッツの穴キャッシュ

<img width="544" alt="image" src="https://user-images.githubusercontent.com/529021/139617571-31aea99a-533f-4b95-b3f3-6c613407d377.png">

ドーナッツの穴部分がキャッシュ可能な場合も、ドーナッツキャッシュと同じように扱えます。上記の例では、1時間に一度変更される天気予報のリソースがキャッシュされ、ニュースリソースに含まれます。

この場合、ドーナッツ全体（ニュース）としてのコンテンツは静的なので、全体もキャッシュされ、ETagも付与されます。このとき、キャッシュの依存性が発生します。ドーナッツの穴部分のコンテンツが更新された時に、キャッシュされたドーナッツ全体も再生成される必要があります。

この依存解決は自動で行われます。計算資源を最小化するため、ドーナッツ部分の計算は再利用されます。穴の部分（天気リソース）が更新されると、全体のコンテンツのキャッシュとETagも自動で更新されます。

### リカーシブ・ドーナッツ

<img width="191" alt="recursive donut 2021-10-19 21 27 06" src="https://user-images.githubusercontent.com/529021/137909083-2c5176f7-edb7-422b-bccc-1db90460fc15.png">

ドーナッツ構造は再帰的に適用されます。例えば、AがBを含み、BがCを含むコンテンツの場合、Cが変更されたときに、変更されたCの部分を除いて、AのキャッシュとBのキャッシュは再利用されます。AとBのキャッシュ、ETagは再生成されますが、A、Bのコンテンツ取得のためのDBアクセスやビューのレンダリングは行われません。

最適化された構造の部分キャッシュが、最小のコストでコンテンツ再生成を行います。クライアントはコンテンツのキャッシュ構造について知る必要がありません。

## イベントドリブン型コンテンツ

従来、CDNはアプリケーションロジックを必要とするコンテンツは「動的」であり、したがってCDNではキャッシュできないと考えられてきました。しかし、FastlyやAkamaiなどの一部のCDNは、即時または数秒以内でのタグベースでのキャッシュ無効化が可能になり、[この考え方は過去のものとなりつつあります](https://www.fastly.com/blog/leveraging-your-cdn-cache-uncacheable-content)。

BEAR.Sundayの依存解決は、サーバーサイドだけでなく共有キャッシュでも行われます。AOPが変更を検知し、共有キャッシュにPURGEリクエストを行うことで、サーバーサイドと同じように共有キャッシュ上の関連キャッシュの無効化が行われます。

## 条件付きリクエスト

<img width="468" alt="conditional request" src="https://user-images.githubusercontent.com/529021/137151061-8d7a5605-3aa3-494c-91c5-c1deddd987dd.png">

コンテンツの変更はAOPで管理され、コンテンツのエンティティタグ（ETag）は自動で更新されます。ETagを使ったHTTPの条件付きリクエストは計算資源の利用を最小化するだけでなく、`304 Not Modified`を返すだけの応答はネットワーク資源の利用も最小化します。

# 利用法

キャッシュ対象のクラスにドーナッツキャッシュの場合（埋め込みコンテンツがキャッシュ不可能な場合）は`#[DonutCache]`、それ以外の場合は`#[CacheableResponse]`とアトリビュートを付与します：

```php
use BEAR\RepositoryModule\Annotation\CacheableResponse;

#[CacheableResponse]
class BlogPosting extends ResourceObject
{
    public $headers = [
        RequestHeader::CACHE_CONTROL => CacheControl::NO_CACHE
    ];

    #[Embed(rel: "comment", src: "page://self/html/comment")]
    public function onGet(int $id = 0): static
    {
        $this->body['article'] = 'hello world';
        return $this;
    }

    public function onDelete(int $id = 0): static
    {
        return $this;
    }
}
```

キャッシュ対象メソッドを選択したい場合は、クラスにアトリビュートを指定しないで、メソッドに指定します。その場合は、キャッシュ変更メソッドに`#[RefreshCache]`というアトリビュートを付与します：

```php
class Todo extends ResourceObject
{
    #[CacheableResponse]
    public function onPut(int $id = 0, string $todo): static
    {
    }

    #[RefreshCache]
    public function onDelete(int $id = 0): static
    {
    }
}
```

どちらかの方法でアトリビュートを付与すると、概要で紹介した全ての機能が適用されます。イベントドリブン型コンテンツを想定しているため、デフォルトではキャッシュの無効化はイベント駆動で行われます。デフォルトのTTLはインストールするCDNモジュールによって異なります（詳細は後述）。`#[DonutCache]`の場合はコンテンツ全体はキャッシュされず、`#[CacheableResponse]`の場合はされることに注意してください。

キャッシュアトリビュートによって保存される部分は、全ての訪問者で共有されます。ユーザー固有の値は、`#[DonutCache]`のページで穴として描画する非キャッシュのリソースに入れてください。QueryRepositoryが検査するのはレスポンス自身の`Cache-Control`だけです。次のような経路でユーザー固有の値が保存対象の出力に含まれると、以後、そのキャッシュを利用するすべての訪問者に配信されます。

* `onGet()`で読み取った、埋め込まれたリソースの値
* `body`の配列の中に置き、テンプレートが出力する埋め込みリクエスト（穴にならずテンプレートに書き込まれる）
* `#[ResourceParam]`で受け取った値
* テンプレートで生成した値（Twigの関数など）

## TTL

TTLの指定は`DonutRepositoryInterface::putStatic()`で行います。`ttl`はドーナツの穴以外のキャッシュ時間、`sMaxAge`はCDNのキャッシュ時間です：

```php
use BEAR\RepositoryModule\Annotation\CacheableResponse;

#[CacheableResponse]
class BlogPosting extends ResourceObject
{
    public function __construct(private DonutRepositoryInterface $repository)
    {
    }

    #[Embed(rel: "comment", src: "page://self/html/comment")]
    public function onGet(): static
    {
        // process ...
        $this->repository->putStatic($this, ttl: 10, sMaxAge: 100);
        return $this;
    }
}
```

### TTLの既定値

イベントドリブン型コンテンツでは、コンテンツが変更されたらキャッシュにすぐ反映される必要があります。そのため CDN の TTL の既定値は、インストールした CDN のモジュールで変わります。コマンドごとにタグでパージする `FastlyModule` と `AkamaiModule` では 1 年、それ以外では 10 秒（`CDN-Cache-Control: max-age=10, stale-while-revalidate=10`）です。長い TTL が使えるのは、パージ API のレート制限と同時実行数の上限が書き込みの頻度に追いつく場合だけです。

CDN 向けヘッダーを変えるには、`CdnCacheControlHeaderSetterInterface` を実装して束縛します。`__invoke(ResourceObject $ro, ?int $sMaxAge)` は CDN にキャッシュさせる 200 のレスポンスごとに呼ばれ、`$sMaxAge` にはリソースが指定した CDN の TTL（指定がなければ `null`）が渡ります。CDN 向けのヘッダーを `$ro->headers` に書き込みます。

## キャッシュ無効化

手動でキャッシュを無効化するには`DonutRepositoryInterface`のメソッドを用います。指定されたキャッシュだけでなく、そのETag、それを依存にしている他のリソースのキャッシュとそのETagが、サーバーサイドおよび可能な場合はCDN上のキャッシュも共に無効化されます：

```php
interface DonutRepositoryInterface
{
    public function purge(AbstractUri $uri): void;
    public function invalidateTags(array $tags): void;
}
```

### URIによる無効化

```php
// app://self/articles の onGet(int $page = 1)
$this->repository->purge(new Uri('app://self/articles'));        // 一覧の全ページ（?page=1, ?page=2, …）を無効化
$this->repository->purge(new Uri('app://self/articles?page=2')); // ?page=2 だけを無効化
```

キャッシュの各エントリは、自身のURIのタグに加えてグループタグを持ちます。グループタグは、エントリのURIから`onGet()`で既定値を持つ引数と、`onGet()`が宣言していないクエリを除いたURIのタグです。URIを指定して無効化すると、そのURIのエントリと、グループタグがそのURIのタグであるエントリが無効化されます。`app://self/articles?page=2`のグループタグは`app://self/articles`のタグなので、`app://self/articles`を指定すると無効化されます。グループタグは既定値を持つ引数を含まないので、`app://self/articles?page=1`を指定した場合は、そのURIのエントリだけが無効化されます。メソッドの実行後に指定したURIを無効化する`#[Purge]`、無効化して取得し直す`#[Refresh]`アトリビュートも同じです。無効化したURIとクエリだけが異なるURI（`app://self/articles?page=2`など）をキャッシュ対象の依存として埋め込んだページ（[タグベースでのキャッシュ無効化](#タグベースでのキャッシュ無効化)）もそのグループタグを持つので、一緒に無効化されます。

`#[Cacheable]`、`#[CacheableResponse]`のリソースの書き込みメソッドと、`#[RefreshCache]`を付けたメソッドは、自身のURIから既定値を持つ引数を除いたURIを無効化します。そのため`app://self/articles`への書き込みは、一覧のすべてのページを無効化します。`#[DonutCache]`のリソースの書き込みメソッドが自身のURIを自動で無効化するのは、`#[RefreshCache]`を付けた場合だけです。

必須の引数は、リクエストが使ったキーのままグループタグに入ります。`onGet(int $userId, int $page = 1)`を`?user_id=1&page=2`で取得したエントリは、`?user_id=1`を指定すると無効化され、`?userId=1`を指定しても無効化されません。書き込み後の自動の無効化は、引数名のキー（`?userId=1`）とそのsnake_case（`?user_id=1`）の両方を無効化するので、GETがどちらの綴りで取得したエントリにも届きます。ただし、必須の引数ごとに綴りが混ざったGET（`?userId=1&post_id=2`）には届きません。これにはbear/query-repository 1.20.1以降が必要です。

### タグによる無効化

```php
$this->repository->invalidateTags(['template_a', 'campaign_b']);
```

### アプリケーション全体の無効化

サイト全体の設定のように、すべてのページの表示を変える書き込みには`#[PurgeAll]`を付けます。メソッドの実行後に、保存したすべてのエントリ（`page://`も`app://`も）を、サーバーサイドとCDNの両方で無効化します。特定のリソースに依存するリソースは、`#[Embed]`、`#[DependsOn]`、`#[Purge]`で宣言します。

`#[PurgeAll]`には`AppSurrogateKeyModule`が必要です。このモジュールのキーは、保存するすべてのエントリと、保存したレスポンスの`Surrogate-Key`に加わります：

```php
use BEAR\QueryRepository\AppSurrogateKeyModule;

$this->install(new AppSurrogateKeyModule('my-app'));
```

```php
use BEAR\RepositoryModule\Annotation\PurgeAll;

class SiteSetting extends ResourceObject
{
    #[PurgeAll]
    public function onPut(string $title): static
    {
        // ...
        return $this;
    }
}
```

* 無効化するのは、`onPost()`、`onPut()`、`onPatch()`、`onDelete()`が400未満のレスポンスを返したときだけです。
* `AppSurrogateKeyModule`がないと、メソッドを実行する前に`AppSurrogateKeyNotBound`を投げます。
* モジュールを入れる前に保存したエントリはキーを持ちません。最初のデプロイでは、サーバーサイドのキャッシュを消すか`CacheVersionModule`のバージョンを上げ、CDNのキャッシュも消します。バージョンを上げてもCDNのキャッシュは消えません。
* CDNの無効化には`PurgerInterface`の束縛（`FastlyModule`など）が必要です。

### CDNでタグの無効化

CDNでタグベースでのキャッシュ無効化を有効にするためには、`PurgerInterface`を実装して束縛する必要があります：

```php
use BEAR\QueryRepository\PurgerInterface;

interface PurgerInterface
{
    public function __invoke(string $tag): void;
}
```

### 依存タグの指定

PURGE用のキーを指定するためには`SURROGATE_KEY`ヘッダーで指定します。複数文字列の場合はスペースをセパレータとして使用します：

```php
use BEAR\QueryRepository\Header;

class Foo
{
    public $headers = [
        Header::SURROGATE_KEY => 'template_a campaign_b'
    ];
}
```

`template_a`または`campaign_b`のタグによるキャッシュの無効化が行われた場合、FooのキャッシュとFooのETagはサーバーサイド、CDN共に無効になります。

### リソースの依存

`UriTagInterface`を使ってURIを依存タグ文字列に変換します：

```php
public function __construct(private UriTagInterface $uriTag)
{
}
```

```php
$this->headers[Header::SURROGATE_KEY] = ($this->uriTag)(new Uri('app://self/foo'));
```

`app://self/foo`に変更があった場合、このキャッシュはサーバーサイド、CDN共に無効化されます。

### 連想配列をリソースの依存に

```php
// bodyの内容
[
    ['id' => '1', 'name' => 'a'],
    ['id' => '2', 'name' => 'b'],
]
```

上記のような`body`連想配列から、依存するURIタグリストを生成する場合は`fromAssoc()`メソッドで[URIテンプレート](uri_template.html)を指定します：

```php
$this->headers[Header::SURROGATE_KEY] = $this->uriTag->fromAssoc(
    uriTemplate: 'app://self/item{?id}',
    assoc: $this->body
);
```

上記の場合、`app://self/item?id=1`および`app://self/item?id=2`に変更があった場合に、このキャッシュはサーバーサイド、CDN共に無効化されます。

## 設定

### ストレージ Marshaller（Redis / PDO）

`StorageRedisEnvModule` と `StoragePdoModule` は、どちらも `marshallingOptions` が空のとき既定で `deflate` 圧縮を使って保存します（無圧縮にしたい場合は `['enabled' => false]` を渡します）。

Marshaller は、PHP のオブジェクトや配列をストレージに保存する際のシリアライズと、取り出す際のデシリアライズを行います。

```php
use BEAR\QueryRepository\StorageRedisEnvModule;

$this->override(
    new StorageRedisEnvModule(
        dsnEnv: 'REDIS_DSN',
        marshallingOptions: [
            'enabled' => true,
            'type' => 'deflate',      // 'default' または 'deflate'
            'use_igbinary' => true    // ext-igbinary が必要
        ]
    )
);
```

`StoragePdoModule` でも同じ `marshallingOptions` を指定できます（PDO 構成と `prune()` 運用は[プロダクション](production.html#cache)を参照してください）。

**Marshaller の種類：**

- `default`: PHP の標準シリアライズを使用（`use_igbinary` を有効にするとより効率的なバイナリ形式を使用）
- `deflate`: データを圧縮してから保存（zlib を使用）

Redis の DSN 書式（認証、TLS、Sentinel、Cluster など）と接続オプションは[Redis DSN](redis-dsn.html)を参照してください。

## CDN特定

特定CDN対応のモジュールをインストールすると、ベンダー固有のヘッダーが出力されます：

```php
$this->install(new FastlyModule());
$this->install(new AkamaiModule());
```

## マルチCDN

CDNを多段構成にして、役割に応じたTTLを設定することもできます。例えば以下の図では、上流に多機能なCDNを配置して、下流にはコンベンショナルなCDNを配置しています。コンテンツの無効化などは上流のCDNに対して行い、下流のCDNはそれを利用するようにします。

<img width="344" alt="multi cdn diagram" src="https://user-images.githubusercontent.com/529021/137098809-ec949a15-8efb-4d03-9808-3be15523ade7.png">

# レスポンスヘッダー

CDNのキャッシュコントロールについてはBEAR.Sundayが自動で行い、CDN用のヘッダーを出力します。クライアントのキャッシュコントロールはコンテンツに応じて`ResourceObject`の`$header`に記述します。

セキュリティやメンテナンスの観点から、このセクションは重要です。全ての`ResourceObject`で`Cache-Control`を指定するようにしましょう。

### キャッシュ不可

キャッシュができないコンテンツは必ず指定しましょう：

```php
ResponseHeader::CACHE_CONTROL => CacheControl::NO_STORE
```

`#[NoHttpCache]`を付けたリソースの`onGet()`は、ステータスに関わらず`Cache-Control: private, no-store, no-cache, must-revalidate`を返します。`#[Cacheable]`、`#[CacheableResponse]`、`#[DonutCache]`とは一緒に使えず、取得すると`UnstorableDeclaration`を投げます：

```php
use BEAR\RepositoryModule\Annotation\NoHttpCache;

#[NoHttpCache]
class Cart extends ResourceObject
{
    // ...
}
```

`#[Cacheable]`、`#[CacheableResponse]`、`#[DonutCache]`のリソースが自身で`Cache-Control`を`private`または`no-store`にした場合（`$headers`プロパティの既定値に`CacheControl::NO_STORE`を指定した場合も同様です）、そのレスポンスはサーバーサイドに保存されません。指定したヘッダーはそのまま残り、CDN向けのヘッダーだけが取り除かれます。`no-store`のレスポンスに`max-age`が付与されることもありません。

サーバーサイドのキャッシュは維持したまま、クライアントにだけ`no-store`を伝えたい場合は`#[HttpCache(noStore: true)]`を付与します：

```php
use BEAR\RepositoryModule\Annotation\Cacheable;
use BEAR\RepositoryModule\Annotation\HttpCache;

#[Cacheable]
#[HttpCache(noStore: true)]
class News extends ResourceObject
{
    // ...
}
```

### 条件付きリクエスト

サーバーにコンテンツ変更がないかを確認してから、キャッシュを利用します。サーバーサイドのコンテンツの変更は検知され反映されます：

```php
ResponseHeader::CACHE_CONTROL => CacheControl::NO_CACHE
```

### クライアントキャッシュ時間の指定

クライアントでキャッシュされます。最も効率的なキャッシュですが、サーバーサイドでコンテンツが変更されても指定した時間には反映されません。またブラウザのリロード動作ではこのキャッシュは利用されません。`<a>`タグで遷移、またはURL入力した場合にキャッシュが利用されます：

```php
ResponseHeader::CACHE_CONTROL => 'max-age=60'
```

レスポンス速度を重視する場合には、SWRの指定も検討しましょう：

```php
ResponseHeader::CACHE_CONTROL => 'max-age=30 stale-while-revalidate=10'
```

この場合、max-ageの30秒を超えた時にオリジンサーバーからフレッシュなレスポンス取得が完了するまで、SWRで指定された最大10秒間はそれまでの古いキャッシュ（stale）レスポンスを返します。つまりキャッシュが更新されるのは最後のキャッシュ更新から30秒から40秒間の間のいずれかになりますが、どのリクエストもキャッシュからの応答になり高速です。

#### RFC7234対応クライアント

APIでクライアントキャッシュを利用する場合には、RFC7234対応APIクライアントを利用します：

* iOS: [NSURLCache](https://nshipster.com/nsurlcache/)
* Android: [HttpResponseCache](https://developer.android.com/reference/android/net/http/HttpResponseCache)
* PHP: [guzzle-cache-middleware](https://github.com/Kevinrob/guzzle-cache-middleware)
* JavaScript(Node): [cacheable-request](https://www.npmjs.com/package/cacheable-request)
* Go: [lox/httpcache](https://github.com/lox/httpcache)
* Ruby: [faraday-http-cache](https://github.com/plataformatec/faraday-http-cache)
* Python: [requests-cache](https://pypi.org/project/requests-cache/)

### プライベートキャッシュ

他のクライアントと共有しない場合には`private`を指定します。クライアントサイドのみキャッシュが保存されます。この場合、サーバーサイドでキャッシュを指定しないでください。

```php
ResponseHeader::CACHE_CONTROL => 'private, max-age=30'
```

## キャッシュ設計

API（またはコンテンツ）は**情報API**（Information API）と**計算API**（Computation API）の2つに分類できます。計算APIは再現が難しく真に動的でキャッシュに不適なコンテンツです。一方の情報APIはDBから読み出され、PHPで加工されたとしても本質的には静的なコンテンツのAPIです。

適切なキャッシュを適用するためにコンテンツを分析します：

* 情報APIか計算APIか
* 依存関係は何か
* 内包関係は何か
* 無効化はイベントがトリガーか、それともTTLか
* イベントはアプリケーションが検知可能か、監視が必要か
* TTLは予測可能か不可能か

キャッシュ設計をアプリケーション設計プロセスの一部として捉え、仕様に含めることも検討しましょう。ライフサイクルを通してプロジェクトの安全性にも寄与するはずです。

### アダプティブTTL

コンテンツの生存期間が予測可能で、その期間にイベントによる更新が行われない場合は、それをクライアントやCDNに正しく伝えます。

例えば株価のAPIを扱う場合、現在が金曜日の夜だとすると月曜の取引開始時間までは情報更新が行われないことが分かっています。その時間までの秒数を計算してTTLとして指定し、取引時間の時には適切なTTLを指定します。クライアントは更新がないと分かっているリソースにリクエストする必要はありません。

## #[Cacheable]

`#[Cacheable]`はリソースの値（`body`）をキャッシュします。`#[CacheableResponse]`がレスポンス（表現）をキャッシュし、キャッシュから返るとき`body`を持たないのとの違いです。

* `type: 'value'`（既定）は`body`だけを保存し、表現はリクエストのたびに作ります。同じ値を別の表現で返せ、埋め込まれたときは値として使えます。
* `type: 'view'`は`body`と表現の両方を保存します。

どちらもETagが付き、埋め込んだ子リソースがETagか`Surrogate-Key`を持てば、その子の無効化で一緒に消えます。`expiry`の既定は`never`で、サーバー側では無効化されるまで保存し、クライアントには`max-age=0`を返してETagで再検証させます。

埋め込まれて値として使われるリソースには`#[Cacheable]`を使います。`#[CacheableResponse]`のリソースはキャッシュから返るとき`body`を持たないので、それを埋め込んだページをJSONで描画すると、その部分が`null`になります。

例）サーバーサイドで30秒キャッシュ、クライアントでも30秒キャッシュ。サーバーサイドで指定しているので、クライアントサイドでも同じ秒数でキャッシュされます：

```php
use BEAR\RepositoryModule\Annotation\Cacheable;

#[Cacheable(expirySecond: 30)]
class CachedResource extends ResourceObject
{
    // ...
}
```

例）指定した有効期限（`$body['expiry_at']`の日付）まで、サーバー、クライアント共にキャッシュ：

```php
use BEAR\RepositoryModule\Annotation\Cacheable;

#[Cacheable(expiryAt: 'expiry_at')]
class CachedResource extends ResourceObject
{
    // ...
}
```

その他は[HTTPキャッシュ](http-cache.html)ページをご覧ください。

## 可観測性（オブザーバビリティ）

BEAR.QueryRepositoryは実際の挙動を記録できます。記録されるのは、hit/miss、保存した内容とその期間、無効化した内容、そしてCDNのpurgerがpurge要求を成功と報告したかどうかです。purge要求の成功は、CDNのエッジへの実際の伝播を意味しません。ログは自由記述のメッセージではなく、型付きでスキーマ検証可能なツリーです。記録は既定でオフです。`DevQueryRepositoryLogModule`をインストールすると有効になります。インストールだけではキャッシュの挙動自体は変わりません。

このログはリソースリクエストの記録と1本の木にできます。[Event Sourcing](event-sourcing.html)の「BEAR.QueryRepository と 1 本の木」の構成にすると、キャッシュの判断（hit/miss、保存、無効化）が、それを起こした`resource_request`の中にネストします。1リクエストで何が起きたかを、リソースのネストとキャッシュの判断を合わせて起きた順に読めます。下の`bear-observe`はこの構成を設置します。

どちらのログモジュールも、1プロセスが1リクエストを処理するホスト（PHP-FPM、CLIスクリプト）を前提とします。RoadRunnerのワーカーやSwooleのコルーチン内など、それが成り立たないと判定できる場合は記録を開始しません。`error_log()`にその旨を出力し、ほかは何も変えずに記録オフのまま動作します（[issue #179](https://github.com/bearsunday/BEAR.QueryRepository/issues/179)）。

### 開発時

既に`QueryRepositoryModule`をインストール済みのアプリでは、`override()`で差し替えます。`install()`では既存の`NullSemanticLogger`のbindingが残り、記録はオフのままです。

```php
use BEAR\QueryRepository\DevQueryRepositoryLogModule;

$this->override(new DevQueryRepositoryLogModule($this->appMeta->logDir . '/query-repository'));
```

キャッシュプールが`QueryRepositoryModule`既定の`NullAdapter`のままだと、すべてのGETがmissになり、ログにhitは現れません。開発でも`StoragePdoModule`（SQLiteなど）や`StorageRedisEnvModule`で上書きするか、`ResourceObjectPool`に永続するアダプター（`FilesystemAdapter`など）を束縛します。

リクエストを1本実行すると、そのセッションが`latest.json`に書かれます。それ以前のセッションもタイムスタンプ付きのファイルとして隣に残り、最新100件が保持されます。件数は`keep:`で変えられます。セッションをツリーで表示します：

```bash
vendor/bin/stree var/log/{context}/query-repository/latest.json
```

`QueryRepositoryModule`をどこでもインストールしていないスタンドアロンの`Injector`では、コアのキャッシュ配線も一緒に渡します：

```php
use BEAR\QueryRepository\QueryRepositoryModule;

$this->install(new DevQueryRepositoryLogModule(
    $logDir,
    module: new QueryRepositoryModule(),
));
```

### 本番時

`ProdQueryRepositoryLogModule`は監視用ではなく、事後の原因調査用です。ヒット率やキャパシティはメトリクスの方が安価で正確に扱えます。古いコンテンツが見える、purgeが効かないといった問題で、メトリクスから原因が特定できないときに有効化します。既存アプリでは同じく`override()`を使います：

```php
use BEAR\QueryRepository\ProdQueryRepositoryLogModule;

$this->override(new ProdQueryRepositoryLogModule(stream: 'php://stdout', sampleRate: 100));
```

mutation（書き込み）と、起きなかった効果（保存の拒否、無効化やpurgeの失敗）は常に保持されます。これらはほかに記録が残らず、確認できるのはこのログだけだからです。`sampleRate`は、問題が無かった健全セッションをN件に1件だけ残す割合です。`0`を指定するとサンプリングを無効化し、健全セッションは一切残しません。これと異なる保持ルールにしたい場合は`RetentionPolicyInterface`を自前で実装し、`override()`の後にbindしてください。writerはDI経由でこれを解決するため、アプリ側のbindingが勝ちます。

`cache_hit`、`cache_miss`、`save_value`、`invalidate`、`cdn_headers`など、各エントリは自身のJSON Schemaへのリンクを持ちます。セッションはgrepではなく検証できます。

### AIエージェント向け

上の設置と読解は、エージェントに任せられます。[BEAR.EventSourcing](https://github.com/bearsunday/BEAR.EventSourcing)に含まれる`bear-observe`スキルをプロジェクトに入れます：

```bash
composer require --dev bear/event-sourcing
mkdir -p .claude/skills && cp -r vendor/bear/event-sourcing/skills/bear-observe .claude/skills/
```

「キャッシュログを見て」と頼むと、エージェントが観測用の`dev-`文脈（`DevModule`、永続プール、`bin/dev.php`）をアプリに書き、配線を確かめ、リクエストを1本流してツリーを読みます。宣言した意図とログが食い違えば、アプリとライブラリのどちらの問題かを切り分けて報告します。

[BEAR.Skills](https://github.com/bearsunday/BEAR.Skills)もインストールできます：

```
/plugin marketplace add bearsunday/BEAR.Skills
/plugin install bear-skills
```

`bear-cache-gate`（キャッシュログを読み、フローごとに保存・hit・無効化が実際に起きたかを判定するゲートを`var/loop/`に設置）が使えるようになります。ログの読解は上の`bear-observe`が引き継いでいます。

ログの全語彙と宣言された境界は、[QueryRepository ログはなぜ全てを記録するのか](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/why-the-log-records-everything.ja.md)、[ログの読み方](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/reading-the-log.ja.md)、[このログは何を証明し、何を証明しないか](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/what-the-log-proves.ja.md)を参照してください。

## 結論

Webのコンテンツには情報（データ）型のものと計算（プロセス）型のものがあります。前者は本質的には静的ですが、コンテンツの変更や依存性の管理の問題で完全に静的コンテンツとして扱うのが難しく、コンテンツの変更が発生していないのにTTLによるキャッシュの無効化が行われていました。

BEAR.Sundayのキャッシングフレームワークは、情報型のコンテンツを可能な限り静的に扱い、キャッシュの力を最大化します。

## 用語

* [条件付きリクエスト](https://developer.mozilla.org/ja/docs/Web/HTTP/Conditional_requests)
* [ETag（バージョン識別子）](https://developer.mozilla.org/ja/docs/Web/HTTP/Headers/ETag)
* [イベントドリブン型コンテンツ](https://www.fastly.com/blog/rise-event-driven-content-or-how-cache-more-edge)
* [ドーナッツキャッシュ / 部分キャッシュ](https://www.infoq.com/jp/news/2011/12/MvcDonutCaching/)
* [サロゲートキー / タグベースの無効化](https://docs.fastly.com/ja/guides/getting-started-with-surrogate-keys)
* ヘッダー
  * [Cache-Control](https://developer.mozilla.org/ja/docs/Web/HTTP/Headers/Cache-Control)
  * [CDN-Cache-Control](https://blog.cloudflare.com/cdn-cache-control/)
  * [Vary](https://developer.mozilla.org/ja/docs/Web/HTTP/Headers/Vary)
  * [Stale-While-Revalidate（SWR）](https://www.infoq.com/jp/news/2020/12/ux-stale-while-revalidate/)
