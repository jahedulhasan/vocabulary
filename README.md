# Vocabulary Practice — 3,099 Words

A browser-based vocabulary practice tool for learning 3,099 unique English words through multiple-choice drills, automatic mastery tracking and spaced-repetition flashcards.

## Vocabulary progression

The vocabulary database combines four sources in a fixed order. Each new batch becomes available only after every currently available word has been mastered.

| Stage | Vocabulary source | New words | Total available |
| --- | --- | ---: | ---: |
| 1 | Original vocabulary | 1,000 | 1,000 |
| 2 | Erica's SAT vocabulary | 154 | 1,154 |
| 3 | Robert's SAT vocabulary | 1,129 | 2,283 |
| 4 | Word Smart I & II | 816 | 3,099 |

Duplicate headwords have been removed, with priority given to the earlier source.

### Mastery rules

- Answer a word correctly three times consecutively to master it.
- An incorrect answer resets that word's mastery count.
- Drills contain up to seven questions drawn from currently available, unmastered words.
- Once every available word is mastered, the next vocabulary batch unlocks automatically.
- Mastery counts restart for the entire expanded vocabulary pool, including previously mastered words. Flashcards, review schedules, best streak and session history are preserved.
- After all 3,099 words become available, the full list repeats indefinitely. Completing the final mastery round enables another round with the same 3,099 words.

## Features

- **Vocab Drill:** Match definitions to the correct vocabulary terms.
- **View Progress:** Track mastered words, accuracy, session times and mastery progress.
- **Vocab Flashcards:** Review words using spaced repetition with Again, Hard and Good ratings.
- **Manage Flashcards:** Search available vocabulary and add or remove words from the review deck.
- **Auto-add:** Optionally add incorrectly answered words to the flashcard deck.
- **Export / Import Progress:** Back up and restore learning progress, including the unlocked vocabulary stage.

The original practice interface is preserved. Only currently unlocked words appear in drills and flashcard management.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Select a drill answer | 1–4 |
| Advance after answering | Enter |
| Flip a flashcard | Space |
| Grade a flashcard: Again / Hard / Good | 1 / 2 / 3 |
| Close a progress or flashcard-management dialog | Escape |

## Getting started

1. Open `combined_vocabulary_3099_progressive.html` in a web browser.
2. Select **Start Drill** to begin practicing the original 1,000 words.
3. Master every available word to unlock the next batch.

The HTML file contains the full vocabulary and application code; it does not require a server or a separate database file. It can also be hosted as a static website on GitHub Pages.

## Progress storage

Progress is stored locally in the browser using the dedicated key:

```text
vocab_app_combined_3099_progressive_v1
```

This key is separate from the other vocabulary practice websites. Progress is specific to the browser and website origin; it does not automatically sync between devices. Use **Export progress** to keep a backup and **Import progress** to restore it.

**Reset all** erases the saved mastery progress and flashcard deck and returns the application to Stage 1.

## Files

| File | Description |
| --- | --- |
| `combined_vocabulary_3099_progressive.html` | Complete progressive vocabulary practice application |
| `combined_vocabulary_3099.json` | Combined database containing each word, sequential ID, part of speech and meaning |
| `README.md` | Project documentation |

