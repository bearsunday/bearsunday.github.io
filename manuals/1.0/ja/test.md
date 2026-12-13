---
layout: docs-ja
title: テスト
category: Manual
permalink: /manuals/1.0/ja/test.html
---

# テスト

適切なテストは、ソフトウェアを継続性のある、より良いものにします。全ての依存がインジェクトされ、横断的関心事がAOPで提供されるBEAR.Sundayのクリーンなアプリケーションはテストフレンドリーです。

## テスト実行

composerコマンドが用意されています。

```
composer test     // phpunitテスト
composer tests    // test + sa + cs
composer coverage // テストカバレッジ
composer pcov     // テストカバレッジ (pcov)
composer sa       // 静的解析
composer cs       // コーディングスタンダード検査
composer cs-fix   // コーディングスタンダード修復
```

## リソーステストケース作成

**全てがリソース**のBEAR.Sundayではリソース操作がテストの基本です。`Injector::getInstance`でリソースクライアントを取得してリソースの入出力テストを行います。

```php
<?php
use BEAR\Resource\ResourceInterface;

class TodoTest extends TestCase
{
    private ResourceInterface $resource;
    
    protected function setUp(): void
    {
        $injector = Injector::getInstance('test-html-app');
        $this->resource = $injector->getInstance(ResourceInterface::class);
    }
    
    public function testOnPost(): void
    {
        $page = $this->resource->post('page://self/todo', ['title' => 'test']);
        $this->assertSame(StatusCode::CREATED, $page->code);
    }
}
```

## テストダブル

