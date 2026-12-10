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

### Story Test

Story tests in [BEAR.DevTools](https://github.com/bearsunday/BEAR.DevTools) 1.8 and later write a workflow as one URI. The `#link=type:rel?query` fragment of the URI lists the links to follow in order, and the test checks the status code, path and body of the page it ends on.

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

The test does not check `description`, `flow` and `notes`; `vendor/bin/story-docs`, described below, puts them on the story page. `flow` is the user story the row walks (a `flow-*` tag of the ALPS profile), and `notes` holds one-line Markdown for the reader of the page, such as the role or a help page.

A test extends `AbstractStoryTest` and checks each row with `assertStory()`.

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

The same rows run three ways:

* `StoryResource` runs the application in process and compares the Semantic Log of the steps with an approved golden file (`tests/Story/golden/*.stree.txt`). On a difference the test writes the new tree to `var/tmp/story-received/` and fails; review it and promote it with `vendor/bin/story-accept`.
* When `newResource()` returns `HttpResource::create()`, the test sends HTTP requests to a built-in server and follows the HAL `_links`. The `curl` command and the response of each step can be logged to a file per story.
* Given an entry point that returns HTML, `HttpResource::create()` follows the `<a>` and `<form>` of each page.

`vendor/bin/story-docs` generates Markdown Story Docs from the stories, the golden files and the HTTP logs. See [Story Testing](https://bearsunday.github.io/BEAR.DevTools/story-testing) for details, including the parameters to declare on PHPUnit 10.5.

## For Better Tests

* Test the interface, not the implementation.
* Create a fake class rather than using a mocking library.
* Tests are a specification. Prioritize readability over ease of writing.

Reference

* [Stop mocking, start testing](https://nedbatchelder.com/blog/201206/tldw_stop_mocking_start_testing.html)
* [Mockists Are Dead](https://www.thoughtworks.com/insights/blog/mockists-are-dead-long-live-classicists)
