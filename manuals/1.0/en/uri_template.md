---
layout: docs-en
title: URI Template
category: Manual
permalink: /manuals/1.0/en/uri_template.html
---

# URI Template

BEAR URI templates follow [RFC 6570](https://datatracker.ietf.org/doc/html/rfc6570). The `uri_template()` function replaces variables with values to build the URI.

```php
echo uri_template('app://self/tag{?id}', ['id' => 7]);
// app://self/tag?id=7
```

## Where they are used

| Where | Values for the variables |
|---|---|
| `href` of `#[Link]` | `$body` of the resource |
| `src` of `#[Embed]` | Arguments of the request method |
| Direct call of `uri_template()` | The array in the second argument |
| `template` of `#[Pager]` | The page number |
| URI of `#[DependsOn]`, `#[Purge]` and `#[Refresh]` | See [Cache](cache.html) |

## Notation

BEAR mostly uses `{x}` and `{?x}`. For a parameter that may be absent, use `{?x}`.

| Notation | Template | No value | x=7 |
|---|---|---|---|
| `{x}` | `tag?id={x}` | `tag?id=` | `tag?id=7` |
| `{+x}` | `/{+x}` | `/` | `/7` |
| `{?x}` | `tag{?x}` | `tag` | `tag?x=7` |
| `{&x}` | `tag?a=1{&x}` | `tag?a=1` | `tag?a=1&x=7` |
| `{/x}` | `tag{/x}` | `tag` | `tag/7` |
| `{.x}` | `tag{.x}` | `tag` | `tag.7` |
| `{;x}` | `tag{;x}` | `tag` | `tag;x=7` |
| `{#x}` | `tag{#x}` | `tag` | `tag#7` |

(`app://self/` is omitted.)

With no value (a missing key or `null`), `{x}` and `{+x}` become an empty string and the surrounding characters stay (`?id=`). Every other notation disappears together with its own character (`?`, `&`, `/`, `.`, `;`, `#`). An empty string counts as a value (`tag{?x}` with `x` as `''` gives `tag?x=`).

Variables separated by commas, as in `{?x,y}`, form a query from the ones that have values.

## Purge and Refresh without a value

From the next BEAR.QueryRepository release ([#363](https://github.com/bearsunday/BEAR.QueryRepository/pull/363)), a `#[Purge]` or `#[Refresh]` variable written as `{x}` or `{+x}` with no value in the body or the request throws `PurgeNotExpandable` after the write. Set the value in the body, or write `{?key}`, which disappears from the URI when it has no value.
