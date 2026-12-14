---
layout: docs-en
title: Test
category: Manual
permalink: /manuals/1.0/en/test.html
---

# Test

Proper testing makes software better with continuity. A clean application of BEAR.Sunday is test friendly, with all dependencies injected and crosscutting interests provided in the AOP.

## Run test

Run `vendor/bin/phpunit` or `composer test`.　Other commands are as follows.

```
composer test    // phpunit test
composer tests   // test + sa + cs
composer coverage // test coverage
composer pcov    // test coverage (pcov)
composer sa      // static analysis
composer cs      // coding standards check
composer cs-fix  // coding standards fix
```

## Resource test

**Everything is a resource** - BEAR.Sunday application can be tested with resoure access.

This is a test that tests that `201 (Created)` will be returned by POSTing `['title' => 'test']` to URI `page://self/todo` of `Myvendor\MyProject` application in `html-app` context.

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

## Test Double

A Test Double is a substitute that replaces a component on which the software test object depends. Test doubles can have the following patterns

* Stub (provides "indirect input" to the test target)
* Mock ( validate "indirect output" from the test target inside a test double)
* Spy (records "indirect output" from the target to be tested)
* Fake (simpler implementation that works closer to the actual object)
* _Dummy_ (necessary to generate the test target but no call is made)

A stub is a test double whose output the system under test ([SUT](https://en.wikipedia.org/wiki/System_under_test)) uses. For example, a test double with a method that always returns `true` is a stub.

A mock verifies the indirect output from the SUT to the test double inside the test double itself, rather than in the test code. A spy also verifies the SUT's indirect output, but records it so the test code can read and assert on it.

### Test Double Binding

There are two ways to change bindings for a test. One is to change bindings across all tests in a context module, and the other is to change a binding temporarily for one specific purpose within a single test.

#### Context Module

Create a ``TestModule`` to make the `test` context available in bootstrap.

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

Injector with test context.

```php
$injector = Injector::getInstance('test-hal-app', $module);
```

## Temporary Binding Changes

To change a binding temporarily for a single test, specify the binding to override with `Injector::getOverrideInstance`.

### Stub and Fake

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

### Mock

Assertions are performed inside the test double.

```php
public function testBindMock(): void
{
    $mock = $this->createMock(FooInterface::class);
    // expect that update() will be called once and the parameter will be the string 'something'.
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
    // The SUT (FooService) calls FooInterface::update('something') from execute()
    $injector->getInstance(FooService::class)->execute();
}
```
### Spy

Install a `SpyModule` by specifying the interface or class name of the spy target. [^spy-module] After running the SUT containing the spy target, verify the number of calls and the value of the calls in the spy log.

[^spy-module]: [ray/test-double](https://github.com/ray-di/Ray.TestDouble) must be installed to use SpyModule.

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
    // Spy logs of FooInterface objects are logged, whether directly or indirectly.
    $resource->get('/');
    // Retrieve the spy log
    $spyLog = $injector->getInstance(\Ray\TestDouble\LoggerInterface::class);
    // @var array<int, Log> $addLog
    $addLog = $spyLog->getLogs(FooInterface::class, 'add');
    $this->assertSame(1, count($addLog), 'Should have received once');
    // Argument validation from SUT
    $this->assertSame([1, 2], $addLog[0]->arguments);
    $this->assertSame(1, $addLog[0]->namedArguments['a']);
}
```

### Dummy

Use [Null Binding](https://ray-di.github.io/manuals/1.0/ja/null_object_binding.html) to bind a null object to an interface.

## Hypermedia Test

Resource testing is an input/output test for each endpoint. Hypermedia tests, on the other hand, test the workflow behavior of how the endpoints are connected.

Workflow tests are inherited from HTTP tests and are tested at both the PHP and HTTP levels in a single code. HTTP testing is done with `curl` and the request/response is logged in a log file.

### Story Test {#story-test}

Story tests in [BEAR.DevTools](https://github.com/bearsunday/BEAR.DevTools) 1.8 and later write a workflow as one URI. The `#link=type:rel?query` fragment of the URI lists the links declared with `#[Link]` in the order to follow them ([Links in the URI](resource_link.html#links-in-the-uri)), and the test checks the status code, path and body of the page it ends on.

Stories are rows of plain arrays in a data provider, `tests/Story/Stories.php`.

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
                'description' => 'Starts at the index page and follows its goIndex link.',
                'flow' => 'flow-greeting',
                'notes' => ['role' => 'Guest'],
            ],
        ];
    }
}
```

`description`, `flow` and `notes` are optional. The test does not check them; `vendor/bin/story-docs`, described below, puts them on the story page. `flow` names the user story the row walks, by the `flow-*` tag given to it in the ALPS profile. `notes` holds one-line Markdown for the reader of the page, such as the role or a help page.

A test extends `AbstractStoryTest` and checks each row with `assertStory()`. It takes `description`, `flow` and `notes`, which it does not check, as `mixed ...$meta` and discards them (PHPUnit 11.5 and later).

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

#### Comparing with the Golden File

`StoryResource` runs the application in the PHPUnit process and records the resource requests of the story and their responses as one tree (the Semantic Log). After checking the end page, `assertStory()` compares this tree with the approved tree in `tests/Story/golden/` (the golden file). The golden file of the row above is `index-follows-goindex-link.stree.txt`, named after the row key (the story name).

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

The second `resource_request` is the target of the `goIndex` link. Even when the end page is the same, the test fails if a resource called on the way, a value sent or a status code returned changes. Values that change on every run, such as `durationMs`, and the project path are masked in the tree.

Tests never modify golden files. A new row has no golden file, so its first run fails. The same happens when the tree changes: the test writes the new tree to `var/tmp/story-received/` and fails.

```bash
vendor/bin/phpunit tests/Story
cat var/tmp/story-received/index-follows-goindex-link.stree.txt
vendor/bin/story-accept
```

Read the written tree. If the steps are what you intended, move it to `tests/Story/golden/` with `vendor/bin/story-accept` and commit the golden file. If the change is unintended, fix the code instead of accepting it.

#### Running over HTTP

When `newResource()` returns `HttpResource::create()`, the same rows run as HTTP requests to a built-in server. This checks that the same path can be followed over real HTTP, including the router and redirects. The tree is not compared with a golden file. Instead, pass the path `storyLog()` returns, and each story gets a log file with the `curl` command of every step and the raw response, including the headers and `Set-Cookie` (in the example below, `tests/Http/log/http/index-follows-goindex-link.log`).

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

The entry point passed to `HttpResource::create()` (`tests/Http/index.php` in the example above) is a file that boots the application in a context, like `public/index.php`.

```php
<?php
use MyVendor\MyProject\Bootstrap;

