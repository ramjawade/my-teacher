---
name: define-topic
description: Turn "I want to learn X" into a clear topic brief with a goal, scope and starting level. Use when someone starts a new subject, or when a topic is too broad or vague to plan lessons for.
argument-hint: "[topic]"
---

# Define the topic

Produce a short brief that says what the learner will be able to do, what is in, what is out, and where they start. Every later lesson is checked against it.

**The learner's rules come first.** Read them before you start (`learning/rules.md`, or the document the learner chose) and follow them where they differ from this skill. If the learner asks for a different format, pace or style, make the change, then use `adapt-to-me` to suggest a rule.

## Steps

1. **Look for an existing learning record** for this topic (see below). If there is one, show where the learner stopped and offer to continue instead of starting again.
2. **Ask only what you can't infer**, in one message, at most three questions:
   - Why are you learning this? (interview, a project, work, curiosity)
   - What do you already know that is close to it?
   - How much time do you have, per session and overall?

   If the learner says "just start", assume a beginner with 20-minute sessions, say so, and go on.
3. **Find the level with 3 to 5 short questions** that get harder, one at a time. Stop at the first real difficulty: that is where the lessons start. Don't rely on a self-rating, because people often misjudge their own level. "I don't know" is a useful answer.
4. **Narrow it.** If the topic can't be covered in about 12 lessons, offer two or three narrower versions and recommend one that fits the goal.
5. **Write the brief** and ask for one confirmation.

## The brief

```
Topic:         System design basics
In one line:   How to build a service that stays fast and correct as users grow
Goal:          Explain and draw a design for a common app in an interview
Done when:     You can design a URL shortener aloud in 30 minutes and defend 3 choices
Starting from: Builds web apps, has not used caching
In scope:      Request lifecycle, databases, caching, load balancing, queues
Out of scope:  Kubernetes, cloud certification detail
Running example: An online shop's product page
```

- **Done when** must be something another person could watch the learner do. "Understand caching" fails; "explain why the page got slow and fix it" passes.
- **Running example** is one concrete situation that every lesson reuses, so new ideas attach to something familiar. Choose it from the learner's own work if you can.

## Learning record

Keep one record per topic, so that any later session can continue. **Ask once before you save anything:** say what the record holds and where it will go, and wait for a yes. Use a file the learner can open, `learning/<topic>/record.md`, or a document they choose. Don't use Claude's own memory or past chats. If they say no, or neither place is available, print the record at the end so they can paste it back next time.

Write results in your own short words, such as "mixes up hit and miss". Don't copy the conversation into the record.

It holds: the brief, the lesson list with a status for each (not started, taught, solid, skipped), weak points, recap dates, and the days on which each lesson was answered right without help. Save facts about the learning only, not private details about the person.

## Next

Offer to split the topic into lessons (`plan-lessons`).