[テストダブル](https://ja.wikipedia.org/wiki/%E3%83%86%E3%82%B9%E3%83%88%E3%83%80%E3%83%96%E3%83%AB) (Test Double) とは、ソフトウェアテストでテスト対象が依存しているコンポーネントを置き換える代用品のことです。テストダブルには以下のパターンがあります。

* スタブ (テスト対象に「間接的な入力」を提供)
* モック (テスト対象からの「間接的な出力」をテストダブルの内部で検証)
* スパイ (テスト対象からの「間接的な出力」を記録)
* フェイク (実際のオブジェクトに近い働きのより単純な実装)
* ダミー (テスト対象の生成に必要だが呼び出しが行われない)

テスト対象のシステム([SUT](https://ja.wikipedia.org/wiki/%E3%83%86%E3%82%B9%E3%83%88%E5%AF%BE%E8%B1%A1%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0))がテストダブルの出力を使用するのがスタブです。例えばいつも`true`を返すようなメソッドを持つテストダブルはスタブです。

モックはSUTからテストダブルへの間接的出力の検証をテストコードではなく、テストダブル内部で行います。スパイはモックと同じようにSUTの間接的出力の検証を行うためのものですが、その検証をテストコードで行うためにテストコードから読み取り可能な記録が行われます。

### テストダブルの束縛

テスト用に束縛を変更する方法は2つあります。コンテキストモジュールで全テストの束縛を横断的に変更する方法と、1テストの中だけで一時的に特定目的だけで束縛を変える方法です。

#### コンテキストモジュール

`TestModule`を作成してbootstrapで`test`コンテキストを利用可能にします。

```php
class TestModule extends AbstractModule
{
    public function configure(): void
    {
        $this->bind(DateTimeInterface::class)->toInstance(new DateTimeImmutable('1970-01-01 00:00:00'));
        $this->bind(Auth::class)->to(FakeAuth::class);
    }
}
```

テスト用束縛が上書きされたインジェクター：

```php
$injector = Injector::getInstance('test-hal-app', $module);
```

## 一時的束縛変更

1つのテストのための一時的な束縛の変更は`Injector::getOverrideInstance`で上書きする束縛を指定します。

### スタブ、フェイク

```php
public function testBindStub(): void
{
    $module = new class extends AbstractModule {
        protected function configure(): void
        {
            $this->bind(FooInterface::class)->to(FakeFoo::class);
        }
    };
    $injector = Injector::getOverrideInstance('hal-app', $module);
}
```

### モック

アサーションをテストダブル内部で実行します。

```php
public function testBindMock(): void
{
    $mock = $this->createMock(FooInterface::class);
    // update()が一度だけコールされ、その際のパラメータは文字列'something'となることを期待
    $mock->expects($this->once())
         ->method('update')
         ->with($this->equalTo('something'));
         
    $module = new class($mock) extends AbstractModule {
        public function __construct(
            private FooInterface $foo
        ){}
        
        protected function configure(): void
        {
            $this->bind(FooInterface::class)->toInstance($this->foo);
        }
    };
    $injector = Injector::getOverrideInstance('hal-app', $module);
    // SUT (FooService) の execute() が FooInterface::update('something') を呼び出します
    $injector->getInstance(FooService::class)->execute();
}
```

### スパイ

スパイ対象のインターフェイスまたはクラス名を指定して`SpyModule`をインストールします。[^spy-module]
スパイ対象が含まれるSUTを動作させた後に、スパイログで呼び出し回数や呼び出しの値を検証します。

[^spy-module]: SpyModuleの利用には[ray/test-double](https://github.com/ray-di/Ray.TestDouble)のインストールが必要です。

```php
public function testBindSpy(): void
{
    $module = new class extends AbstractModule {
        protected function configure(): void
        {
            $this->install(new SpyModule([FooInterface::class]));
        }
    };
    $injector = Injector::getOverrideInstance('hal-app', $module);
    $resource = $injector->getInstance(ResourceInterface::class);
    
    // 直接、間接に関わらずFooInterfaceオブジェクトのSpyログが記録されます
    $resource->get('/');
    
    // Spyログの取り出し
    $spyLog = $injector->getInstance(\Ray\TestDouble\LoggerInterface::class);
    // @var array<int, Log> $addLog
    $addLog = $spyLog->getLogs(FooInterface::class, 'add');
    
    $this->assertSame(1, count($addLog), 'Should have received once');
    // SUTからの引数の検証
    $this->assertSame([1, 2], $addLog[0]->arguments);
    $this->assertSame(1, $addLog[0]->namedArguments['a']);
}
```

### ダミー

インターフェイスにNullオブジェクトを束縛するには[Null束縛](https://ray-di.github.io/manuals/1.0/ja/null_object_binding.html)を使います。

## ハイパーメディアテスト

リソーステストは各エンドポイントの入出力テストです。対してハイパーメディアテストはそのエンドポイントをどう繋ぐかというワークフローの振る舞いをテストします。

Workflowテストは HTTPテストに継承され、1つのコードでPHPとHTTP双方のレベルでテストされます。その際HTTPのテストは`curl`で行われ、そのリクエスト・レスポンスはログファイルに記録されます。

### ストーリーテスト {#story-test}

[BEAR.DevTools](https://github.com/bearsunday/BEAR.DevTools) 1.8 以降のストーリーテストは、ワークフローを 1 本の URI で書きます。`#[Link]` で宣言したリンクを URI の `#link=type:rel?query`（[URIのリンク](resource_link.html#links-in-the-uri)）に辿る順に並べ、最後に着いたページのステータスコード、パス、ボディを確かめます。

ストーリーは `tests/Story/Stories.php` のデータプロバイダに、値だけの配列で書きます。

```php
<?php
/**
 * @psalm-type Story = array{
 *     uri: string,
 *     code: int,
 *     path: string,
 *     body: array<string, mixed>,
 *     description?: string,
 *     flow?: string|list<string>,
 *     notes?: array<string, string>
 * }
 */
final class Stories
{
    /** @return array<string, Story> */
    public static function followable(): array
    {
        return [
            'index follows goIndex link' => [
                'uri' => 'page://self/index#link=self:goIndex',
                'code' => 200,
                'path' => '/index',
                'body' => ['greeting' => 'Hello BEAR'],
                'description' => 'トップページから goIndex リンクを辿る',
                'flow' => 'flow-greeting',
                'notes' => ['role' => 'ゲスト'],
            ],
        ];
    }
}
```

`description`・`flow`・`notes` は省略できます。テストでは確かめず、後で述べる `vendor/bin/story-docs` がストーリーのページに載せます。`flow` には、行が辿るユーザーストーリーとして ALPS プロファイルに付けた `flow-*` タグを書きます。`notes` には役割やヘルプページのように、ページを読む人に伝えたいことを 1 行の Markdown で書きます。

テストは `AbstractStoryTest` を継承し、各行を `assertStory()` で確かめます。確かめない `description`・`flow`・`notes` は、`mixed ...$meta` で受けて捨てます（PHPUnit 11.5 以降）。

```php
<?php
use BEAR\Dev\Story\AbstractStoryTest;
use BEAR\Dev\Story\StoryResource;
use BEAR\Resource\ResourceInterface;
use PHPUnit\Framework\Attributes\DataProviderExternal;

class ResourceStoryTest extends AbstractStoryTest
{
    protected function newResource(): ResourceInterface
    {
        return StoryResource::create('MyVendor\MyProject');
    }

    /** @param array<string, mixed> $body */
    #[DataProviderExternal(Stories::class, 'followable')]
    public function testStory(string $uri, int $code, string $path, array $body, mixed ...$meta): void
    {
        unset($meta);
        $this->assertStory($uri, $code, $path, $body);
    }
}
```

#### golden との照合

`StoryResource` はアプリケーションを PHPUnit と同じプロセスで動かし、ストーリーが通ったリソースリクエストとその応答を 1 本の木に記録します（セマンティックログ）。`assertStory()` は最後のページを確かめたあと、この木を `tests/Story/golden/` に置いた承認済みの木（golden）と比べます。上の行の golden は、行のキー（ストーリー名）から作る `index-follows-goindex-link.stree.txt` です。

```text
link_request get 'page://self/index#link=self:goIndex'
├── uri: page://self/index
├── method: GET
├── links[0]: self:goIndex
├── resource_request get 'page://self/index'
│   ├── uri: page://self/index
│   ├── method: GET
│   ├── replayable: true
│   └── close resource_response
│       ├── code: 200
│       └── durationMs: [volatile]
├── resource_request get 'page://self/index?name=BEAR'
│   ├── uri: page://self/index
│   ├── method: GET
│   ├── params.name: BEAR
│   ├── replayable: true
│   └── close resource_response
│       ├── code: 200
│       └── durationMs: [volatile]
└── close link_response
    ├── code: 200
    └── durationMs: [volatile]
```

2 本目の `resource_request` が `goIndex` リンクの行き先です。最後のページが同じでも、途中で呼ぶリソース、渡す値、返るステータスコードが変われば失敗します。`durationMs` のように実行ごとに変わる値とプロジェクトのパスは、伏せて記録されます。

golden はテストが書き換えません。新しい行には golden がないので、初めて流すと失敗します。木が変わったときも同じで、テストは今回の木を `var/tmp/story-received/` に書き出して失敗します。

```bash
vendor/bin/phpunit tests/Story
cat var/tmp/story-received/index-follows-goindex-link.stree.txt
vendor/bin/story-accept
```

書き出された木を読み、意図した手順なら `vendor/bin/story-accept` で `tests/Story/golden/` に移して、golden も commit します。意図しない変化なら、受け入れずにコードを直します。

#### HTTP で流す

`newResource()` が `HttpResource::create()` を返すと、同じ行を組み込みサーバーへの HTTP リクエストで流します。ルーターやリダイレクトを含め、実際の HTTP で同じ道筋を辿れることを確かめられます。golden とは比べません。代わりに `storyLog()` の返すパスを渡すと、各ステップの `curl` コマンドと、ヘッダーや `Set-Cookie` を含む生の応答が、ストーリーごとのログファイル（下の例では `tests/Http/log/http/index-follows-goindex-link.log`）に残ります。

```php
<?php
use BEAR\Dev\Http\HttpResource;
use BEAR\Resource\ResourceInterface;

class HttpStoryTest extends ResourceStoryTest
{
    protected function newResource(): ResourceInterface
    {
        return HttpResource::create(
            dirname(__DIR__) . '/Http/index.php',
            $this->storyLog(dirname(__DIR__) . '/Http/log/http'),
        );
    }
}
```

`HttpResource::create()` に渡すエントリーポイント（上の例では `tests/Http/index.php`）は、`public/index.php` のようにコンテキストを指定してアプリケーションを起動するファイルです。

```php
<?php
use MyVendor\MyProject\Bootstrap;

require dirname(__DIR__, 2) . '/vendor/autoload.php';
exit((new Bootstrap())('hal-app', $GLOBALS, $_SERVER));
```

HAL を返すコンテキスト（`hal-app`）なら、`#link=` に並べたリンクを `_links` から探します。

`html-app` のように HTML を返すコンテキストで起動するエントリーポイントを渡すと、`<a>` を GET で、`<form>` を POST で辿り、hidden の値（CSRF トークンなど）を送って、Cookie を引き継ぎます。HTML の応答には配列のボディがないので、HTML で流すテストは `ResourceStoryTest` を継承せずに `AbstractStoryTest` を継承し、`assertStory($uri, $code, $path)` を呼びます。例は [Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing#running-stories-over-html) にあります。

#### ストーリードキュメント

ストーリーテストを流したあとに `vendor/bin/story-docs` を実行すると、ストーリー、golden、HTTP ログから、`docs/stories/` に一覧の `index.md` とストーリーごとのページを Markdown で生成します。PHPUnit 10.5 での引数の受け方を含め、詳しくは [Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing) を参照してください。

実例は [BeMart の Story Docs](https://be-framework.github.io/BeMart/stories/) で見られます。

ユーザーストーリーからアプリケーションを組み立てる手順は、BEAR.Kata の[ストーリー駆動チュートリアル](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md)で学べます。ToDo アプリを例に、散文のストーリーから ALPS、スキーマ、リソースを導き、ストーリーテストまでを 10 章で進めます。

## 良いテストのために

* 実装ではなく、インターフェイスをテストします。
* モックライブラリを利用するよりフェイククラスを作成しましょう。
* テストは仕様です。書きやすさよりも読みやすさを重視しましょう。

参考URL:
* [Stop mocking, start testing](https://nedbatchelder.com/blog/201206/tldw_stop_mocking_start_testing.html)
* [Mockists Are Dead](https://www.thoughtworks.com/insights/blog/mockists-are-dead-long-live-classicists)
