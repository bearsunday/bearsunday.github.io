---
layout: docs-ja
title: プロダクション
category: Manual
permalink: /manuals/1.0/ja/production.html
---

# プロダクション

BEAR.Sundayの既定の`prod`束縛をベースに、アプリケーション側で各[デプロイ環境](https://en.wikipedia.org/wiki/Deployment_environment)に応じたモジュールを追加・上書きしてカスタマイズします。

## 既定のProdModule

既定の`prod`束縛では、以下のインターフェイスが束縛されています。

* エラーページ生成ファクトリー
* PSRロガーインターフェース
* ローカルキャッシュ
* リソースキャッシュ（クエリーリポジトリー）

また、OPTIONSメソッドは無効化されます。詳細はBEAR.Packageの[ProdModule.php](https://github.com/bearsunday/BEAR.Package/blob/1.x/src/Context/ProdModule.php)を参照してください。

## アプリケーションのProdModule

既定のProdModuleに対してアプリケーションの`ProdModule`を`src/Module/ProdModule.php`に設置してカスタマイズします。

```php
<?php

namespace MyVendor\MyProject\Module;

use BEAR\Package\Context\ProdModule as PackageProdModule;
use BEAR\Package\Provide\Error\ErrorPageFactoryInterface;
use BEAR\QueryRepository\CacheVersionModule;
use BEAR\Resource\Module\OptionsMethodModule;
use Ray\Di\AbstractModule;

class ProdModule extends AbstractModule
{
    protected function configure(): void
    {
        $this->install(new PackageProdModule);       // 既定のprod束縛
        $this->override(new OptionsMethodModule);    // OPTIONSメソッドをプロダクションでも有効に
        $this->install(new CacheVersionModule('1')); // リソースキャッシュのバージョン指定

        // 独自のエラーページ
        $this->bind(ErrorPageFactoryInterface::class)->to(MyErrorPageFactory::class);
    }
}
```

デプロイ環境に応じてこのモジュールに足すものが、このページの残りです。

* [分散キャッシュ](#cache): 2台以上のWebサーバーで必要
* [キャッシュバージョン](#cache-version): リソースのスキーマ変更時にキャッシュを破棄
* [リソース実行ログ](#logging)
* [エラーログのファイル出力](#error-log)
* [書き込み先の宣言](#writable-paths): サーバーレスや読み取り専用コンテナで必要

## キャッシュ {#cache}

キャッシュには、ローカルキャッシュと複数のWebサーバー間で共有する分散キャッシュの2種類があります。

### ローカルキャッシュ

ローカルキャッシュはアノテーションなど、デプロイ後に変更されないもののキャッシュに使われます。[APCu](https://www.php.net/manual/ja/book.apcu.php)が有効ならAPCuに、なければファイルに書かれます。

### 分散キャッシュ

リソース状態の保存に使われます。2 台以上の Web サーバーでサービスを提供するには共有ストレージの構成が必要です。[memcached](https://www.php.net/manual/ja/book.memcached.php)、[Redis](https://redis.io)、および PDO（MySQL / PostgreSQL / SQLite）向けのモジュールが用意されています。

#### Memcached

`StorageMemcachedEnvModule` を使うと、カンマ区切りのサーバー一覧（`{host}:{port}[:{weight}]`）を実行時に環境変数から `Ray\Di\EnvProvider` で解決します（インライン文字列を渡す `StorageMemcachedModule` は非推奨です）。

```php
use BEAR\QueryRepository\StorageMemcachedEnvModule;

// MEMCACHED_SERVERS='mem1.domain.com:11211:33,mem2.domain.com:11211:67'
$this->override(new StorageMemcachedEnvModule('MEMCACHED_SERVERS'));
```

#### Redis

`StorageRedisEnvModule` を使うと、Redis の DSN を実行時に環境変数から `Ray\Di\EnvProvider` で解決するため、認証情報がコンパイル済みの DI スクリプトに残りません。DSN の書式（認証、TLS、Sentinel、Cluster）と接続オプションは[Redis DSN](redis-dsn.html)を参照してください。

```php
use BEAR\QueryRepository\StorageRedisEnvModule;

$this->override(new StorageRedisEnvModule('REDIS_DSN'));
```

`StorageRedisEnvModule` は初回利用時まで遅延接続し、既定で deflate 圧縮して保存します。タグを含むすべてのキーに有効期限を付けるため、`maxmemory-policy` を `volatile-lru` または `allkeys-lru` にすれば `prune()` なしで安全に追い出されます（インライン DSN を渡す `StorageRedisDsnModule` は非推奨です）。

#### PDO（永続 Read Model）

`QueryRepository` が保持するリソース状態は、Command で無効化されるまで有効な永続 Read Model です。RAM の追い出しを気にせずロングテールを含めてディスクに永続保持したい場合は、Symfony 8.2 の `PdoTagAwareAdapter` を使う `StoragePdoModule`（`ext-pdo` と `symfony/cache ^8.2` が必要）を使います。読取りは主キーの `SELECT` 1 回、タグ無効化は `cache_items` からの物理 `DELETE` 1 回で処理されます。

```php
use BEAR\QueryRepository\StoragePdoModule;

$this->override(new StoragePdoModule(
    dsnEnv: 'CACHE_PDO_DSN',
    usernameEnv: 'CACHE_PDO_USER',
    passwordEnv: 'CACHE_PDO_PASS',
));
```

* DSN と任意のユーザー名・パスワードは実行時に環境変数から `Ray\Di\EnvProvider` で解決され、値は既定で deflate 圧縮されます。
* `$defaultLifetime` の既定値は `8_640_000` 秒（100 日）です。URL 空間が有限で無期限にしたい場合のみ `defaultLifetime: 0` を明示指定します。
* `cache_items` と `cache_tags` の 2 テーブルは、DB ユーザーに `CREATE TABLE` 権限があれば初回保存時に自動作成されます。本番で DDL 権限を与えない場合は事前にテーブルを作成します。
* `invalidateTags()` 後に `cache_tags` に残る孤立行を掃除するため、定期的に `prune()` を実行します。`CacheVersionModule` で名前空間を切り替える運用では、空の名前空間（`''`）と同じテーブル設定で作成した `PdoTagAwareAdapter` で `prune()` を実行すると旧バージョンの期限切れ行も回収できます。
* 複数台の Web サーバー構成では MySQL や PostgreSQL などの共有 DB を使います（SQLite は単一ホスト構成向けです）。

`prune()` 不要で高速な RAM キャッシュとして運用するなら **Redis**、CDN の追い出しや直接アクセスを含めてロングテールを永続保持するなら **PDO** を選びます。

### キャッシュ時間の指定

デフォルトのTTLを変更する場合`StorageExpiryModule`をインストールします。

```php
// Cache time
$short = 60;
$medium = 3600;
$long = 24 * 3600;
$this->install(new StorageExpiryModule($short, $medium, $long));
```

### キャッシュバージョンの指定 {#cache-version}

リソースのスキーマが変わり、互換性が失われる時にはキャッシュバージョンを変更します。特にTTL時間で消えないCQRS運用の場合に重要です。

```php
$this->install(new CacheVersionModule($cacheVersion));
```

デプロイの度にリソースキャッシュを破棄するためには`$cacheVersion`に時刻や乱数の値を割り当てると変更が不要で便利です。

## ログ {#logging}

`ProdLoggerModule`はプロダクション用のリソース実行ログモジュールです。インストールするとGET以外のリクエストを`Psr\Log\LoggerInterface`にバインドされているロガーでログします。

```php
$this->install(new ProdLoggerModule);
```

特定のリソースや特定の状態でログしたい場合は、カスタムのログを[BEAR\Resource\LoggerInterface](https://github.com/bearsunday/BEAR.Resource/blob/1.x/src/LoggerInterface.php)にバインドします。

```php
use BEAR\Resource\LoggerInterface;
use Ray\Di\AbstractModule;

final class MyProdLoggerModule extends AbstractModule
{
    protected function configure(): void
    {
        $this->bind(LoggerInterface::class)->to(MyProdLogger::class);
    }
}
```

[LoggerInterface](https://github.com/bearsunday/BEAR.Resource/blob/1.x/src/LoggerInterface.php)の`__invoke`メソッドでリソースのURIとリソース状態が`ResourceObject`オブジェクトとして渡されるのでその内容で必要な部分をログします。作成には[既存の実装 ProdLogger](https://github.com/bearsunday/BEAR.Resource/blob/1.x/src/ProdLogger.php)を参考にしてください。

### エラーログ {#error-log}

捕捉されなかったエラーはレスポンスに`logref` IDを付与し、整形された例外を`Psr\Log\LoggerInterface`にバインドされたロガーへ送ります（独自のロガーをバインドしていなければPHPの`error_log`）。既定では`var/log/{context}`に`logref.{id}.log`ファイルも書かれ、`last.logref.log`が最新のものを指します。`ProdModule`は代わりに`NullLogRefWriter`をバインドするため、プロダクションではファイルを書きません。エラーごとのファイルを残すには、アプリケーションの`ProdModule`で`LogRefWriterInterface`を`FileLogRefWriter`にバインドします。

## デプロイ

デプロイの戦略は2つです。

### 完全な事前コンパイル（推奨） {#aot-compile}

ビルドで[コンパイル](#compilation-recommended)し、コンパイル済みの成果物を配布します。特徴はコールドスタートの速さ（起動は成果物を読むだけ）、スケール（増えるインスタンスはすべて同じ成果物から起動）、安全性（DIの構成エラーはビルドのexitコード1で止まり、本番に届きません）です。起動は成果物に何も書き込まないので、ツリーを読み取り専用のまま配れます（[Read-only deployment](#writable-paths)）。

成果物の代表的な形は2つです。コンテナパイプラインがあるなら[Dockerマルチステージビルド](#docker-multi-stage)で、コンパイルをイメージのビルドに固定します。パイプラインのない環境では[Phar](phar.html)がこの形を1ファイルで実現します。デプロイは1ファイルのコピーで済みます。成果物の同一性と安全性を、CIの規律ではなくパックが強制します。

* CIではコンパイルの終了コードを合否判定に使います
* ランタイムで変わる値（接続先・トークン等）は焼き込まず、ランタイム解決にします
* 起動時に組み立てるオブジェクトグラフは、ビルド環境にないサービスなしで組み立てられる必要があります → [`.compile.php`](#compile-php)
* 読み取り専用の実行環境では[書き込み先の宣言](#writable-paths)を併用します

### ヘルスチェック時のオンデマンドコンパイル {#health-check-compile}

コンパイルせずに配布し、デプロイ先の最初のリクエストがコンパイルします。特徴は、パスや環境変数など実環境の値がそのまま使われることです。書き込めるツリーで未コンパイルの成果物が起動すると、その場でコンパイルされて`Compiled DI scripts on demand`のnoticeが出ます。リリースは別のディレクトリに展開し、ヘルスチェックが通ってからトラフィックを向けます。その最初のリクエストがヘルスチェックなので、コンパイルの失敗はトラフィックが来る前に現れます。インスタンスごとにコンパイルが走るため、成果物の同一性は事前コンパイルに劣ります。

<a id="compilation"></a>
### コンパイル {#compilation-recommended}

コンパイルはDI/AOP用の動的ファイルやアノテーションなどの静的キャッシュを事前に作成し、最適化された`autoload.php`と`preload.php`を出力します。

ビルドスクリプトはアプリケーションを**名乗るだけ**で、起動はしません（BEAR.Package 1.22以降。スケルトンは`bin/compile.php`）。

```php
<?php
// bin/compile.php
use BEAR\Package\Compiler;

require dirname(__DIR__) . '/vendor/autoload.php';

ini_set('memory_limit', '-1');

$context = $argv[1] ?? 'prod-app';

exit((new Compiler('MyVendor\MyProject', $context, dirname(__DIR__)))());
```

スクリプトが名乗るのはアプリケーション名、context、アプリケーションのディレクトリで、アプリケーションは起動しません。`Compiler::phar()`はコンパイル結果を1つのアーカイブにします（BEAR.Package 1.24以降）→ [Phar](phar.html)

```json
"scripts": {
    "compile": "php bin/compile.php"
}
```

* コンパイルをすれば全てのクラスでインジェクションを行うのでランタイムでDIのエラーが出る可能性が極めて低くなります。
* `.env`に含まれた内容はPHPファイルに取り込まれるのでコンパイル後に`.env`を消去可能です。

DIスクリプトの出力先は`{appDir}/var/build/{context}/di`です。ビルドディレクトリにはコンパイルが作ったものだけが入り、リクエストが書くものは入りません。だから読み取り専用で配れます。成果物に同梱されていれば実行時はコンパイルせず読むだけです。

`vendor/bin/bear.compile` は BEAR.Package 1.24 で削除されました。移行手順は [BEAR.Package#482](https://github.com/bearsunday/BEAR.Package/issues/482) を参照してください。

#### 複数コンテキストのコンパイル {#multiple-contexts}

コンテントネゴシエーションを行う場合など（例：api-app, html-app）1つのアプリケーションで複数コンテキストをコンパイルするときは、スクリプト内のループにします。`autoload.php`と`preload.php`は固定パスに書かれ、次のコンパイルで消えるので、その都度 rename します。

```php
// bin/compile.php
$appDir = dirname(__DIR__);

foreach (['prod-hal-api-app', 'prod-html-app'] as $context) {
    $code = (new Compiler('MyVendor\MyProject', $context, $appDir))();
    if ($code !== 0) {
        exit($code);
    }

    foreach (['preload.php', 'autoload.php'] as $written) {
        if (! rename($appDir . '/' . $written, $appDir . '/' . $context . '.' . $written)) {
            exit(1);
        }
    }
}

exit(0);
```

[`opcache.preload`](https://www.php.net/manual/ja/opcache.preloading.php) は PHP プロセス単位の設定です。複数コンテキストを preload する場合は**それぞれ別プロセス（php-fpm プール等）**になり、プロセスごとに退避した preload を指します（例：api 用プールは `opcache.preload=/path/to/prod-hal-api-app.preload.php`、html 用プールは `/path/to/prod-html-app.preload.php`）。

context ごとに[Phar](phar.html)にする場合、`preload.php`はアーカイブに入るので rename しません。

#### compile step {#compile-steps}

モジュールは compile step（`BEAR\Sunday\Compile\CompileStepInterface`）をバインドでき、コンパイルがそれを実行します。step にはビルドディレクトリの下に自分専用の空のディレクトリが渡されます。名前はバインディングのキーで、書いたものは成果物に同梱されます。

```text
{appDir}/var/build/{context}/di        コンパイル済みDIスクリプト
{appDir}/var/build/{context}/qiq       Qiqがコンパイルしたテンプレート
{appDir}/var/build/{context}/twig      Twigのキャッシュ
```

テンプレートエンジンがこれを使います。最初のリクエストでコンパイルするものは残っておらず、そのためにアプリケーションルート配下を書き込み可能にする必要もありません。step が失敗するとコンパイルマーカーが残らないので、テンプレートの無いビルドを配信するのではなく、次の起動が再びコンパイルします。

bear/sunday 1.9以降が必要です。背景: [BEAR.Package#501](https://github.com/bearsunday/BEAR.Package/pull/501)

#### .compile.php {#compile-php}

BEAR.Package 1.27以降は`.compile.php`を読み込みません。残っていると`E_USER_DEPRECATED`が出て、ファイルは無視されます。`.compile.php`と、そこで読み込んでいたダミーのクラスを削除してください。

`.compile.php`のダミーは、コンパイルのプロセス全体で本物のクラスを置き換えていました。そのため、生成されるDIスクリプトにダミーのコンストラクタやインターセプタの束縛が入っていました。1.22以降は、コンパイルマーカーが合えば本番がそのDIスクリプトでそのまま起動します。その結果、コンストラクタが本物と違うダミーはコンパイルが通ったまま本番で`ArgumentCountError`になり、メソッドの属性がないダミーは本番でインターセプタ（トランザクションなど）が効かなくなっていました。背景: [BEAR.Package#530](https://github.com/bearsunday/BEAR.Package/pull/530)

代わりにコンパイルが必要とするのは次のことです。

* **起動時に組み立てるオブジェクトグラフは、ダミーなしで組み立てられること。** コンパイルは、起動のたびと同じく`AppInterface`とその依存を組み立てます。そのグラフの中のコンストラクタやプロバイダでは、DB・キャッシュ・外部サービスに接続したり、認証などリクエストごとの状態を読んだりしないでください。接続は最初に使うときに行います。`StorageRedisEnvModule`と`StoragePdoModule`はいずれも実行時に環境変数からDSNを解決し初回利用時まで遅延接続するため、コンパイル時にストアへの到達も認証情報の焼き込みも不要です。
* **リクエスト時に動くコードには、ダミーは要りません。** `preload.php`と`autoload.php`を記録するために、コンパイルは本物のサービスで`GET /`を2回実行します。そのページが書き込みや送信をするなら、それもコンパイル時に2回起きます。リクエストの実行中に失敗してもコンパイルは止まらず、STDERRに`get <uri> failed while recording preload.php: <例外>: <メッセージの1行目>`と出て、そのリクエストの残りで読み込まれるクラスが`preload.php`から抜けます。`/`にページがないときは何も出ません。`preload.php`を欠けなく作るには、ページが動く場所でコンパイルします。
* **モジュールが`configure()`で読む値は、コンパイルしたマシンの値で焼き込まれます。** `.compile.php`で偽の値を置くことはできなくなりました。本物の値でコンパイルするか、プロバイダ束縛で実行時に読みます。

1.26までは、Compilerが`.compile.php`を読み込みます。ダミーには、本物のクラスのコンストラクタと、インターセプタが対象にするメソッドとその属性を写してください。1.22以降は、コンパイル済みのスクリプトをコンパイルマーカーごと配ると、食い違いがそのまま本番を壊します。

#### autoload.php {#autoloadphp}

`{project_path}/autoload.php`に最適化されたautoloadファイルが出力されます。中身は、コンパイルで実際に使われたクラスファイルを並べた`require`のリストで、残りはcomposerのオートローダーに委ねます。アプリケーションが使うクラスにはオートローダーの解決そのものが起きません。`composer dump-autoload --optimize`はクラスマップの検索を速くしますが、クラスごとのオートローダー呼び出しは残ります。この`autoload.php`はそれを消すので、**preloadを使わない構成**でリクエストごとのautoloadコストを下げます。

注意：`preload.php` を使う場合は利用クラスの大半が起動時に読み込まれるので、この `autoload.php` はほぼ不要です（composer の `vendor/autoload.php` で十分）。つまり `autoload.php` は **preload を使えない環境向けのフォールバック**という位置づけです。

#### preload.php {#preloadphp}

`{project_path}/preload.php`に最適化されたpreload.phpファイルが出力されます。preloadを有効にするためにはphp.iniで[opcache.preload](https://www.php.net/manual/ja/opcache.configuration.php#ini.opcache.preload)、[opcache.preload_user](https://www.php.net/manual/ja/opcache.configuration.php#ini.opcache.preload-user)を指定する必要があります。

例）
```ini
opcache.preload=/path/to/project/preload.php
opcache.preload_user=www-data
```

#### module.dot {#module-dot}

コンパイルをすると"dotファイル"が出力されるので[graphviz](https://graphviz.org/)で画像ファイルに変換するか、[GraphvizOnline](https://dreampuf.github.io/GraphvizOnline/)を利用すればオブジェクトグラフを表示できます。スケルトンの[オブジェクトグラフ](/images/screen/skeleton.svg)もご覧ください。

```bash
dot -T svg module.dot > module.svg
```

### Read-only deployment（サーバーレス、イミュータブルコンテナ） {#writable-paths}

サーバーレスやイミュータブルコンテナでは書き込めるディレクトリが制限されることがあります。VercelやAWS Lambda、`docker run --read-only`や`readOnlyRootFilesystem: true`で起動したコンテナでは、プロジェクトのディレクトリは読み取り専用で、書き込めるのは`/tmp`など1つのディレクトリだけです。通常のVPSや共有ホストでは不要です。

アプリケーションは自身の`ProdModule`で書き込み先を宣言します。

```php
<?php
// src/Module/ProdModule.php
namespace MyVendor\MyProject\Module;

use BEAR\Package\Context\ProdModule as PackageProdModule;
use BEAR\Package\Module\ReadOnlyAppModule;
use Ray\Di\AbstractModule;

class ProdModule extends AbstractModule
{
    protected function configure(): void
    {
        $this->install(new ReadOnlyAppModule());
        $this->install(new PackageProdModule());
    }
}
```

省略したときは、起動したマシンの一時ディレクトリ（[`sys_get_temp_dir()`](https://www.php.net/sys_get_temp_dir)）の下になります。アプリケーション名・アプリケーションディレクトリ・contextで分かれます。

```text
{appDir}/var/build/{context}/di                                        コンパイル済みDIスクリプト（成果物内）
{一時ディレクトリ}/MyVendor/MyProject/{appDirハッシュ}/var/tmp/{context}   クエリリポジトリのキャッシュ
{一時ディレクトリ}/MyVendor/MyProject/{appDirハッシュ}/var/log/{context}
```

一時ディレクトリの場所はphp.iniの[`sys_temp_dir`](https://www.php.net/manual/ja/ini.core.php#ini.sys-temp-dir)で決まります。起動時に渡すこともできます。

```bash
php -d sys_temp_dir=/mnt/tmp public/index.php
```

パスにアプリケーション名とcontextが入るのは、ローカルキャッシュのキーがリソースURIだからです。区切りがないまま2つのアプリケーションや2つのcontextが同じディレクトリを共有すると、互いのキャッシュエントリで応答してしまいます。appDirハッシュも同じ理由で、同じアプリケーションの別チェックアウトを分けます。

エントリポイントに変更はありません。環境変数も要りません。ビルドと起動で合わせるものがないので、同じ成果物がどのマシンでもそのマシンの答えで起動します。

書き込み先の決め方は2つです。既定のままシステム依存にして、その依存（`sys_temp_dir`）を環境側で操作するのが基本です。php.iniも起動オプションも操作できない環境でだけ、絶対パスを渡して固定値を焼き込みます。

パスを渡すと、その通りに使われます。

```php
$this->install(new ReadOnlyAppModule('/tmp/myapp/tmp', '/tmp/myapp/log'));
```

渡した値はコンパイル時に、そのままコンテナに入ります。このビルドを起動するマシンで使える絶対パスを渡してください。書けるかどうかは、何かが書く時点でファイルシステムが答えます。

片方だけ渡すこともできます。渡さなかった方は起動時に決まります。

```php
$this->install(new ReadOnlyAppModule(logDir: '/var/log/myapp'));
```

コンパイル済みDIスクリプトは`appDir`配下に残り、デプロイ成果物に同梱されます。新しいインスタンスの一時ディレクトリは空なので、DIスクリプトまでそこに移すとコールドスタートのたびに再コンパイルになります（リソース5個のアプリケーションで、再コンパイルが0.38秒、成果物からの読み込みが0.018秒）。

コンパイルされていない成果物を起動すると`NotCompiledException`で止まります。書き込めるツリーなら、その場でコンパイルして`Compiled DI scripts on demand`のnoticeが出ます。

自身に書き込まない1ファイルの成果物にするには[Phar](phar.html)を参照してください。

BEAR.Package 1.24以降が必要です。背景: [BEAR.Package#491](https://github.com/bearsunday/BEAR.Package/pull/491)

### Dockerマルチステージビルド {#docker-multi-stage}

コンパイルはビルドの仕事です。Dockerの[マルチステージビルド](https://docs.docker.com/build/building/multi-stage/)を使うと、コンパイルをイメージのビルドに固定できます。

```dockerfile
FROM php:8.3-cli AS build
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
WORKDIR /app
COPY . .
RUN composer install --no-dev --prefer-dist --no-progress
RUN php bin/compile.php prod-app

FROM php:8.3-apache
COPY --from=build /app /var/www/app
```

起動するイメージにはコンパイル済みのDIスクリプトが入っていて、起動時にすることが残っていません。コールドスタートは成果物を読むだけになり（上記の実測で0.38秒→0.018秒）、スケールアウトで増えるインスタンスはすべて同じ成果物から起動するので、どのコンテナも同じ答えを返します。実行ステージを`docker run --read-only`で起動するなら[書き込み先の宣言](#writable-paths)と合わせます。

これは[完全な事前コンパイル](#aot-compile)の形です。接続先やトークンなどランタイムで変わる値は焼き込まず、ランタイム解決にします。
