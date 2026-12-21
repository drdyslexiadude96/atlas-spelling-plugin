---
name: spelling-lesson
description: Plan or run a spelling lesson for one word or a short set of words. Use when a teacher asks how to teach a spelling, wants a mini-lesson, says students keep missing a word, or asks why a word is spelled the way it is.
---

# Spelling lesson with Atlas

Atlas teaches American English spelling as 103 sounds and sound units, mapped sound by sound to letters. The Atlas Spelling connector draws the charts and lesson panels; your job is to frame the lesson around them.

## Steps

1. Get the word or words. If the teacher gives more than five, ask which to start with, or group them by shared sound pattern first.
2. Decide what the teacher needs:
   - **Understanding a spelling** ("why is it spelled like that?"): call `analyze_word` with the word.
   - **Practice** ("my students keep missing it", "let's practise"): call `teach_word` with the word.
   - When unsure, start with `analyze_word`, then offer `teach_word`.
   - To hear a word before spelling it, call `get_audio`. To confirm a spelling is correct, call `check_spelling`.
3. The connector shows its results in a panel. Don't repeat the sounds, letters, IPA or ranks in your reply. After `analyze_word`, give only the word and its think-it-through questions, with no answers: the chart is how the learner checks.
4. For a lesson plan, add around the panels:
   - a one-line goal (the sound pattern the word teaches),
   - a 2–3 minute warm-up with words that share the pattern,
   - when to show the chart and when to let students try first,
   - a quick check: two new words with the same pattern.

## Rules

- Send only words and letters to the connector. Never send student names, IDs or other records.
- This plugin is for teachers. Write for the teacher, not for students.
