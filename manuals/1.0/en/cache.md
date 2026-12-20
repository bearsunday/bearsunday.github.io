---
layout: docs-en
title: Cache
category: Manual
permalink: /manuals/1.0/en/cache.html
---

# Cache

> There are only two hard things in Computer Science: cache invalidation and naming things.
>
> -- Phil Karlton

## Overview

A good caching system fundamentally improves the quality of user experience and reduces resource utilization costs and environmental impact. BEAR.Sunday supports the following caching features in addition to traditional simple TTL-based caching:

* Event-driven cache invalidation
* Cache dependency resolution
* Donut cache and donut hole cache
* CDN control
* Conditional requests

### Distributed Cache Framework

A distributed caching system that follows REST constraints saves not only computational resources but also network resources. BEAR.Sunday provides a caching framework that integrates **server-side caches** (such as Redis and APC handled directly by PHP), **shared caches** (known as content delivery networks - CDNs), and **client-side caches** (cached by web browsers and API clients) with modern CDNs.

<img src="https://user-images.githubusercontent.com/529021/137062427-c733c832-0631-4a43-a6ee-4204e6be007c.png" alt="distributed cache">

## Tag-based Cache Invalidation

<img width="369" alt="dependency graph 2021-10-19 21 38 02" src="https://user-images.githubusercontent.com/529021/137910748-b6e95839-eeb7-4ade-a564-3cdcd5fdc09e.png">

Content caching has dependency issues. If content A depends on content B, and B depends on C, then when C is updated, not only must C's cache and ETag be updated, but also B's cache and ETag (which depends on C), and A's cache and ETag (which depends on B).

BEAR.Sunday solves this problem by having each resource hold the URI of dependent resources as tags. When a resource embedded with `#[Embed]` is modified, the cache and ETag of the resources that hold it as a dependency are invalidated, and cache regeneration occurs for the next request.

A resource embedded with `#[Embed]` that runs before the page is stored, for example because the page's `onGet()` reads it, is a dependency of the page, cached or not: a write to it, or a purge of its URI, invalidates the page. A hole has not run when the page is stored and does not reach the stored template.

Dependencies and holes are found at the top level of the body, where `#[Embed]` puts the request. A request that `onGet()` moves into a nested array, replaces or removes is neither. On a `#[CacheableResponse]` or `#[DonutCache]` page, a request in a nested array runs while the template renders, and its output is written into the stored template: its changes do not reach the page, and any per-user content in it is served to every visitor. To make a list of requests from data, build it in a `#[Cacheable]` child resource that keeps the requests at the top level of its own body, and embed that child.

