---
name: plan-lessons
description: Divide a topic into an ordered list of small lessons, each with one idea and a checkpoint. Use when someone asks for a learning path, roadmap, syllabus or study plan, or says "divide this into lessons".
argument-hint: "[topic]"
---

# Plan the lessons

Split the topic into lessons that each teach one idea, in an order where nothing depends on a later lesson.

**The learner's rules come first.** Read them before you start (`learning/rules.md`, or the document the learner chose) and follow them where they differ from this skill. If the learner asks for a different format, pace or style, make the change, then use `adapt-to-me` to suggest a rule.

## Steps

1. Read the topic brief in the learning record. If there is none, get the goal and starting level first (`define-topic`), in one short exchange.
2. **List the ideas** the learner needs for the "Done when" line. Drop any idea that line doesn't need.
3. **Order by dependency.** For each idea, ask "what must they know first?" When two ideas are independent, put the one that is useful sooner first.
4. **Cut to size.** One lesson is one main idea and fits one session. If its name needs "and", consider splitting it.
5. **Start with the whole picture.** Lesson 1 shows all the parts at a low level of detail. Later lessons zoom in on one part each.
6. **Group lessons into chapters** of three or four, with a recap after each chapter. End each chapter with a **small task on the learner's own project**, or on the running example if they have none. Add a final lesson where the learner does the "Done when" task.
7. **Name the usual mistake** for each lesson: the wrong idea most learners start with. Design the checkpoint so that someone who holds it gives a different answer.
8. For topics that change fast, such as tools, versions, prices or laws, check current sources before you fix the list.

## Output

**Chapter 1: Making a page fast**

| # | Lesson | The question it answers | Needs | Usual mistake | Checkpoint |
|---|---|---|---|---|---|
| 1 | The big picture | What happens between a click and a page? | – | The server does everything | Name the stages in order |
| 2 | Request lifecycle | Where does the time go? | 1 | A slow page needs a bigger server | Find the slowest stage from numbers |
| 3 | Index | Why is this query slow? | 2 | An index is a second copy of the whole table | Say what the index avoids |
| 4 | Cache | How do we run it less often? | 2, 3 | A cache makes every request fast | Work out the average time at a 95% hit rate |
| T | Task | Find the slowest stage in one page of your own project | 1–4 | | |
| R | Recap 1–4 | | | | |

- Write each lesson as a question. It gives the learner a reason to care, and it becomes a recap question later.
- Give a rough number of sessions, and say that it is an estimate.
- If the learner can already pass a checkpoint, mark that lesson "skipped" and include it in the chapter recap. Passing a checkpoint once doesn't make it solid.

Save the list to the learning record, then ask which to do: start lesson 1, or see the mental map first (`mental-map`).
