---
name: word-list-builder
description: Build a weekly spelling list grouped by sound pattern. Use when a teacher asks for a spelling list, word list, weekly words, or words that practise a particular sound or spelling pattern for a grade level.
---

# Build a spelling list with Atlas

## Steps

1. Ask only for what's missing: grade level, the sound or pattern to practise (or "mixed review"), and how many words (default 10–12).
2. Choose common words at that grade level. Group them by the sound pattern they practise, with a short heading for each group. Include one or two "odd one out" words that spell the same sound another way, and mark them.
3. Call `analyze_word` on one anchor word per group so the teacher can see its chart. Don't call it for every word unless asked.
4. If the teacher wants the list tied to standards and a standards connector such as Learning Commons is connected, look up the matching foundational-skills standard for the grade and name it under the list. If none is connected, skip this step without mentioning it.
5. End with an offer: a `teach_word` lesson for any word on the list.

## Rules

- Send only words to the connector, never student information.
- Keep the list printable: plain headings and one word per line.
