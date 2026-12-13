---
layout: docs-en
title: Agent Coding
category: Manual
permalink: /manuals/1.0/en/agent-coding.html
---

# Agent Coding <sup style="font-size:0.5em; color:#666; font-weight:normal;">Alpha</sup>

A coding agent turns the user stories a user writes into a BEAR.Sunday application. The agent follows the procedure in [BEAR.Kata](https://github.com/bearsunday/BEAR.Kata), and asks the user about the rules a story leaves out, or fills them in and says so. The user approves two things: the stories and the screens.

What you keep is more than code. Everything from the approved stories to the design, the shape of the data and the tests stays in the repository with the code. To change the application, you start by changing the stories.

## Flow

```mermaid
flowchart TD
  S[Stories] --> Q[Ask about or fill in missing rules]
  Q --> A1{Approve the stories}
  A1 --> P[ALPS and screen sketches]
  P --> A2{Approve the screens}
  A2 --> I[Implement with the Kata]
  I --> T[Story tests]
  T --> App[Working application]
```

The diamonds are where the user approves.

## What You Keep

| Kind | Contents |
|---|---|
| Approved | The stories and rules (`stories.md`), and the screen sketches (`mock/approved/`) |
| Design | The vocabulary of screens and transitions (`alps.json`), and the Kata used for each transition (`kata.md`) |
| Shape of the data | SQL and migrations, and the JSON Schema of responses and input |
| Tests | A test for each story, and a record of the links it followed |
| Code | Resources and templates that follow the Kata |

The Kata procedure lists every artifact in the table "[成果物が生成か手書きか](https://github.com/bearsunday/BEAR.Kata/blob/1.x/docs/ja/story-driven.md#成果物が生成か手書きか)" (in Japanese).

## Getting Started

The tutorial and the procedure are in Japanese; the agent reads them as they are.

1. Install the tools listed in the [prerequisites of the tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md#前提).
2. Clone BEAR.Kata.

    ```bash
    git clone https://github.com/bearsunday/BEAR.Kata.git
    cd BEAR.Kata
    ```

3. Open a coding agent in that directory, and give it the following sentence followed by your stories.

    ````text
    Build a BEAR.Sunday application from the user stories below.
    The way to build it is in examples/apps/todo/tutorial/README.md.

    ```
    # Application name

    What the problem is.

    - As a ..., I want to ...
    - As a ..., I want to ...
    ```
    ````

The [story-driven tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md) describes each step in detail.
