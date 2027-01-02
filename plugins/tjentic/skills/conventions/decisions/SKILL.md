---
name: decisions
description: Use when designing or changing how TJentic works, acting on a review finding, brief or plan that would undo something already decided, asking Tommy to decide something, or writing down that he decided or said something.
metadata:
  covers-files: ["designs/**/*.md", "plugins/tjentic/skills/*/*/SKILL.md"]
  loads-on: {write: designs/export.md}
  not-on: {write: src/export.rs}
---

# Tommy's decisions

Owns where Tommy's decisions about TJentic are, what outranks what, and how a new one is recorded. `design:preflight` owns building to an accepted design.

- Before proposing, changing or asking how something in TJentic works, look for his decision on it: the skills of this plugin, the accepted requirements and designs in tjentic/tjentic's `designs/`, then the comments on the item and its pull requests. Build to his decision, citing a skill by name and anything else by its date and link, and ask him only what none of them settles.
- Where a skill and an accepted design disagree, ask him which holds before building on either.
- These skills take the place of a vision page, so write none for TJentic. tjentic/tjentic's `docs/` say how TJ works now and its plans what is done and next; neither decides anything.
- Keep to his decision when a review finding, a brief, a plan or your own judgement asks for something else, and answer with the decision. Changing it takes his yes first.
- A decision still holds when the page around it was dropped and the decision kept, and when nothing uses yet what it keeps.
- When you bring him a new decision beside one he has made, say first that the earlier one stands and what the new one adds.
- Record a decision in his own words with its date, apart from your reading of it. When the idea was an agent's, write that he accepted it.

```text
Finding: "Nothing reads the `needs` setting yet, so remove it."
The accepted design keeps it, so that a typo shows before the next step reads it.
Answer: "Kept: the accepted design decides it", with the link. Remove nothing.
```

## Check

Check that each choice about how TJentic works cites his decision or was asked because none covers it, that no finding, brief or plan undid one, and that each decision you recorded holds his words and date and says whose idea it was.
