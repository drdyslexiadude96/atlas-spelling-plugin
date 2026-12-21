---
name: misspelling-patterns
description: Diagnose students' misspellings and find patterns across a class. Use when a teacher shares one or more misspelled words, a spelling test's errors, or asks what a student's mistakes have in common.
---

# Find patterns in misspellings with Atlas

## Steps

1. Collect pairs of what the student wrote and the correct word. If the correct word is missing, ask for it. If the teacher's list includes student names, drop them before any tool call and tell the teacher in one line that names aren't sent.
2. For each pair, call `explain_misspelling` with `word` (correct) and `attempt` (exactly as written). For more than eight pairs, ask whether to look at all of them or a sample first.
3. The connector shows each comparison in a panel; don't repeat it. After the calls, write a short summary for the teacher:
   - which sounds were missed most often, grouped by sound,
   - which errors are spelling choices for a sound (a plausible but wrong spelling) and which are sounds left out or added,
   - two or three words to reteach first.
4. Offer `teach_word` for the words to reteach.

## Rules

- Never send student names, IDs or other records to the connector: only words and letters.
- Describe patterns, not students. Don't label or rank children.
