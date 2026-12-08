---
layout: docs-ja
title: Redis DSN
category: Manual
permalink: /manuals/1.0/ja/redis-dsn.html
---
# Redis DSN

リソースのキャッシュを Redis に保存する `StorageRedisEnvModule` は、Redis の DSN を実行時に環境変数から `Ray\Di\EnvProvider` で解決します。認証情報がコンパイル済みの DI スクリプトに焼き込まれないため、インラインで DSN を渡す `StorageRedisDsnModule`（非推奨）の代わりにこちらを使います。このページはその DSN の書式と接続オプションのリファレンスです。

```php
use BEAR\QueryRepository\StorageRedisEnvModule;

$this->override(new StorageRedisEnvModule(
    dsnEnv: 'REDIS_DSN',
    options: ['timeout' => 5],
));
```

解決された DSN と `options` は既定で `lazy => true` を補ったうえで Symfony の `RedisAdapter::createConnection()` に渡されます。Symfony が対応する DSN 書式とオプションをそのまま使えます。キャッシュ全体の設定は[キャッシュ](cache.html)を参照してください。

Note: 以下は[symfony/cacheのドキュメント](https://symfony.com/doc/current/components/cache/adapters/redis_adapter.html#configure-the-connection)から DSN 設定の部分だけを抽出して加工したものです。

> 注意:
> 要件: Redis サーバーに加え、`\Redis`、`\RedisArray`、`RedisCluster`、`\Relay\Relay`、`\Relay\Cluster`、または `\Predis` を実装する拡張機能かライブラリが必要です。

## 接続の設定

データソース名（DSN）を使用して Redis クライアントクラスインスタンスを作成および設定します:

DSN は、IP/ホスト（およびオプションのポート）またはソケットパス、さらにパスワードとデータベースインデックスを指定できます。接続に TLS を有効にするには、スキーマ `redis` を `rediss` に置き換える必要があります（2番目の `s` は "secure" を意味します）。

> 注意:
> このアダプターのデータソース名（DSN）は、次のいずれかの形式を使用する必要があります。
>
> ```
> redis[s]://[pass@][ip|host|socket[:port]][/db-index]
> ```
>
> ```
> redis[s]:[[user]:pass@]?[ip|host|socket[:port]][&params]
> ```
>
> プレースホルダー `[user]`、`[:port]`、`[/db-index]`、`[&params]` の値はオプションです。

以下は、利用可能な値の組み合わせを示す一般的な DSN の例です:

```php
use Symfony\Component\Cache\Adapter\RedisAdapter;

// ホスト "my.server.com" とポート "6379"
RedisAdapter::createConnection('redis://my.server.com:6379');

// ホスト "my.server.com"、ポート "6379"、データベースインデックス "20"
RedisAdapter::createConnection('redis://my.server.com:6379/20');

// ホスト "localhost"、認証 "abcdef"、タイムアウト 5 秒
RedisAdapter::createConnection('redis://abcdef@localhost?timeout=5');

// ソケット "/var/run/redis.sock" と認証 "bad-pass"
RedisAdapter::createConnection('redis://bad-pass@/var/run/redis.sock');

// ホスト "redis1"（Docker コンテナ）、代替 DSN 構文を使用し、データベースインデックス "3" を選択
RedisAdapter::createConnection('redis:?host[redis1:6379]&dbindex=3');

// 代替 DSN 構文を使用した認証情報の提供
RedisAdapter::createConnection('redis:default:verysecurepassword@?host[redis1:6379]&dbindex=3');

// 単一の DSN で複数のサーバーを定義することもできます
RedisAdapter::createConnection('redis:?host[localhost]&host[localhost:6379]&host[/var/run/redis.sock:]&auth=my-password&redis_cluster=1');
```

Redis の高可用性を提供する Redis Sentinel は、PHP Redis 拡張機能 v5.2+ または Predis ライブラリを使用する場合にサポートされています。サービスグループの名前を設定するには、`redis_sentinel` パラメータを使用します:

```php
RedisAdapter::createConnection('redis:?host[redis1:26379]&host[redis2:26379]&host[redis3:26379]&redis_sentinel=mymaster');

// 認証情報の提供
RedisAdapter::createConnection('redis:default:verysecurepassword@?host[redis1:26379]&host[redis2:26379]&host[redis3:26379]&redis_sentinel=mymaster');

// 認証情報の提供とデータベースインデックス "3" の選択
RedisAdapter::createConnection('redis:default:verysecurepassword@?host[redis1:26379]&host[redis2:26379]&host[redis3:26379]&redis_sentinel=mymaster&dbindex=3');
```

> 注意:
> DSN パラメータとして渡せる他のオプションについては、`Symfony\Component\Cache\Traits\RedisTrait` を参照してください。


### 利用可能なオプション

`class` (型: `string`, デフォルト: `null`)
返す接続ライブラリを指定します。`\Redis`、`\Relay\Relay`、または `\Predis\Client` のいずれかです。
指定されていない場合、フォールバック値は次の順序で、最初に利用可能なものが使用されます:
`\Redis`、`\Relay\Relay`、`\Predis\Client`。Sentinel を使用している場合にマスター情報の取得に問題が発生した場合は、明示的に `\Predis\Client` に設定してください。

`persistent` (型: `int`, デフォルト: `0`)
永続的な接続の使用を有効または無効にします。値が `0` の場合は永続的な接続を無効にし、
値が `1` の場合は有効にします。

`persistent_id` (型: `string|null`, デフォルト: `null`)
永続的な接続に使用する永続的な ID 文字列を指定します。

`timeout` (型: `int`, デフォルト: `30`)
接続試行がタイムアウトするまでに Redis サーバーに接続するために使用される時間（秒単位）を指定します。

`read_timeout` (型: `int`, デフォルト: `0`)
基礎となるネットワークリソースで読み取り操作を実行する際に、操作がタイムアウトするまでに
使用される時間（秒単位）を指定します。

`retry_interval` (型: `int`, デフォルト: `0`)
クライアントがサーバーとの接続を失った場合の再接続試行間の遅延（ミリ秒単位）を指定します。

`tcp_keepalive` (型: `int`, デフォルト: `0`)
接続の TCP キープアライブタイムアウト（秒単位）を指定します。これには
phpredis v4 以上と TCP キープアライブが有効なサーバーが必要です。

`lazy` (型: `bool`, デフォルト: `null`)
バックエンドへの遅延接続を有効または無効にします。スタンドアロンコンポーネントとして
使用する場合はデフォルトで `false` になり、Symfony アプリケーション内で使用する場合は
デフォルトで `true` になります。

`redis_cluster` (型: `bool`, デフォルト: `false`)
Redis クラスターを有効または無効にします。実際に渡される値は関係ありません。緩い比較
チェックを通過する限り、`redis_cluster=1` で十分です。

`redis_sentinel` (型: `string`, デフォルト: `null`)
センチネルに接続されているマスター名を指定します。

`sentinel_master` (型: `string`, デフォルト: `null`)
`redis_sentinel` オプションのエイリアスです。

`dbindex` (型: `int`, デフォルト: `0`)
選択するデータベースインデックスを指定します。

`failover` (型: `string`, デフォルト: `none`)
クラスター実装のフェイルオーバーを指定します。`\RedisCluster` の場合、有効なオプションは
`none`（デフォルト）、`error`、`distribute`、または `slaves` です。`\Predis\ClientInterface` の
場合、有効なオプションは `slaves` または `distribute` です。

`ssl` (型: `array`, デフォルト: `null`)
SSL コンテキストオプション。詳細については `php.net/context.ssl` を参照してください。

> バージョン 7.1 で追加:
> `sentinel_master` オプションが `redis_sentinel` のエイリアスとして Symfony 7.1 で導入されました。

> 注意:
> `Predis` ライブラリを使用する場合、いくつかの追加の Predis 固有のオプションが利用可能です。
> 詳細については、`Predis 接続パラメータ` のドキュメントを参照してください。

## Redis の設定

Redis をキャッシュとして使う場合は `maxmemory` と `maxmemory-policy` を設定します。`StorageRedisEnvModule` はタグを含むすべてのキーに有効期限を付けて保存するため、`volatile-lru` と `allkeys-lru` のどちらでも定期的な `prune()` なしで安全に追い出されます。同じ Redis に追い出されては困る無期限キーが同居するなら `volatile-lru`、キャッシュ専用インスタンスなら `allkeys-lru` を選びます。`noeviction` ではメモリが埋まった時点で書き込みが OOM エラーになります。

```ini
maxmemory 100mb
maxmemory-policy volatile-lru
```
