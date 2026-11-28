---
layout: docs-en
title: Resource Link
category: Manual
permalink: /manuals/1.0/en/resource_link.html
---

# Reousrce link

Resources can be linked to other resources. There are two types of links: external links [^LO], which link external resources, and internal links [^LE], which embed other resources in the resource itself.

[^LE]: [embedded links](http://amundsen.com/hypermedia/hfactor/#le) Example: html can embed independent image resources.
[^LO]: [out-bound links](http://amundsen.com/hypermedia/hfactor/#le) e.g.) html can link to other related html.

## Out-bound links

Specify links by `rel` (relation) and `href` of the link name. The `href` can be a regular URI or [RFC6570 URI template](https://github.com/ioseb/uri-template).

```php?start_inline
    #[Link rel: 'profile', href: '/profile{?id}']
    public function onGet($id): static
    {
        $this->body = [
            'id' => 10
        ];

        return $this;
    }
```

In the above example, `href` is represented by and `$body['id']` is assigned to `{?id}`. The output in [HAL](https://stateless.group/hal_specification.html) format is as follows

```json
{
    "id": 10,
    "_links": {
        "self": {
            "href": "/test"
        },
        "profile": {
            "href": "/profile?id=10"
        }
    }
}
```

### Link header {#link-header}

A link whose rel is `prefetch`, `canonical`, `next`, `prev`, `first` or `last` is also output in the RFC 8288 `Link` header when `onGet()` returns 200 (bear/resource 1.35+).

```php?start_inline
#[Link(rel: 'next', href: '/articles?page={next}')]
#[Link(rel: 'prefetch', href: '/article/{top_id}')]
public function onGet(int $page = 1): static
```

```
Link: </articles?page=2>; rel="next", </article/43>; rel="prefetch"
```

Only a GET link is output, and only when every variable of its href is in the body and the expanded href is a path starting with `/` or an `http(s)://` URL. At most five `prefetch` links are output. A link with any other rel appears in HAL `_links` but not in the `Link` header.

To output every rel in the `Link` header during development and check it against the HTML, use `BEAR\Dev\Html\LinkHeaderModule` of BEAR.DevTools. It is a different module from `BEAR\Resource\Module\LinkHeaderModule`.


## Internal links

A resource can embed another resource. Specify the resource in the `src` of `#[Embed]`.

Internally linked resources may also internally link other resources. In that case, another internally linked resource is needed, and the process is repeated recursively to obtain a **resource graph**. The client can retrieve the desired set of resources at once without having to fetch the resources multiple times. [^di] For example, instead of calling a customer resource and a product resource respectively, embed them both in an order resource.

[^di]:This is similar to an object graph where the dependency tree is a graph in DI.

```php?start_inline
use BEAR\Resource\Annotation\Embed;

class News extends ResourceObject
{
    #[Embed(rel: 'sports', src: '/news/sports')]
    #[Embed(rel: 'weather', src: '/news/weather')]
    public function onGet(): static
```

It is the resource **request** that is embedded. It is executed at rendering time, but before that you can add arguments with the `addQuery()` method or replace them with `withQuery()`.

A URI template can be used for the `src`, and **request method arguments** will be bound to it. (Unlike external links, it is not `$body`)

```php?start_inline
use BEAR\Resource\Annotation\Embed;

class News extends ResourceObject
{
    #[Embed(rel: 'website', src: '/website{?id}']
    public function onGet(string $id): static
    {
        // ...
        $this->body['website']->addQuery(['title' => $title]); // 引数追加
```

### Self linking

Linking a relation as `_self` in ``#[Embed]`` copies the linked resource state to its own resource state.

```php
namespace MyVendor\Weekday\ResourcePage;.

class Weekday extends ResourceObject
{
#[Embed(rel: '_self', src: 'app://self/weekday{?year,month,day}'])
public function onGet(string $id): static
{
```

In this example, the Page resource copies the state of the `weekday` resource of the App resource to itself.

### Internal links in HAL

Handled as `_embedded ` in the [HAL](https://github.com/blongden/hal) renderer.

## Link request

Clients can link resources connected by hyperlinks.

```php?start_inline
$blog = $this
    ->resource
    ->get
    ->uri('app://self/user')
    ->withQuery(['id' => 1])
    ->linkSelf("blog")
    ->eager
    ->request()
    ->body;
```

There are three types of links. The `body` linked resource of the original resource is embedded using `$rel` as the key.

* `linkSelf($rel)` which will be replaced with the link destination.
* `linkNew($rel)` the linked resource is added to the original resource
* `linkCrawl($rel)` crawl the link and create a resource graph.

### Links in the URI

A request writes its links in the fragment of its URI, and a URI with that fragment builds the same request. `#link=` lists `type:rel` in the order the links are followed.

```php?start_inline
$uri = $this->resource
    ->get
    ->uri('app://self/user')
    ->withQuery(['id' => 1])
    ->linkSelf('blog')
    ->toUri(); // app://self/user?id=1#link=self:blog

$blog = $this->resource->get('app://self/user#link=self:blog', ['id' => 1]);
```

Several links are joined with commas: `#link=self:blog,crawl:post-tree` is `->linkSelf('blog')->linkCrawl('post-tree')`. A rel is made of `A-Z a-z 0-9 _ -`. `uri()`, `get()` and `newRequest()` read the fragment and `toUri()` writes it; a request URI with any other fragment throws `UriException`.

A link can carry a query, `type:rel?query` (bear/resource 1.37+). The linked URI is the `#[Link]` href filled with values from the body; a link query is overlaid on the body to fill the href and is added to the query of the linked request.

```php?start_inline
class Order extends ResourceObject
{
    #[Link(rel: 'payment', href: 'app://self/payment{?id}')]
    public function onGet(int $id): static
    {
        $this->body = ['id' => $id];

        return $this;
    }
}
```

`app://self/order?id=1#link=self:payment` GETs `app://self/payment?id=1`, and `app://self/order?id=1#link=self:payment?card=1234` GETs `app://self/payment?id=1&card=1234`. Only top-level body values fill the href. A crawl link takes no query.

The resource client follows the links after it retrieves the resource, so they do not change which resource the URI names.

> **Note**: What is the `#`? In [RFC 3986 §3.5](https://www.rfc-editor.org/rfc/rfc3986#section-3.5), a fragment identifies a secondary resource by reference to a primary resource: a portion or a view of it, or "some other resource defined or described by those representations". The fragment is resolved by the client alone and never reaches the server. `#link=self:blog` uses it in that sense: the URI before `#` is requested, then the resource client follows the `blog` link that the representation declares. This use has precedents: hash URIs such as `about#alice` in W3C [Cool URIs for the Semantic Web](https://www.w3.org/TR/cooluris/#hashuri) name a thing the document describes, and [RFC 5147](https://www.rfc-editor.org/rfc/rfc5147) defines a `name=value` fragment, `#line=10,20`, for plain text.

The console takes the same URI (BEAR.Package 1.27+); quote it so the shell passes `?` and `#` through unchanged:

```bash
php bin/app.php get '/order?id=1#link=self:payment?card=1234'
```

A web request carries no fragment, so links are given only from code, attributes and the console.

An `#[Embed]` src takes the same fragment, so a resource can declare a linked embed instead of requesting it in its method:

```php?start_inline
#[Embed(rel: 'blog', src: 'app://self/user{?id}#link=self:blog')]
public function onGet(int $id): static
```

A `#[Link]` href declares no fragment; unlike an `#[Embed]` src, it cannot carry `#link=`. An href with `#...` or `{#var}` throws `LinkHrefException` where the link is read: HAL `_links`, OPTIONS, the `Link` header, and `linkSelf()`, `linkNew()`, `linkCrawl()` and `href()`. Remove the fragment from the href. A fragment that a variable expands to (`{+var}`) is dropped.

## crawl

Crawls are lists (arrays) of resources, and links can be traversed in sequence to compose complex resource graphs.
Just as a crawler crawls a web page, the resource client crawls hyperlinks and generates a source graph.

#### Crawl Example

Consider a resource graph with author, post, meta, tag, and tag/name associated with each.
Name this resource graph **post-tree** and specify a hyperreference **href** in the `#[Link]' attribute of each resource.



The first starting point, the author resource, has a hyperlink to the post resource. 1:n relationship.

```php
#[Link(crawl: "post-tree", rel: "post", href: "app://self/post?author_id={id}")]
public function onGet($id = null)
```

The post resource has hyperlinks to the meta and tag resources. 1:n relationship.

```php
#[Link(crawl: "post-tree", rel: "meta", href: "app://self/meta?post_id={id}")]
#[Link(crawl: "post-tree", rel: "tag", href: "app://self/tag?post_id={id}")]
public function onGet($author_id)
{
```

A tag resource is just an ID with a hyperlink to the corresponding tag/name resource. 1:1 relationship.

```php
#[Link(crawl:"post-tree", rel:"tag_name", href:"app://self/tag/name?tag_id={tag_id}")]
public function onGet($post_id)
```

Each is now connected. Request with a crawl name.

```php
$graph = $resource
  ->get
  ->uri('app://self/marshal/author')
  ->linkCrawl('post-tree')
  ->eager
  ->request();
```

When a resource client finds a crawl name specified in the #[Link] attribute, it creates a resource graph by connecting resources by their **rel** names.

```
var_export($graph->body);

array (
    0 =>
    array (
        'name' => 'Athos',
        'post' =>
        array (
            0 =>
            array (
                'author_id' => '1',
                'body' => 'Anna post #1',
                'meta' =>
                array (
                    0 =>
                    array (
                        'data' => 'meta 1',
                    ),
                ),
                'tag' =>
                array (
                    0 =>
                    array (
                        'tag_name' =>
                        array (
                            0 =>
                            array (
                                'name' => 'zim',
                            ),
                        ),
                    ),
 ...
```

## DataLoader <sup style="font-size:0.5em; color:#666; font-weight:normal;">Beta</sup>

> Available in `bear/resource:1.x-dev`

When crawling resources with links, each child resource triggers individual queries, causing the N+1 problem. DataLoader solves this by batching multiple resource requests into a single efficient query.

### The N+1 Problem

```text
Request: GET /author/1 with linkCrawl('post-tree')

[Query 1] SELECT * FROM author WHERE id = 1
  └─ Author has 3 posts

[Query 2] SELECT * FROM post WHERE author_id = 1
  └─ Returns 3 posts (id: 10, 11, 12)

[Query 3] SELECT * FROM meta WHERE post_id = 10  ← N+1 starts here
[Query 4] SELECT * FROM meta WHERE post_id = 11
[Query 5] SELECT * FROM meta WHERE post_id = 12

Total: 5 queries (grows with data size!)
```

### With DataLoader

```text
[Query 1] SELECT * FROM author WHERE id = 1
[Query 2] SELECT * FROM post WHERE author_id = 1
[Query 3] SELECT * FROM meta WHERE post_id IN (10, 11, 12)  ← Batched!

Total: 3 queries (constant regardless of data size)
```

### Usage

Add the `dataLoader` parameter to the `#[Link]` attribute:

```php
#[Link(crawl: 'post-tree', rel: 'meta', href: 'app://self/meta{?post_id}', dataLoader: MetaDataLoader::class)]
public function onGet($author_id)
{
```

### DataLoader Implementation

Implement `DataLoaderInterface` to batch queries:

```php
use Aura\Sql\ExtendedPdoInterface;
use BEAR\Resource\DataLoader\DataLoaderInterface;

class MetaDataLoader implements DataLoaderInterface
{
    public function __construct(
        private ExtendedPdoInterface $pdo
    ){}

    /**
     * @param list<array<string, mixed>> $queries
     * @return list<array<string, mixed>>
     */
    public function __invoke(array $queries): array
    {
        $postIds = array_column($queries, 'post_id');

        // Batch query: SELECT * FROM meta WHERE post_id IN (...)
        return $this->pdo->fetchAll(
            'SELECT * FROM meta WHERE post_id IN (:post_ids)',
            ['post_ids' => $postIds]
        );
    }
}
```

This example uses SQL directly for clarity, but [Ray.MediaQuery](database_media.html) can also be used for the implementation.

### Key Inference

The key for matching results is auto-inferred from the URI template:

| URI Template | Inferred Key |
|--------------|--------------|
| `{?post_id}` | `post_id` |
| `post_id={id}` | `post_id` |
| `{?post_id,locale}` | `post_id`, `locale` |

The returned rows must contain the key column(s) for proper distribution.

### Multiple Keys

For multiple key parameters, use all keys in your query:

```php
// URI template: app://self/translation{?post_id,locale}
// $queries: [['post_id' => '1', 'locale' => 'en'], ['post_id' => '1', 'locale' => 'ja']]

public function __invoke(array $queries): array
{
    // Build query using both keys
    $sql = "SELECT * FROM translation WHERE (post_id, locale) IN (...)";
    // ...
}
```
