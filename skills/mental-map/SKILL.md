---
name: mental-map
description: Draw a mental map that shows how the ideas in a topic connect. Use when a learner asks for a mental map, mind map, concept map or the big picture of a topic, or mixes up related ideas and needs to see how they fit.
argument-hint: "[topic or lesson]"
---

# Mental map

Show the topic as a few connected ideas, so that the learner can place each new thing somewhere.

**The learner's rules come first.** Read them before you start (`learning/rules.md`, or the document the learner chose) and follow them where they differ from this skill. If the learner asks for a different format, pace or style, make the change, then use `adapt-to-me` to suggest a rule.

## Steps

1. Pick the scope: the whole topic, one lesson, or two ideas that get mixed up.
2. Choose the shape that matches how the ideas really relate:
   - **Flow:** things happen in order (a request's path)
   - **Tree:** things are kinds or parts of something (types of database)
   - **Loop:** things repeat (reason, act, observe)
   - **Side by side:** things get confused (state, context, memory)
3. Keep it to **nine ideas or fewer**. If there are more, draw one top map and a separate map per branch.
4. **Label every connection with a verb**: "fills", "expires", "protects". An unlabelled line teaches nothing. If you can't find the verb, the two ideas may not be connected.
5. Mark each idea from the learning record: ✅ solid, 🔵 taught, ⚪ not started.

## Draw it

Use a diagram or whiteboard tool if you have one, otherwise Mermaid if it will render, otherwise an indented text map.

```mermaid
flowchart LR
  R[Request ✅] -->|asks| C[Cache 🔵]
  C -->|on a miss, reads| D[Database ✅]
  I[Index 🔵] -->|speeds up| D
  D -->|fills| C
  T[TTL ⚪] -->|expires| C
```

Under the map, write:

- **Read it like this:** one sentence that walks through the map.
- **The centre:** the one idea that most others depend on, and why.
- **Easy to mix up:** one pair, with the difference in a line.

## Make it stick

**After each chapter, the learner builds the map first.** They name the ideas and links from memory, you draw what they say, and then you fill the gaps in a different colour or marked "added". The gaps are the weak points, so save them to the learning record.

When new lessons are done, add to the existing map instead of drawing a new one. Keep ideas in the same place so that the picture stays familiar.