require dirname(__DIR__, 2) . '/vendor/autoload.php';
exit((new Bootstrap())('hal-app', $GLOBALS, $_SERVER));
```

With a context that returns HAL (`hal-app`), the test looks up the links named in `#link=` in `_links`.

Given an entry point that boots a context returning HTML, such as `html-app`, the test follows `<a>` with GET and `<form>` with POST, sending the hidden values (such as a CSRF token) and keeping the cookies. An HTML response has no array body, so a test over HTML extends `AbstractStoryTest` instead of `ResourceStoryTest` and calls `assertStory($uri, $code, $path)`. See [Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing#running-stories-over-html) for an example.

#### Story Docs

After the story tests have run, `vendor/bin/story-docs` generates Markdown Story Docs from the stories, the golden files and the HTTP logs: an `index.md` and a page per story in `docs/stories/`. See [Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing) for details, including the parameters to declare on PHPUnit 10.5.

For a working example, see the [Story Docs of BeMart](https://be-framework.github.io/BeMart/stories/), a shop application whose stories are written in Japanese.

To build an application starting from user stories, follow the [story-driven tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md) in BEAR.Kata (in Japanese). It builds a ToDo application in ten chapters, deriving the ALPS profile, the schemas and the resources from prose stories, and ends with story tests.

## For Better Tests

* Test the interface, not the implementation.
* Create a fake class rather than using a mocking library.
* Tests are a specification. Prioritize readability over ease of writing.

Reference

* [Stop mocking, start testing](https://nedbatchelder.com/blog/201206/tldw_stop_mocking_start_testing.html)
* [Mockists Are Dead](https://www.thoughtworks.com/insights/blog/mockists-are-dead-long-live-classicists)
