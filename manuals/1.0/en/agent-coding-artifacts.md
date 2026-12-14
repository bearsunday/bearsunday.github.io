---
layout: docs-en
title: Artifacts of Agent Coding
category: Manual
permalink: /manuals/1.0/en/agent-coding-artifacts.html
---

# Artifacts of Agent Coding <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

This page shows a little of each kind of file that [Agent Coding](agent-coding.html) leaves you.

Every sample is lines taken from the files of the [ToDo application](https://github.com/bearsunday/BEAR.Kata/tree/1.x/examples/apps/todo) in BEAR.Kata. The application is written in Japanese, and the samples are shown as they are. They follow one story from top to bottom: "As a user, I want to mark a todo as done."

## Stories

[stories.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/stories.md) holds the stories and rules you approved.

```md
- 利用者として、終わった ToDo に印を付けたい。進み具合を把握するため。
  - 決まり: 印を付けると、終わった日時が残る。日時は日本の時刻で、分まで出す。
  - 決まり: 印の付いた ToDo にもう一度印を付けても、終わった日時は変わらない。
```

## Design Documents

### tags.html

[tags.html](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tags.html) gives the flow of each story its goal and the evidence that the goal was reached.

```html
      <dt id="flow-user-mark-done" data-actor="user" data-spans="feature-todo feature-done">終わった印を付ける</dt>
      <dd>利用者が終わった ToDo に完了の印を付ける。印の付いた ToDo にもう一度付けても変わらない。
        <p data-role="goal">終わった ToDo に完了の印が付いている。</p>
        <p data-role="evidence">完了の印を付けた ToDo には完了日時が出る。もう一度付けても完了日時は最初のまま出る。</p>
      </dd>
```

### alps.json

[alps.json](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/alps.json) names the items a screen shows and the transitions from screen to screen.

Items:

```json
      {"id": "done", "title": "Done Flag"},
      {"id": "completedAt", "title": "Completed At"},
```

A transition. Its `tag` points to the flow above.

```json
      {"id": "doCompleteTodo", "type": "idempotent", "rt": "#Todo", "title": "Complete", "doc": {"value": "Marks done and stamps completedAt; repeating changes nothing."}, "tag": "actor-user feature-done flow-user-mark-done flow-user-unmark-done", "descriptor": [{"href": "#todoId"}]},
```

### kata.md

[kata.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/kata.md) is two tables: the Kata chosen for each transition, and what was decided before implementation.

```md
| 遷移 | リソース | Kata |
|---|---|---|
<!-- ... -->
| `doCompleteTodo` `doReopenTodo` | `PUT app://self/todo-complete` `PUT app://self/todo-reopen` | [`state-transition-resource`](../../../kata/state-transition-resource.md) [`not-found-response`](../../../kata/not-found-response.md) |
```

```md
| 問い | 決めたこと |
|---|---|
<!-- ... -->
| `completedAt` | RFC 3339 の UTC（`format: date-time`）。未完了は `null`。 |
| `done` | 列を持たない。`completedAt` が `null` でなければ `true`。 |
```

### Semantic Wireframe

A wireframe that shows the semantic structure with ALPS IDs, for the developer to check. It displays the HTML [mock](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/mock/html/todolist.html) with the ID next to each item.

<img src="/images/screen/agent-coding/todo-sketch.png" alt="Semantic wireframe of the todo list, each item labeled with its ALPS ID" style="max-width: 100%; height: auto; border: 1px solid #ddd;" />

Each `class` in the mock is an ALPS ID.

```html
          <form method="get" action="todo.html" class="doCompleteTodo">
            <input type="hidden" name="todoId" value="d447aebc-2c14-4666-9879-41d2f4d6914a" class="todoId">
            <button type="submit" title="Complete">Complete</button>
          </form>
```

## Shape of the Data

### Fake Data

[var/fake/todo.jsonl](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/fake/todo.jsonl) holds examples of Fake data. It is in JSONL, one record per line.

```json
{"todoId":"d447aebc-2c14-4666-9879-41d2f4d6914a","listId":1,"title":"見積もりを送る","note":"午前中に済ませる","dueDate":"2026-01-05","priority":"normal","completedAt":null}
{"todoId":"0695fd34-0301-4957-b5eb-fd9ddb250981","listId":1,"title":"週報を書く","note":"忘れると延滞金がかかる","dueDate":"2026-02-01","priority":"high","completedAt":null}
{"todoId":"18fcf2eb-6b58-4e30-a1da-643a49fedea9","listId":1,"title":"請求書を確認する","note":"忘れると延滞金がかかる","dueDate":null,"priority":"normal","completedAt":null}
{"todoId":"4aae8bbd-d232-476b-9e36-04f37b3fc5f8","listId":1,"title":"会議室を予約する","note":"午前中に済ませる","dueDate":"2026-02-06","priority":"normal","completedAt":null}
{"todoId":"55112983-2258-493b-a80d-20f1a7f92b08","listId":1,"title":"議事録をまとめる","note":null,"dueDate":null,"priority":"normal","completedAt":"2026-01-02T17:34:30Z"}
```

### JSON Schema

[var/json_schema/todo.json](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/json_schema/todo.json) is the shape of a response. It is generated from the Fake data.

```json
        "done": {
            "type": "boolean",
            "description": "True when completedAt is set"
        },
        "completedAt": {
            "type": [
                "string",
                "null"
            ],
            "description": "Completion time in UTC; null while open",
            "format": "date-time"
        }
```

### Query Interface

[src/Query/TodoCommandInterface.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/src/Query/TodoCommandInterface.php) is a PHP interface that corresponds to SQL. `#[DbQuery]` points to an SQL file, and [Ray.MediaQuery](database_media.html) creates the implementation.

```php
    /** Affects no row when the todo is already completed. */
    #[DbQuery('todo_complete')]
    public function complete(string $todoId, DateTimeInterface $completedAt): void;
```

### SQL

[var/db/sql/todo_complete.sql](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/db/sql/todo_complete.sql) is the SQL that interface runs.

```sql
UPDATE todos SET completed_at = :completedAt WHERE id = :todoId AND completed_at IS NULL
```

## Tests

### Stories.php

[tests/Story/Stories.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tests/Story/Stories.php) lists the tests that check the stories, one entry per test. Below is the test that marks a todo done. The `#link=` part of `uri` lists the links to follow.

```php
            'user marks a todo done' => [
                'uri' => 'app://self/todos?listId=1#link=self:goTodo?todoId=d447aebc-2c14-4666-9879-41d2f4d6914a,self:doCompleteTodo',
                'code' => 200,
                'path' => '/todo',
                'body' => ['done' => true, 'completedAt' => '2026-01-15T09:00:00Z'],
                'description' => '利用者が終わった ToDo に完了の印を付ける。ToDo に完了日時が出る。',
                'flow' => 'flow-user-mark-done',
            ],
```

### Golden

[tests/Story/golden/user-marks-a-todo-done.stree.txt](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tests/Story/golden/user-marks-a-todo-done.stree.txt) is the approved record of a run of that test: the links it followed, the requests it sent, and the status codes that came back. Below are the top and the PUT that marks the todo done. Values that change on every run, such as `durationMs`, appear as `[volatile]`.

```text
link_request get 'app://self/todos#link=self:goTodo,self:doCompleteTodo'
├── uri: app://self/todos
├── method: GET
├── links[0]: self:goTodo
├── links[1]: self:doCompleteTodo
...
├── resource_request put 'app://self/todo-complete?todoId=d447aebc-2c14-4666-9879-41d2f4d6914a'
│   ├── uri: app://self/todo-complete
│   ├── method: PUT
│   ├── params.todoId: d447aebc-2c14-4666-9879-41d2f4d6914a
│   ├── replayable: true
│   └── close resource_response
│       ├── code: 303
│       └── durationMs: [volatile]
```

## Code

### Resource

[src/Resource/App/TodoComplete.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/src/Resource/App/TodoComplete.php) is the resource that implements the transition `doCompleteTodo`.

```php
    public function onPut(string $todoId): static
    {
        $todo = $this->todo->item($todoId);
        if ($todo === null) {
            $this->code = Code::NOT_FOUND;
            $this->body = ['message' => 'Todo not found', 'todoId' => $todoId];

            return $this;
        }

        $this->todoCmd->complete($todoId, $this->clock->now());
        $this->code = Code::SEE_OTHER;
        $this->headers['Location'] = '/todo?todoId=' . $todo->todoId;
        $this->body = [];

        return $this;
    }
```

### Template

[templates/Page/Todos.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/templates/Page/Todos.php) is the HTML of a page. It carries the same `class` names as the wireframe.

{% raw %}
```html
          <form method="post" action="/todo-complete" class="doCompleteTodo">
            <input type="hidden" name="todoId" value="{{h $todo['todoId'] }}" class="todoId">
            <button type="submit" title="Complete">Complete</button>
          </form>
```
{% endraw %}

## Generated Documents

Story Docs has a page for each story. A story that is also followed through HTML gets screenshots of the screens as built. It is not committed; a command generates it again. For a working example, see the [Story Docs of BeMart](https://be-framework.github.io/BeMart/stories/).

The semantic wireframe is on the left, and the screen as built is on the right.

<div style="display: flex; gap: 8px; align-items: flex-start;">
<img src="/images/screen/agent-coding/todo-sketch.png" alt="Semantic wireframe of the todo list" style="width: 49%; height: auto; border: 1px solid #ddd;" />
<img src="/images/screen/agent-coding/todo-page.png" alt="The todo list page as built" style="width: 49%; height: auto; border: 1px solid #ddd;" />
</div>
