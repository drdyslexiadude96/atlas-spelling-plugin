---
name: misspelling-patterns
description: Explain a learner's misspelling sound by sound with Atlas, for one word or a set of errors. Use when a teacher or parent shares a misspelled word, a spelling test's errors, or asks why a learner spelled a word a certain way.
---

# Explaining misspellings with Atlas

In Pure & Complete Phonics every sound has a known, ranked set of spellings on its Green Pages sound sheet. A misspelling means the learner chose a different way to spell a sound, so Atlas explains the choice instead of marking the learner wrong.

## Steps

1. Collect pairs of what the learner wrote and the correct word. If the correct word is missing, ask for it. If a list includes student names, drop them before any tool call and say in one line that names aren't sent.
2. For each pair, call `explain_misspelling` with `word` (correct) and `attempt` (exactly as written). For more than eight pairs, ask whether to do all of them or start with a few.
3. The panel shows each comparison; don't repeat it. When you explain a choice, name both ways by rank and sheet number from the Atlas result, for example: "You used the 1st way to spell /k/, *c*. In this word it's the 4th way, *ch* (Sheet #28)."
4. For a set of errors, add a short summary for the teacher using only the Atlas results: which sounds and sheets came up most often, and whether the learner used another valid spelling of the sound, a spelling of a different sound, letters that don't spell the sound, or left the sound out.
5. Offer to open the word with `teach_word`.

## Rules

- Never call a learner's spelling wrong or a word irregular. Explain it as a different choice from the sheet.
- Every rank, sound and sheet number comes from the Atlas result. Never make one up.
- Never send student names or records to the tools, never describe or rank learners, and never describe them by disability.
- If a tool returns a `not_in_data` error, reply only: ""[word]" isn't in Atlas's open pronunciation data yet. Try another word."
