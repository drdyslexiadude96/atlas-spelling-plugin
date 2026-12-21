# Atlas Spelling

Teacher skills for the Atlas Spelling connector. Atlas is a rule-based sound-to-spelling engine for American English, built on Pure & Complete Phonics: it shows how each sound in a word maps to its letters, sound by sound and left to right, using 103 sounds and sound units, and the same word always gives the same result.

## What's included

- **spelling-lesson**: opens the Atlas lesson panel to teach a word sound by sound, or the Atlas chart when a teacher is planning. Claude adds no teaching of its own: the Atlas engine and panel do the teaching.
- **misspelling-patterns**: explains a learner's misspelling sound by sound, naming each spelling choice by its rank and Green Pages sound sheet, and summarizes a set of errors for the teacher.

## Use it

Ask Claude things like "Teach me how to spell *necessary*", "Show me *thought* sound by sound", or "A student wrote *becuz* for *because*. What happened?"

The plugin is for teachers and other adults. It has no student-facing features.

## Data

The skills send only words and letters to the Atlas Spelling server at https://atlas.drshawnarobinson.com/mcp. They never send student names or records, and they drop names from lists before any tool call. The plugin stores nothing itself.

Privacy policy: https://atlas.drshawnarobinson.com/connector/privacy  
Help: https://atlas.drshawnarobinson.com/connector/docs  
Support: https://atlas.drshawnarobinson.com/connector/support

Pronunciations come from the CMU Pronouncing Dictionary (Carnegie Mellon University, BSD-style license).
