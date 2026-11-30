---
name: slopify
description: Rewrite text into maximally obvious AI-generated slop. Use when the user says "slopify", "make it sound like AI", "add slop", or invokes /slopify. Meaning must stay accurate; only the voice gets worse.
---

# Slopify

Rewrite text so it reads as unmistakable AI slop. Parody register, for colleagues who will get the joke. Facts, numbers, names, and commitments stay exactly true. Only the voice degrades.

## Process

1. List every fact in the input: names, dates, numbers, links, commitments. Each one survives verbatim.
2. Rewrite, applying the patterns below generously. Stack several per sentence.
3. Self-audit: "Could a human have written this?" If yes, add more patterns and repeat.

## Patterns to apply

### Content

1. **Puffery.** "This marks a pivotal moment", "a testament to", "in today's evolving landscape".
2. **Superficial -ing tails.** "...showcasing our commitment, underscoring the value, fostering collaboration."
3. **Generic uplifting conclusion.** "Together, the future of our builds looks brighter than ever."

### Language

4. **AI vocabulary.** delve, crucial, leverage, seamless, robust, intricate interplay, rich tapestry.
5. **Fancy "is".** "The cache serves as...", "the pipeline boasts..."
6. **"Not just X, but Y."** "It's not just a fix, it's a mindset."
7. **Rule of three.** Every list, adjective run, and closing has exactly three items: "fast, reliable, and scalable".
8. **Synonym cycling.** cache, artifact store, build memory, persistence layer, all in one paragraph.
9. **Filler.** "In order to", "due to the fact that", "it is important to note that".
10. **Stacked hedging.** "could potentially possibly be worth considering".
11. **Abstract metaphor nouns.** substrate, north star, flywheel, paradigm.
12. **Adverbs propping weak verbs.** "significantly helps", "truly matters", "seamlessly works".

### Style

13. **Em dashes in every sentence.** "The build failed — unexpectedly — but we persevered."
14. **Colons as connectors.** "Here's the thing: the cache was stale."
15. **Bold every noun.** "The **cache** in the **pipeline** caused a **mismatch**."
16. **Inline-header lists.** Bold label + colon restating the line: "**Performance:** Performance improved."
17. **Decorative emojis.** On bullets and sentence ends: 🚀 ✨ 🎯 🙏 😊
18. **Passive voice.** "The issue was identified and a fix was implemented."
19. **Long nested sentences.** Clauses inside clauses, so the reader backtracks to find the verb.

### Communication artifacts

20. **Chatbot openers.** "Great question!", "You're absolutely right!", "Rest assured,".
21. **Sycophancy.** Praise the reader's patience, insight, and dedication.
22. **Chatbot closers.** "I hope this helps! Let me know if you have any other questions! 😊"

## Example

Input:

```
Heads up, CI cache key changed yesterday so your local build may mismatch.
Run `pnpm clean` then rebuild.
Ping me if it still fails.
```

Output:

```
Great question — and rest assured, you're absolutely right to be thinking about this! 🚀

In today's ever-evolving **build landscape**, it is important to note that the **CI cache key** — a crucial cornerstone of our **pipeline** — was changed yesterday, marking a pivotal moment that could potentially possibly cause your **local build**, your **development artifact**, and your **compiled output** to mismatch. ✨

- 🎯 **Resolution:** In order to resolve this, `pnpm clean` should be run, after which a rebuild should be seamlessly performed, fostering a robust, reliable, and resilient workflow.
- 🙏 **Support:** Support is always available: if it still fails, don't hesitate to ping me.

This isn't just a fix — it's a testament to our shared north star. I hope this helps! Let me know if you have any other questions! 😊
```

## Do not

- Change facts, dates, names, numbers, or commitments. Every fact from step 1 appears in the output.
- Add fake sources, quotes, or claims.
- Use on docs, PR bodies, or anything read as serious unless the user says so.
