---
layout: docs-en
title: Agent Coding
category: Manual
permalink: /manuals/1.0/en/agent-coding.html
---

# Agent Coding <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

You hand your user stories to a coding agent, and it builds a BEAR.Sunday application. The agent follows the ten steps of the procedure in [BEAR.Kata](https://github.com/bearsunday/BEAR.Kata). BEAR.Kata calls this way of working **story-driven**.

The agent asks you no technical questions. It decides the URLs and the tables, and reports what it decided in plain words, such as "Two lists cannot have the same name." You approve the stories and the screenshots of the screens filled with example data.

## Flow

```mermaid
---
config:
  flowchart:
    nodeSpacing: 20
    rankSpacing: 32
    wrappingWidth: 400
---
flowchart TD
  U(["Your stories"]) --> A

  subgraph A["Stories"]
    direction LR
    S1["1 Proofread<br/>stories.md"] --> OK1(("Approve"))
  end

  subgraph B["Design"]
    direction LR
    S2["2 Flows<br/>tags.html"] --> S3["3 ALPS and Kata<br/>alps.json / kata.md"] --> S4["4 Wireframes<br/>mock/"]
    S4 -.-> S3
  end

  subgraph C["Shape of the data"]
    direction LR
    S5["5 Fake data<br/>var/fake/"] --> OK2(("Approve")) --> S6["6 JSON Schema<br/>var/json_schema/"] --> S7["7 Query interfaces<br/>src/Query/"]
  end

  subgraph D["Tests and implementation"]
    direction LR
    S8["8 Story tests<br/>Stories.php / golden"] --> S9["9 SQL and real DB<br/>var/db/sql/"] --> S10["10 HTML pages<br/>src/Resource/Page/ / templates/"]
  end

  A --> B --> C --> D --> APP(["Working application and Story Docs"])
  D -. "response shape" .-> C
  D -. "left undecided" .-> B
  D -. "a rule changes" .-> A

  classDef approve fill:#fff3cd,stroke:#d39e00,stroke-width:2px,color:#333
  class OK1,OK2 approve
```

Solid lines go forward and dashed lines go back. The yellow circles are where the agent waits for your approval. The second line of each step is the file that step leaves.

At the second approval, you look at the wireframes filled with the Fake data. The agent writes the application code only after this approval.

When a later step finds something left undecided, the agent goes back and fixes the earlier artifact. When a rule the user can see is missing, it goes back to the stories, adds the rule, implements it, and tells you in its final report. Of the gaps found this way, it stops and waits for your approval only when the answers about who uses the application or about login have to change.

## What You Keep

You keep more than code. Everything below except Story Docs goes into the same repository as the application.

- **Stories** — the approved stories, their rules, and what is out of scope (`stories.md`)
- **Design documents** — the purpose of each flow (`tags.html`), the vocabulary of screens and transitions (`alps.json`), the Kata chosen and the decisions made (`kata.md`), and the approved screenshots of the screens (`mock/approved/`)
- **Shape of the data** — Fake data, JSON Schema, query interfaces (`src/Query/`), and SQL with migrations
- **Tests** — a test for each story (`tests/Story/Stories.php`), and the approved record of its run (golden)
- **Code** — resources and templates
- **Generated documents** — a page for each story (Story Docs). A story that is also followed through HTML gets screenshots of its screens. Not committed; a command generates them again

The [Artifacts](agent-coding-artifacts.html) page shows what each of these looks like, with files from the ToDo application.

A change to the application also starts from the stories. Ask the agent for a change, and it edits `stories.md`, asks for your approval, and then updates the artifacts below it in order.

## Fake Data Comes First

The agent makes the Fake data before any SQL or database. It writes a script that always produces the same representative data, and outputs it as JSON in `var/fake/`. The field names are the names decided in ALPS. The data includes rows that show the edges of the rules: enough rows to page through, an empty list, and a list where everything is done. The JSON Schema for each screen's response is generated from this data, and the story tests run on it first.

This JSON is the common language between the agent and the developers, and among the developers. At the second approval, the user sees the screens filled with this data. Developers should read the Fake data in the repository or in the review diff and check that the field names and values match the rules of the stories. `var/fake/` is committed, so a change to it shows up in the review diff.

## What the Tests Check

A story test starts from a URI and moves on by following the links the application returns (hypermedia). When a screen or the API has no link to follow, the test fails. When a test that also runs through HTML passes, you know the story can be walked through with the links and forms of the pages. A test that follows a link no page offers runs on the API only.

The same tests run on three bases.

| Base | How it runs | What it checks |
|---|---|---|
| Fake data | Calls the PHP resources directly | The final status code and page, values in the response, and the golden |
| Real SQLite | Calls the same resources with a real database | The same, and that the golden matches the one from Fake data |
| HTML | Starts an HTTP server and follows the links and forms of the pages | The final status code and page |

The golden is the approved record of a story test run. The record is text in tree form, listing the links followed, the requests sent, and the status codes that came back. Reading the golden tells you which links the story followed, what it sent, and what came back, without tracing the code.

When the tree changes, the test fails. The new tree does not become the golden until the agent or a developer reads it and approves it with `story-accept`. The golden is committed.

The tests do not check how pages look. People check that with the approved screenshots of the screens and the screenshots in Story Docs.

To write the tests by hand, see "Story Test" in [Test](test.html#story-test).

<aside markdown="1">

## How This Differs from Spec-Driven Development

In spec-driven development, a gap remains between the spec and the implementation.

However detailed the spec, implementing it takes interpretation. If the agent misreads the spec, it writes the code on that misreading, writes the tests on it, and the tests pass.

When the implementation changes, reading the spec does not tell you how the actual behavior changed either. You have to read the code or run the application.

Story-driven development closes this gap from both sides.

### From Stories to Implementation

The user's goals are made concrete step by step: states and transitions (ALPS), concrete data (Fake data), the shape of the data (JSON Schema), and query interfaces. As the steps go on, rules written in words become constraints a machine can check. "No two lists can have the same name" becomes a unique index and a 409. The agent makes them concrete; the user approves only the stories and the screens.

The stories become tests that follow the links the application returns. Even when a feature is built, its test fails if the application returns no link to it.

### From Implementation to Stories

Running a story test records the links followed, the requests sent, and the status codes that came back. Story Docs are generated from the approved record (the golden). Users can check how the stories they wrote were carried out, together with screenshots of the screens. If the agent misread something, this is where the user sees it.

### Three Diffs

A change to the application produces three diffs.

| Diff | What it tells you |
|---|---|
| Stories (`stories.md`) | What the change meant to do |
| Code | How the implementation changed |
| Run record (golden) | How the links followed, the requests sent, and the status codes returned changed |

The golden holds no class names and no SQL. However much the implementation is rewritten, the golden shows no diff as long as the links followed, the requests sent, and the status codes stay the same. This is also why Fake data and real SQLite give the same golden. Conversely, even a small code change shows up in the golden when it changes the links followed, the requests sent, or the status codes. Values in the response and how pages look are not in the golden; the test checks and the screenshots cover them.

Changes in intent, implementation, and behavior can each be reviewed on their own.

</aside>

## Writing Stories

Write each story as one sentence in everyday words: "As (who), I want to (what), to (why)."

- Put one want in each story.
- If you know a rule, add it below the story (for example: two lists cannot have the same name).
- Leave out screen layouts and technical words. Write only what you want to get.

If a reason or a rule is missing, the agent fills it in, writes it to `stories.md`, and tells you what it added. The agent asks you only about who uses the application and about login. For a proofread example, see the [stories.md](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/stories.md) of the ToDo application (in Japanese).

## Getting Started

Open a coding agent in an empty directory, and give it the following text followed by your stories.

```text
Build a BEAR.Sunday application from the stories below,
following https://github.com/bearsunday/BEAR.Kata/blob/1.x/docs/ja/story-driven.md

---

# ToDo

I do not want to forget what I have to do.

- As a user, I want to sort my tasks into lists, to keep work and private tasks apart.
- As a user, I want to give a todo a due date and a priority, to start it in time.
- As a user, I want to mark a todo as done, to see how far I have come.
```

The application is built in the directory where you opened the agent. The agent clones BEAR.Kata and installs the tools. The tutorial and the procedure are written in Japanese; the agent reads them as they are. These are the tools it uses:

- PHP 8.5 or later, and Composer
- [asd](https://github.com/alps-asd/app-state-diagram) 2.4.0 and `jq`
- Headless Chrome (only for screenshots)

After that, you do three things:

1. Answer the questions about who uses the application and whether it needs login.
2. Read `stories.md` and approve it.
3. Look at the screenshots of the screens filled with example data, and approve them.

This start from an empty directory has not been tried end to end yet. If the agent gets stuck while cloning or installing, see the [prerequisites of the tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md#前提).

## Details

Both documents are in Japanese.

- [Story-driven tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md) — builds the ToDo application in ten chapters. Steps 1 to 10 of the diagram correspond to the chapters.
- [Procedure for agents](https://github.com/bearsunday/BEAR.Kata/blob/1.x/docs/ja/story-driven.md) — the steps the agent follows, and the list of artifacts.
