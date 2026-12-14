---
layout: docs-ja
title: エージェントコーディングの成果物
category: Manual
permalink: /manuals/1.0/ja/agent-coding-artifacts.html
---

# エージェントコーディングの成果物 <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

[エージェントコーディング](agent-coding.html)で手元に残るファイルを、種類ごとに一部を抜き出して見ます。

サンプルはどれも、BEAR.Kata の [ToDo アプリ](https://github.com/bearsunday/BEAR.Kata/tree/1.x/examples/apps/todo)のファイルから抜いた行です。「終わった ToDo に印を付けたい」という 1 本のストーリーを、ストーリーからコードまで順に追います。

## ストーリー

[stories.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/stories.md) は、利用者が承認したストーリーと決まりを書いたファイルです。

```md
- 利用者として、終わった ToDo に印を付けたい。進み具合を把握するため。
  - 決まり: 印を付けると、終わった日時が残る。日時は日本の時刻で、分まで出す。
  - 決まり: 印の付いた ToDo にもう一度印を付けても、終わった日時は変わらない。
```

## 設計ドキュメント

### tags.html

[tags.html](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tags.html) には、ストーリーごとのフローと、その目的、目的を果たせたかの確かめ方を書きます。

```html
      <dt id="flow-user-mark-done" data-actor="user" data-spans="feature-todo feature-done">終わった印を付ける</dt>
      <dd>利用者が終わった ToDo に完了の印を付ける。印の付いた ToDo にもう一度付けても変わらない。
        <p data-role="goal">終わった ToDo に完了の印が付いている。</p>
        <p data-role="evidence">完了の印を付けた ToDo には完了日時が出る。もう一度付けても完了日時は最初のまま出る。</p>
      </dd>
```

### alps.json

[alps.json](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/alps.json) では、画面に出る項目と、画面から画面への遷移に名前を付けます。

項目の例です。

```json
      {"id": "done", "title": "Done Flag"},
      {"id": "completedAt", "title": "Completed At"},
```

遷移の例です。`tag` が上のフローを指します。

```json
      {"id": "doCompleteTodo", "type": "idempotent", "rt": "#Todo", "title": "Complete", "doc": {"value": "Marks done and stamps completedAt; repeating changes nothing."}, "tag": "actor-user feature-done flow-user-mark-done flow-user-unmark-done", "descriptor": [{"href": "#todoId"}]},
```

### kata.md

[kata.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/kata.md) は、遷移ごとに選んだ Kata と、実装の前に決めたことの表です。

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

### セマンティックワイヤーフレーム

セマンティックワイヤーフレームは、HTML の [mock](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/mock/html/todolist.html) に、項目ごとの ALPS の ID を添えて表示したものです。開発者が確認します。

<img src="/images/screen/agent-coding/todo-sketch.png" alt="ToDo 一覧のセマンティックワイヤーフレーム。項目ごとに ALPS の ID が付いている" style="max-width: 100%; height: auto; border: 1px solid #ddd;" />

mock の `class` が、ALPS の ID です。

```html
          <form method="get" action="todo.html" class="doCompleteTodo">
            <input type="hidden" name="todoId" value="d447aebc-2c14-4666-9879-41d2f4d6914a" class="todoId">
            <button type="submit" title="Complete">Complete</button>
          </form>
```

## データの形

### Fake データ

[var/fake/todo.jsonl](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/fake/todo.jsonl) は、ToDo の Fake データです。JSONL 形式で、1 行が 1 件です。下は先頭の 5 件です。

```json
{"todoId":"d447aebc-2c14-4666-9879-41d2f4d6914a","listId":1,"title":"見積もりを送る","note":"午前中に済ませる","dueDate":"2026-01-05","priority":"normal","completedAt":null}
{"todoId":"0695fd34-0301-4957-b5eb-fd9ddb250981","listId":1,"title":"週報を書く","note":"忘れると延滞金がかかる","dueDate":"2026-02-01","priority":"high","completedAt":null}
{"todoId":"18fcf2eb-6b58-4e30-a1da-643a49fedea9","listId":1,"title":"請求書を確認する","note":"忘れると延滞金がかかる","dueDate":null,"priority":"normal","completedAt":null}
{"todoId":"4aae8bbd-d232-476b-9e36-04f37b3fc5f8","listId":1,"title":"会議室を予約する","note":"午前中に済ませる","dueDate":"2026-02-06","priority":"normal","completedAt":null}
{"todoId":"55112983-2258-493b-a80d-20f1a7f92b08","listId":1,"title":"議事録をまとめる","note":null,"dueDate":null,"priority":"normal","completedAt":"2026-01-02T17:34:30Z"}
```

### JSON Schema

[var/json_schema/todo.json](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/json_schema/todo.json) は、応答の形を決める JSON Schema です。Fake データから作ります。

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

### クエリーインターフェイス

[src/Query/TodoCommandInterface.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/src/Query/TodoCommandInterface.php) は、SQL に対応する PHP のインターフェイスです。`#[DbQuery]` が SQL のファイルを指し、実装は [Ray.MediaQuery](database_media.html) が作ります。

```php
    /** Affects no row when the todo is already completed. */
    #[DbQuery('todo_complete')]
    public function complete(string $todoId, DateTimeInterface $completedAt): void;
```

### SQL

[var/db/sql/todo_complete.sql](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/var/db/sql/todo_complete.sql) は、上の `complete()` が実行する SQL です。

```sql
UPDATE todos SET completed_at = :completedAt WHERE id = :todoId AND completed_at IS NULL
```

## テスト

### Stories.php

[tests/Story/Stories.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tests/Story/Stories.php) には、ストーリーを確かめるテストが 1 件ずつ並びます。下は、印を付けるテストです。`uri` の `#link=` がたどるリンクです。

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

### golden

[tests/Story/golden/user-marks-a-todo-done.stree.txt](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tests/Story/golden/user-marks-a-todo-done.stree.txt) は、上のテストを実行した記録のうち、承認したものです。たどったリンク、送ったリクエスト、返った状態コードが並びます。下は、先頭の部分と、印を付ける PUT の部分です。`durationMs` のように実行のたびに変わる値は、`[volatile]` に置き換わります。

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

## コード

### リソース

[src/Resource/App/TodoComplete.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/src/Resource/App/TodoComplete.php) は、遷移 `doCompleteTodo` を実装するリソースです。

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

### テンプレート

[templates/Page/Todos.php](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/templates/Page/Todos.php) は、ページの HTML のテンプレートです。フォームには、ワイヤーフレームと同じ `class` を付けます。

{% raw %}
```html
          <form method="post" action="/todo-complete" class="doCompleteTodo">
            <input type="hidden" name="todoId" value="{{h $todo['todoId'] }}" class="todoId">
            <button type="submit" title="Complete">Complete</button>
          </form>
```
{% endraw %}

## 生成する文書

Story Docs は、ストーリーごとのページです。HTML のページでもテストしたストーリーには、できあがった画面のスクリーンショットが付きます。コミットせず、コマンドで作り直します。実例は [BeMart の Story Docs](https://be-framework.github.io/BeMart/stories/) で見られます。

左がセマンティックワイヤーフレーム、右ができあがった画面です。

<div style="display: flex; gap: 8px; align-items: flex-start;">
<img src="/images/screen/agent-coding/todo-sketch.png" alt="ToDo 一覧のセマンティックワイヤーフレーム" style="width: 49%; height: auto; border: 1px solid #ddd;" />
<img src="/images/screen/agent-coding/todo-page.png" alt="できあがった ToDo 一覧のページ" style="width: 49%; height: auto; border: 1px solid #ddd;" />
</div>