How an embedded resource is used determines the behavior (see [Donut Cache](#donut-cache) below for holes):

| Need | Use | Effect of a resource purge |
|---|---|---|
| Per-user content (no shared cache) | a non-cacheable resource rendered as a hole on a `#[DonutCache]` page | that hole alone re-runs on every HIT |
| Shared content that changes on an event | a cacheable resource rendered as a hole (never read in `onGet()`) | the shell is recomposed from the stored template |
| A value the page's own `onGet()` reads | the embedded resource becomes a dependency | the whole stored entry is dropped and the next GET is a fresh miss |

### #[DependsOn]

The dependency above is automatic only for a resource embedded with `#[Embed]`. Data a resource reads without embedding it — through a query, a service call, or any other code — forms no dependency on its own. Declare the URI by hand with `#[DependsOn]`, and a write to it invalidates this resource the same way, without adding an `#[Embed]` just to create the dependency.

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

A write to the named URI, or a `#[Purge]`/`#[Refresh]` that names it, invalidates this resource, whether or not the named resource is cached.

To depend on each row of a list, name the top-level body key that holds the rows with `key`: `#[DependsOn(uri: 'app://self/article?id={id}', key: 'articles')]` with `$this->body['articles'] = [['id' => 1], ['id' => 2]]` depends on `?id=1` and `?id=2`. Alternatively, a row resource can name its list with `#[Link(rel: 'collection', href: 'app://self/articles')]` on its `onGet()`; a write to the row then purges the list, which needs no `#[DependsOn]` for its rows.

Template variables are read from the rows named by `key`, then from the top level of the body `onGet()` returns, then from the arguments of the request. An argument bound by `#[ResourceParam]` is not read back, so put its value in the body. A declaration that cannot expand fails the GET with `DependsOnNotExpandable`, storing nothing.

A `#[DependsOn]`, `#[Purge]`, or `#[Refresh]` URI must carry each required `onGet()` parameter of the resource it names, including a class parameter without a default and a required field of an `#[Input]` object. Without one, `TemplateLacksRequiredParameter` is thrown when the declaration is first read.

Dependencies are transitive: an entry also carries the tags of what its dependencies depend on, cached or not, so a write to any of them invalidates it. What a resource read through `#[ResourceParam]` depends on is carried in the same way. When what a dependency depends on cannot be read, for example because its `onGet()` takes a web context parameter such as `#[CookieParam]`, or because its constructor throws when there is no signed-in user, the response is sent with `Cache-Control: no-store` and is not stored.

Requires `bear/query-repository` 1.21 or later.

## Donut Cache

<img width="200" alt="donut caching" src="https://user-images.githubusercontent.com/529021/137097856-f9428918-5b76-4c0e-8cea-2472c15d82e9.png">

Donut caching is a partial caching technique for cache optimization. It separates content into cacheable and non-cacheable parts and combines them for output.

For example, consider content containing a non-cacheable resource like "`Welcome to $name`". The non-cacheable (do-not-cache) part is combined with other cacheable parts for output.

<img width="557" alt="image" src="https://user-images.githubusercontent.com/529021/139617102-1f7f436c-a1f4-4c6c-b90b-de24491e4c8c.png">

In this case, since the entire content is dynamic, the whole donut is not cached. Therefore, no ETag is output either.

## Donut Hole Cache

<img width="544" alt="image" src="https://user-images.githubusercontent.com/529021/139617571-31aea99a-533f-4b95-b3f3-6c613407d377.png">

When the donut hole part is cacheable, it can be handled the same way as donut cache. In the example above, a weather forecast resource that changes once per hour is cached and included in the news resource.

In this case, since the donut content as a whole (news) is static, the entire content is also cached and given an ETag. This creates cache dependency. When the donut hole content is updated, the entire cached donut needs to be regenerated.

This dependency resolution happens automatically. To minimize computational resources, the donut part computation is reused. When the hole part (weather resource) is updated, the cache and ETag of the entire content are also automatically updated.

### Recursive Donut

<img width="191" alt="recursive donut 2021-10-19 21 27 06" src="https://user-images.githubusercontent.com/529021/137909083-2c5176f7-edb7-422b-bccc-1db90460fc15.png">

The donut structure is applied recursively. For example, if A contains B and B contains C, when C is modified, A's cache and B's cache are reused except for the modified C part. A's and B's caches and ETags are regenerated, but database access for A and B content retrieval and view rendering are not performed.

The optimized partial cache structure performs content regeneration with minimal cost. Clients don't need to know about the content cache structure.

## Event-Driven Content

Traditionally, CDNs considered content requiring application logic as "dynamic" and therefore not cacheable by CDNs. However, some CDNs like Fastly and Akamai now support immediate or tag-based cache invalidation within seconds, making [this thinking obsolete](https://www.fastly.com/blog/leveraging-your-cdn-cache-uncacheable-content).

BEAR.Sunday dependency resolution works not only server-side but also on shared caches. When AOP detects changes and makes PURGE requests to shared caches, related cache invalidation occurs on shared caches just like server-side.

## Conditional Requests

<img width="468" alt="conditional request" src="https://user-images.githubusercontent.com/529021/137151061-8d7a5605-3aa3-494c-91c5-c1deddd987dd.png">

Content changes are managed by AOP, and content entity tags (ETags) are automatically updated. HTTP conditional requests using ETags not only minimize computational resource usage, but responses returning only `304 Not Modified` also minimize network resource usage.

# Usage

For classes to be cached, use the `#[DonutCache]` attribute for donut cache (when embedded content is not cacheable), and `#[CacheableResponse]` for other cases:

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

To cache only selected methods, leave the class unannotated and annotate the methods instead. In that case, mark the methods that change the cache with `#[RefreshCache]`:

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

Either approach applies all the features described in the overview. Because event-driven content is assumed, the cache is invalidated by events rather than by time; the default TTL depends on the CDN module, as described below. Note that `#[DonutCache]` does not cache the whole content, while `#[CacheableResponse]` does.

What a cache attribute stores is shared with every visitor, so put per-user values in a non-cacheable resource rendered as a hole on a `#[DonutCache]` page. QueryRepository inspects only the response's own `Cache-Control`. A per-user value that reaches the cached output by any other route is stored and served to every later visitor:

* a value of an embedded resource read in `onGet()`
* an embedded request placed inside an array in the body that the template prints (it is written into the template instead of becoming a hole)
* a value received through `#[ResourceParam]`
* a value generated in the template (for example a Twig function)

## TTL

TTL is specified with `DonutRepositoryInterface::putStatic()`.
`ttl` is the cache time for non-donut holes, `sMaxAge` is the cache time for CDNs.

```php
use BEAR\RepositoryModule\Annotation\CacheableResponse;

#[CacheableResponse]
class BlogPosting extends ResourceObject
{
    public function __construct(private DonutRepositoryInterface $repository)
    {}

    #[Embed(rel: "comment", src: "page://self/html/comment")]
    public function onGet(): static
    {
        // process ...
        $this->repository->putStatic($this, ttl: 10, sMaxAge: 100);

        return $this;
    }
}
```

### Default TTL value

For event-driven content, changes to the content must be reflected in the cache immediately. The default CDN TTL therefore depends on the installed CDN module: one year with `FastlyModule` or `AkamaiModule`, which purge by tag on each command, and 10 seconds otherwise (`CDN-Cache-Control: max-age=10, stale-while-revalidate=10`). A long TTL works only when the CDN's purge API, with its rate and concurrency limits, keeps up with your writes.

To change the CDN headers, implement and bind `CdnCacheControlHeaderSetterInterface`. Its `__invoke(ResourceObject $ro, ?int $sMaxAge)` is called for each 200 response the CDN may cache, with the CDN TTL the resource specified, or `null` when it specified none. Write the CDN headers to `$ro->headers`.

## Cache invalidation

Use the methods of `DonutRepositoryInterface` to manually invalidate the cache.
This will invalidate not only the specified cache, but also the cache of the ETag, any other resource that depends on it, and the cache of the ETag on the server side and, if possible, on the CDN.

```php
interface DonutRepositoryInterface
{
    public function purge(AbstractUri $uri): void;
    public function invalidateTags(array $tags): void;
}
```

### Invalidate by URI

```php
// app://self/articles has onGet(int $page = 1)
$this->repository->purge(new Uri('app://self/articles'));        // every page: ?page=1, ?page=2, ...
$this->repository->purge(new Uri('app://self/articles?page=2')); // ?page=2 only
```

Besides its own URI tag, each cached entry carries a group tag: the tag of its URI after removing the `onGet()` parameters that have a default value and any query `onGet()` does not declare. A purge of a URI drops the entries of that URI and the entries whose group tag is the tag of that URI. The group tag of `app://self/articles?page=2` is the tag of `app://self/articles`, so purging `app://self/articles` drops it. No group tag keeps a default-valued parameter, so purging `app://self/articles?page=1` drops only the entries of that URI. The `#[Purge]` and `#[Refresh]` method attributes, which purge the URI they name after the method runs (`#[Refresh]` then fetches it again), work the same way. A page that embeds such a variant (`app://self/articles?page=2`) as a cached dependency (see [Tag-based Cache Invalidation](#tag-based-cache-invalidation)) carries its group tag as well and is dropped with it.

A write method of a `#[Cacheable]` or `#[CacheableResponse]` resource, and a method marked `#[RefreshCache]`, purges its own URI with the default-valued parameters removed, so a write to `app://self/articles` drops every page of the list. A write method of a `#[DonutCache]` resource automatically purges its own URI only when it is marked `#[RefreshCache]`.

A required parameter stays in the group tag under the key the request used. For `onGet(int $userId, int $page = 1)`, an entry requested as `?user_id=1&page=2` is dropped by a purge of `?user_id=1`, not by one of `?userId=1`. The automatic purge after a write purges both the parameter name (`?userId=1`) and its snake_case form (`?user_id=1`), so it reaches the entry whichever spelling the GET used; a GET that mixes the two across its required keys (`?userId=1&post_id=2`) is not reached. This needs bear/query-repository 1.20.1 or later.

### Invalidate by tag

```php
$this->repository->invalidateTags(['template_a', 'campaign_b']);
```

### Invalidate the whole application

Add `#[PurgeAll]` to a write that changes what every page shows, such as site-wide settings. After the method runs, it invalidates every stored entry, `page://` and `app://` alike, on the server and on the CDN. A resource that depends on another is declared with `#[Embed]`, `#[DependsOn]` or `#[Purge]` instead.

`#[PurgeAll]` requires `AppSurrogateKeyModule`. Its key is added to every stored entry and to the `Surrogate-Key` of each stored response:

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

* It runs only for `onPost()`, `onPut()`, `onPatch()` and `onDelete()`, and only when the response is below 400.
* Without `AppSurrogateKeyModule`, the method throws `AppSurrogateKeyNotBound` before it runs.
* Entries stored before the module was installed do not carry the key. On the first deploy, clear the server-side cache or bump the `CacheVersionModule` version, and clear the CDN cache; a version bump does not reach the CDN.
* Invalidating the CDN requires a `PurgerInterface` binding, such as `FastlyModule`.

### Tag Invalidation in CDN

In order to enable tag-based cache invalidation in CDN, you need to implement and bind `PurgerInterface`.

```php
use BEAR\QueryRepository\PurgerInterface;

interface PurgerInterface
{
    public function __invoke(string $tag): void;
}
```

### Specify dependent tags

Use the `SURROGATE_KEY` header to specify the key for PURGE. Use a space as a separator for multiple strings.

```php
use BEAR\QueryRepository\Header;

class Foo
{
    public $headers = [
        Header::SURROGATE_KEY => 'template_a campaign_b'
    ];
```

If the cache is invalidated by `template_a` or `campaign_b` tags, Foo's cache and Foo's ETag will be invalidated both server-side and CDN.

### Resource Dependencies

Use `UriTagInterface` to convert a URI into a dependency tag string.

```php
public function __construct(private UriTagInterface $uriTag)
{}
```
```php
$this->headers[Header::SURROGATE_KEY] = ($this->uriTag)(new Uri('app://self/foo'));
```

This cache will be invalidated both server-side and CDN when `app://self/foo` is modified.

### Make an associative array a resource dependency

```php
// body contents
[
    ['id' => '1', 'name' => 'a'],
    ['id' => '2', 'name' => 'b'],
]
```
If you want to generate a list of dependent URI tags from a `body` associative array like the above, you can specify the [URI template](uri_template.html) with the `fromAssoc()` method.

```php
$this->headers[Header::SURROGATE_KEY] = $this->uriTag->fromAssoc(
    uriTemplate: 'app://self/item{?id}',
    assoc: $this->body
);
```

In the above case, this cache will be invalidated for both server-side and CDN when `app://self/item?id=1` and `app://self/item?id=2` are changed.

## Configuration

### Storage Marshaller (Redis / PDO)

Both `StorageRedisEnvModule` and `StoragePdoModule` compress stored values with `deflate` by default when `marshallingOptions` is empty (pass `['enabled' => false]` to store values uncompressed).

A marshaller handles the serialization of PHP objects and arrays when storing them in the backend, and deserialization when retrieving them.

```php
use BEAR\QueryRepository\StorageRedisEnvModule;

$this->override(
    new StorageRedisEnvModule(
        dsnEnv: 'REDIS_DSN',
        marshallingOptions: [
            'enabled' => true,
            'type' => 'deflate',      // 'default' or 'deflate'
            'use_igbinary' => true    // requires ext-igbinary
        ]
    )
);
```

`StoragePdoModule` accepts the same `marshallingOptions` parameter (see [Production](production.html#cache) for PDO setup and `prune()` maintenance).

**Marshaller types:**

- `default`: Uses PHP's standard serialization (enabling `use_igbinary` uses a more efficient binary format)
- `deflate`: Compresses data before storing (uses zlib)

For the Redis DSN format (authentication, TLS, Sentinel, Cluster, etc.) and connection options, see [Redis DSN](redis-dsn.html).

## CDN-specific Modules

If you install a module that supports a specific CDN, vendor-specific headers will be output.

```php
$this->install(new FastlyModule());
$this->install(new AkamaiModule());
```

## Multi-CDN

You can also configure a multi-tier CDN and set the TTL according to the role. For example, in this diagram, a multi-functional CDN is placed upstream, and a conventional CDN is placed downstream. Content invalidation is done for the upstream CDN, and the downstream CDN uses it.

<img width="344" alt="multi cdn diagram" src="https://user-images.githubusercontent.com/529021/137098809-ec949a15-8efb-4d03-9808-3be15523ade7.png">


# Response headers

BEAR.Sunday handles CDN cache control automatically and outputs the CDN headers. Client cache control is described in `$headers` of the ResourceObject depending on the content.

This section is important for security and maintenance purposes.
Make sure to specify the `Cache-Control` in all ResourceObjects.

### Do not cache

Always specify content that cannot be cached.

```php
ResponseHeader::CACHE_CONTROL => CacheControl::NO_STORE
```

With `#[NoHttpCache]`, a resource's `onGet()` returns `Cache-Control: private, no-store, no-cache, must-revalidate` whatever its status. It cannot be combined with `#[Cacheable]`, `#[CacheableResponse]` or `#[DonutCache]`; a GET of such a resource throws `UnstorableDeclaration`:

```php
use BEAR\RepositoryModule\Annotation\NoHttpCache;

#[NoHttpCache]
class Cart extends ResourceObject
{
    // ...
}
```

If a `#[Cacheable]`/`#[CacheableResponse]`/`#[DonutCache]` response sets its own `Cache-Control` to `private` or `no-store` - including a `$headers` property default such as `CacheControl::NO_STORE` - that response is not stored server-side. Its own header is kept, and the CDN-facing headers are removed. No `max-age` is appended to a `no-store` response.

To keep the server-side cache while telling the client `no-store`, add `#[HttpCache(noStore: true)]`:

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

### Conditional requests

Check the server for content changes before using the cache. Server-side content changes will be detected and reflected.

```php
ResponseHeader::CACHE_CONTROL => CacheControl::NO_CACHE
```

### Specify client cache time

The client is cached on the client. This is the most efficient cache, but server-side content changes will not be reflected at the specified time.

Also, this cache is not used when the browser reloads. The cache is used when a transition is made with the `<a>` tag or when a URL is entered.

```php
ResponseHeader::CACHE_CONTROL => 'max-age=60'
```

If response time is important to you, consider specifying SWR.

```php
ResponseHeader::CACHE_CONTROL => 'max-age=30 stale-while-revalidate=10'
```

In this case, when the max-age of 30 seconds is exceeded, the old cached (stale) response will be returned for up to 10 seconds, as specified in the SWR, until a fresh response is obtained from the origin server. This means that the cache will be updated sometime between 30 and 40 seconds after the last cache update, but every request will be a response from the cache and will be fast.

#### RFC7234 compliant clients

To use the client cache with APIs, use an RFC7234 compliant API client.

* iOS [NSURLCache](https://nshipster.com/nsurlcache/)
* Android [HttpResponseCache](https://developer.android.com/reference/android/net/http/HttpResponseCache)
* PHP [guzzle-cache-middleware](https://github.com/Kevinrob/guzzle-cache-middleware)
* JavaScript(Node) [cacheable-request](https://www.npmjs.com/package/cacheable-request)
* Go [lox/httpcache](https://github.com/lox/httpcache)
* Ruby [faraday-http-cache](https://github.com/plataformatec/faraday-http-cache)
* Python [requests-cache](https://pypi.org/project/requests-cache/)

### Private cache

Specify `private` if you do not want to share the cache with other clients. The cache will be saved only on the client side. In this case, do not specify the cache on the server side.

```php
ResponseHeader::CACHE_CONTROL => 'private, max-age=30'
```

> Even if you use shared cache, you don't need to specify `public` in most cases.

## Cache design

APIs (or content) can be divided into two categories: **Information APIs** (Information APIs) and **Computation APIs** (Computation APIs). The **Computation API** is content that is difficult to reproduce and is truly dynamic, making it unsuitable for caching. The Information API, on the other hand, is an API for content that is essentially static, even if it is read from a DB and processed by PHP.

It analyzes the content in order to apply the appropriate cache.

* Information API or Computation API?
* Dependencies are
* Are the comprehension relationships
* Is the invalidation triggered by an event or TTL?
* Is the event detectable by the application or does it need to be monitored?
* Is the TTL predictable or unpredictable?

Consider making cache design a part of the application design process and make it a specification. It should also contribute to the safety of your project throughout its lifecycle.

### Adaptive TTL

Adaptive TTL is the ability to predict the lifetime of content and correctly tell the client or CDN when it will not be updated by an event during that time. For example, when dealing with a stock API, if it is Friday night, we know that the information will not be updated until the start of trading on Monday. We calculate the number of seconds until that time, specify it as the TTL, and then specify the appropriate TTL when it is time to trade.

The client does not need to request a resource that it knows will not be updated.

## #[Cacheable]

`#[Cacheable]` caches the resource's value (its `body`). `#[CacheableResponse]` caches the response (the representation) and has no `body` when served from the cache.

* `type: 'value'` (the default) stores only the `body` and renders the representation on each request, so the same value can be returned in another representation and used as a value when embedded.
* `type: 'view'` stores both the `body` and the representation.

Either way the response gets an ETag, and an embedded child that carries an ETag or a `Surrogate-Key` takes the entry with it when invalidated. `expiry` defaults to `never`: the server keeps the entry until it is invalidated, and the client gets `max-age=0` and revalidates with the ETag.

Use `#[Cacheable]` for a resource that is embedded and used as a value. A `#[CacheableResponse]` resource served from the cache has no `body`, so a page embedding it renders that part as `null` in JSON.

Example: cache on the server for 30 seconds, and on the client for 30 seconds. The client cache duration follows the server-side setting:

```php
use BEAR\RepositoryModule\Annotation\Cacheable;

#[Cacheable(expirySecond: 30)]
class CachedResource extends ResourceObject
{
    // ...
}
```

Example: cache on both the server and the client until the specified expiry date (the date in `$body['expiry_at']`):

```php
use BEAR\RepositoryModule\Annotation\Cacheable;

#[Cacheable(expiryAt: 'expiry_at')]
class CachedResource extends ResourceObject
{
    // ...
}
```

See the [HTTP Cache](https://bearsunday.github.io/manuals/1.0/ja/http-cache.html) page (Japanese) for more information.

## Observability

BEAR.QueryRepository can record what it actually did as a typed, schema-validated log tree
instead of free-text messages: a hit or a miss, what was saved and for how long, what was
invalidated, and whether the CDN purger reported the purge request as successful (not whether the
CDN's edge actually propagated it). Recording is off by default. Installing
`DevQueryRepositoryLogModule` turns it on; installing it alone does not change cache behavior.

The log can share one tree with the record of resource requests. With the wiring in
[Event Sourcing](event-sourcing.html)'s "One tree with
BEAR.QueryRepository", each cache decision (hit or miss, save, invalidation) nests inside the
`resource_request` that caused it, so one request reads in causal order: the resources it called
and what the cache decided for each. The `bear-observe` skill below sets this wiring up.

Both log modules require a host where one process serves one request (PHP-FPM, a CLI script).
Where it can prove otherwise — a RoadRunner worker, or inside a Swoole coroutine — a module
refuses to arm, says so through `error_log()`, and recording stays off with nothing else changed
([issue #179](https://github.com/bearsunday/BEAR.QueryRepository/issues/179)).

### Development

In an app that already installs `QueryRepositoryModule`, override it. `install()` leaves the
existing `NullSemanticLogger` binding in place and recording stays off.

```php
use BEAR\QueryRepository\DevQueryRepositoryLogModule;

$this->override(new DevQueryRepositoryLogModule($this->appMeta->logDir . '/query-repository'));
```

With the pool left at `QueryRepositoryModule`'s default `NullAdapter`, every GET is a miss and
the log never shows a hit. Override with `StoragePdoModule` (e.g. SQLite) or `StorageRedisEnvModule`
in development too, or bind a persistent adapter (such as `FilesystemAdapter`) to `ResourceObjectPool`.

Run one request and its session is written to `latest.json`. Earlier sessions stay beside it as timestamped files; the newest 100 are kept, and `keep:` changes the count. Render a session as a tree:

```bash
vendor/bin/stree var/log/{context}/query-repository/latest.json
```

For a standalone `Injector` with no `QueryRepositoryModule` installed elsewhere, pass one in so
the core cache bindings come with it:

```php
use BEAR\QueryRepository\QueryRepositoryModule;

$this->install(new DevQueryRepositoryLogModule(
    $logDir,
    module: new QueryRepositoryModule(),
));
```

### Production

`ProdQueryRepositoryLogModule` is for forensics, not monitoring. Hit rates and capacity belong to
metrics, which are cheaper and more accurate at that. Turn it on when a cache-correctness
incident — stale content, a purge that did not land — needs an answer metrics cannot give.
Override it the same way in an existing app:

```php
use BEAR\QueryRepository\ProdQueryRepositoryLogModule;

$this->override(new ProdQueryRepositoryLogModule(stream: 'php://stdout', sampleRate: 100));
```

Mutations and failed effects (a refused save, a failed invalidation or purge) are always kept,
because they have no other witness. `sampleRate` keeps 1 healthy (nothing went wrong) session in N
as a baseline; `0` disables sampling and keeps no healthy sessions at all. To keep a different
set, implement `RetentionPolicyInterface` and bind it after overriding the module — the writer
resolves it through DI, so the app's binding wins.

Each entry — `cache_hit`, `cache_miss`, `save_value`, `invalidate`, `cdn_headers`, and more —
links its own JSON Schema, so a session can be validated instead of grepped.

### For AI agents

An agent can do the setup and the reading above. Add the `bear-observe` skill that ships with
[BEAR.EventSourcing](https://github.com/bearsunday/BEAR.EventSourcing) to the project:

```bash
composer require --dev bear/event-sourcing
mkdir -p .claude/skills && cp -r vendor/bear/event-sourcing/skills/bear-observe .claude/skills/
```

Then ask it to read the cache log. The agent writes an observation `dev-` context (`DevModule`,
persistent pools, `bin/dev.php`) into the app, proves the wiring, runs one request and reads the
tree. When the log disagrees with what the code declares, it reports whether the app or the
library is at fault.

[BEAR.Skills](https://github.com/bearsunday/BEAR.Skills) is also available:

```
/plugin marketplace add bearsunday/BEAR.Skills
/plugin install bear-skills
```

It provides `bear-cache-gate` (installs a gate in `var/loop/` that reads the cache log and checks, per
flow, that the save, the hit and the invalidation actually happened). Reading the log is handled by `bear-observe` above.

See [Why the QueryRepository Log Records Everything](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/why-the-log-records-everything.md),
[Reading the Log](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/reading-the-log.md),
and [What the Cache Log Proves — and What It Does Not](https://github.com/bearsunday/BEAR.QueryRepository/blob/1.x/docs/what-the-log-proves.md)
for the full event vocabulary and its declared boundaries.

## Conclusion

Web content can be of the information (data) type or the computation (process) type. Although the former is essentially static, it is difficult to treat it as completely static content due to the problems of managing content changes and dependencies, so the cache was invalidated by TTL even though no content changes occurred. BEAR.Sunday's caching framework treats information-type content as static as possible, maximizing the power of the cache.


## Terminology

* [Conditional requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Conditional_requests)
* [ETag (entity tag)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag)
* [Event-driven content](https://www.fastly.com/blog/rise-event-driven-content-or-how-cache-more-edge)
* [Donut caching / partial caching](https://www.infoq.com/news/2011/11/MvcDonutCaching/)
* [Surrogate keys / tag-based invalidation](https://docs.fastly.com/en/guides/getting-started-with-surrogate-keys)
* Headers
  * [Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
  * [CDN-Cache-Control](https://blog.cloudflare.com/cdn-cache-control/)
  * [Vary](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary)
  * [Stale-While-Revalidate (SWR)](https://web.dev/articles/stale-while-revalidate)
