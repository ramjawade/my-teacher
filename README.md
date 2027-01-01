![My Teacher: learn any topic, one short lesson at a time. A plugin for Claude.](assets/banner.png)

[![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-152f6e)](CHANGELOG.md) [![MIT license](https://img.shields.io/badge/license-MIT-152f6e)](LICENSE) ![7 skills](https://img.shields.io/badge/skills-7-ffc440)

**My Teacher** is a Claude plugin that teaches you any topic, from "I want to learn this" to being able to use it. It finds your level, plans short lessons, practises each idea with you, and brings ideas back later to check that you still know them.

[Install](#install) · [Your first lesson](#your-first-lesson) · [What it can do](#what-it-can-do) · [How it teaches](#how-it-teaches) · [Privacy](#privacy)

## Install

In Claude Code, run these two commands:

```
/plugin marketplace add ramjawade/my-teacher
/plugin install mteach@my-teacher
```

## Your first lesson

Say what you want to learn, in your own words. There are no commands to remember.

> **You:** I want to learn system design

My Teacher asks about your goal and level, plans the lessons, and starts teaching. Part of a lesson on caching looks like this:

> **The problem:** a shop's product page is slow, because every visit runs the same 400 ms database query.
>
> **Picture it:** a cache is milk in the fridge instead of a shop trip for every tea.
>
> **Worked example:** a saved copy takes 5 ms and a miss takes 405 ms. If 95% of visits find the saved copy, the average is (0.95 × 5) + (0.05 × 405) = **25 ms**.
>
> **Your turn:** at 90%, what is (0.90 × 5) + (0.10 × 405)?

Then it waits for your answer.

## What it can do

| Say this | Or type this | What you get |
|---|---|---|
| "I want to learn system design" | `/mteach:define-topic` | A clear goal, your starting level and one example used throughout |
| "Divide this into lessons" | `/mteach:plan-lessons` | Short lessons in the right order, grouped into chapters |
| "Next lesson" | `/mteach:teach-lesson` | A simple picture, a worked example, one to do together and one on your own |
| "Show me the big picture" | `/mteach:mental-map` | A drawing of how the ideas connect and which ones you know well |
| "Make study notes" | `/mteach:lesson-notes` | Only the important points, with a memory sheet |
| "Revise me" or "Test me" | `/mteach:recap` | A review first, then a test that finds and repairs the gaps |
| "Use more diagrams" | `/mteach:adapt-to-me` | Rules about how you like to learn, which the other skills follow |

You can add your topic after a command, for example `/mteach:define-topic system design`. The `/mteach:` part is needed, because it tells Claude which plugin to use.

## How it teaches

```mermaid
flowchart LR
    A[Define the topic] --> B[Plan lessons]
    B --> C[Teach a lesson]
    C -->|next lesson| C
    C --> D[Revise, then test]
    D -->|repair the gaps| C
    E[Adapts to you] -.-> C
```

- **One idea per lesson.** Each lesson ends with a question and waits for your answer.
- **Practice before testing.** You finish an example with help before you try one alone.
- **"Solid" means you remembered it.** A lesson counts as solid only after right answers without help on two different days.
- **You stay in charge.** You can skip, stop, switch topic or change the style at any time.

## Privacy

My Teacher contains only written instructions. It runs no programs of its own, connects to no outside service, and sends nothing to its author.

To continue where you stopped, My Teacher can keep two things:

- **A learning record:** your goal, lessons, results and weak points.
- **Your learning rules:** how you like to be taught, such as "use more diagrams". They apply only to lessons with this plugin.

Claude asks before it saves them. They go in a `learning/` folder or a document you choose, where you can read, change or delete them at any time. They stay until you delete them. My Teacher doesn't use Claude's memory or your past chats, and doesn't copy your conversation. If you say no, Claude shows you the record so you can keep it yourself.

Claude may use its own web search to check facts for a lesson.

## Good to know

- Claude can make mistakes. For medical, legal, financial or safety topics, check what you learn with a trusted source.
- **A command isn't found?** Type it with `/mteach:` at the start, and check that the plugin is turned on.
- **It forgot where you stopped?** Open the same folder or document as last time, or paste your saved record.

## Help and contributing

Found a problem or have an idea? [Open an issue](https://github.com/ramjawade/my-teacher/issues). To change the plugin yourself, read [CONTRIBUTING.md](CONTRIBUTING.md). Past changes are in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
