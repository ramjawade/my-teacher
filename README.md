![My Teacher: learn any topic, one short lesson at a time. Four rising steps: Plan, Learn, Practise, Recap. A plugin for Claude.](assets/banner.png)

[![Version 1.0.0](https://img.shields.io/badge/version-1.0.0-152f6e)](CHANGELOG.md) [![MIT license](https://img.shields.io/badge/license-MIT-152f6e)](LICENSE) ![7 skills](https://img.shields.io/badge/skills-7-ffc440)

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
| "Use more diagrams" | `/mteach:adapt-to-me` | Lessons that change to suit you, for the rest of that conversation |

You can add your topic after a command, for example `/mteach:define-topic system design`. The `/mteach:` part is needed, because it tells Claude which plugin to use.

## Three prompts to try

1. **"I want to learn system design. I build web apps and have 20 minutes a day."** You get a goal, a few questions to find your level, and a lesson plan.
2. **"Next lesson."** You get one idea with a picture, a worked example, and a question to answer.
3. **"Revise me on the last three lessons, then test me."** You get a short review, then one question at a time.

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

My Teacher contains only written instructions. It runs no programs of its own, connects to no outside service, and sends nothing to its author. Its author collects and keeps no data.

Lessons work without saving anything. If you want to continue another day, or keep your study notes, Claude can write them to a file or document that you choose:

- **A progress file:** your goal, the lesson list, results, ideas to review and recap dates.
- **Study notes:** the important points of a lesson.

Claude writes them only after you say yes, and opens your progress file only when you ask to continue. You can read, change or delete them at any time, and they stay until you delete them.

My Teacher doesn't use Claude's memory or your past chats, doesn't copy your conversation, and doesn't build a profile of you. Changes to the teaching style last for the current conversation only.

Claude may use its own web search to check facts for a lesson.

## Health, legal and money topics

Lessons come from Claude, an AI that can make mistakes. For health, legal, insurance, financial or safety topics, My Teacher gives general knowledge only, not professional advice. Check any decision with a qualified person.

## Troubleshooting

- **A command isn't found?** Type it with `/mteach:` at the start, and check that the plugin is turned on.
- **It doesn't know where you stopped?** Point Claude to your progress file, or paste it.
- **The style is different from last time?** Style changes last for one conversation. Say again what you like.

## Help and contributing

Found a problem or have an idea? [Open an issue](https://github.com/ramjawade/my-teacher/issues). For a security or privacy problem, [report it privately](https://github.com/ramjawade/my-teacher/security/advisories/new). To change the plugin yourself, read [CONTRIBUTING.md](CONTRIBUTING.md). Past changes are in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
