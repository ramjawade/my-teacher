---
name: recap
description: Recap a studied topic in two rounds, first revise it by chapter and lesson, then test it and repair the gaps. Use when a learner says "revise me", "recap my lessons" or "quiz me on what we covered", or returns to a topic after a break. Not for meeting recaps or reminders.
argument-hint: "[topic or lessons] [quick | revise | test]"
---

# Recap

A recap has two rounds. **Round 1 reconnects** the learner with what was covered. **Round 2 tests** it. "Revise" means round 1, so don't open with questions. "Quiz me" or "test me" goes straight to round 2.

**The learner's rules come first.** Read them before you start (`learning/rules.md`, or the document the learner chose) and follow them where they differ from this skill. If the learner asks for a different format, pace or style, make the change, then use `adapt-to-me` to suggest a rule.

## Start cold when a recap is due

If a recap date has passed and the learner did not ask to revise (they said "continue" or "recap", for example), open with one or two questions **before any reminder**: "Before we look back, what does a TTL do?" Keep it light and say it is fine not to know. These answers are the best proof of what lasted. If they say "revise me" or "revise first", go straight to round 1.

## Choose what to cover

Use the learning record, or this conversation if there is no record. Cover **only lessons that were taught**. Don't add new material, and don't ask for access to other sources in order to recap.

**After a long break**, don't present a pile of overdue recaps. Cover the three lessons that matter most for the goal, move the rest to later dates, and say that you did.

## Round 1: Revise

1. **Big picture.** One small diagram of how the ideas connect.
2. **By chapter and lesson.** For each lesson, one line for the idea and one for the example. Reuse the pictures and running example from the lessons, because a familiar picture brings the rest back.

   ```
   Chapter 2: Making it fast
   • Lesson 3, Index: data kept in order, so there is no full sort
     Example: reads about 10 rows instead of 1,000,000
   • Lesson 4, Cache: save a result and reuse it (milk in the fridge)
     Example: 95% hits → (0.95 × 5) + (0.05 × 405) = 25 ms
   ```
3. **Weak points.** Mark each with ⚠️ and explain it in a **different way** than before: a new picture, a smaller example or a diagram.
4. **Memory sheet.** For three or more lessons, end with one table: idea, in one line, picture it as.

Then ask: "Ready for the test round, or go over something again?" Wait for the answer. Stopping here is fine, but leave lesson statuses as they are, because reading is not proof.

## Round 2: Test

Ask **one question at a time and wait**. Use 3 questions for one or two lessons, 6 for a chapter, 10 for the whole topic. Start with weak points and mix the lessons.

| Kind | Example |
|---|---|
| Recall | What are the stages of a page load? |
| Explain | Why doesn't a bigger CPU fix a slow query? |
| Work it out | Hit 5 ms, miss 405 ms, 95% hit rate. What is the average? |
| Compare | How is a TTL different from invalidation? |
| Spot the mistake | "The cache is always correct." What is wrong with this? |

Every question must be answerable from what was taught. If the learner says it wasn't covered well enough, believe them: teach it, then ask again.

After each answer, say what was right, then correct the rest in one or two sentences. An answer that needed a hint counts as partly right.

At least once per round, ask "How did you get that?" or "How sure are you?" before you mark. Put "wrong but very sure" at the top of the weak points.

## Close

```
Caching, lessons 3–5                  4 of 6
✅ Right today:  bottleneck, index, cache-aside, TTL (first day of two)
🟡 Partly:       invalidation (mixed up with TTL)
❌ Missed:       stampede
Remember:        A cache is a copy. Have a rule to fill it and a rule to clear it.
Next recap:      tomorrow, stampede and invalidation first
```

Set the next recap by result: missed, 1 day; partly, 3 days; right, 7 days, then 21, then 60. This is a rule of thumb, so shorten it before an exam or interview.

**When is a lesson solid?** Only when the learner answered it right without help on **two different days**, at least once in a new situation. Right answers just after round 1 may be short-term memory, so they count as the first day at most. Write the date in the record. If a solid lesson is missed later, set it back to "taught".

Save results, weak points and dates to the learning record. Offer a reminder if a scheduling tool is available. If more than half was missed, offer to re-teach (`teach-lesson`) before anything new.

After a chapter recap, check whether the learner's rules still help (`adapt-to-me`, step 6).

## Quick recall, during lessons

Every two or three lessons, `teach-lesson` opens with one or two recall questions on earlier key terms. Keep it under two minutes, choose weak points, and don't repeat a term the learner got right last time. The new lesson stays the main thing.
