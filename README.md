# English Escape Rooms 🚁

Eight escape-room adventures for A2–B1 learners — one per class group. A
friend gets hurt on an adventure, and only English can save the day: solve
every room, collect the letters, and enter the rescue code.

**https://profemanu1999-prog.github.io/english-games/**

A friend gets hurt on an adventure, and only English can save the day — solve
every room, collect the letters, and enter the rescue code. The start page is
a **lobby** where each group picks their adventure.

### Direct links for each group

| Group | Link suffix | Adventure | Friend | Code word |
| ----- | ----------- | --------- | ------ | --------- |
| 1 | `/#1` | 🏔️ The Mountain Rescue | Sam | RESCUED |
| 2 | `/#2` | 🐪 The Desert Caravan | Omar | CARAVAN |
| 3 | `/#3` | 🌴 The Amazon Expedition | Ravi | EXPLORE |
| 4 | `/#4` | ❄️ The Arctic Station | Nina | GLACIER |
| 5 | `/#5` | ⛵ The Island Storm | Tom | SURVIVE |
| 6 | `/#6` | 🏛️ The Lost City Trek | Zara | TEMPLES |
| 7 | `/#7` | 🛶 The River Rapids | Diego | CURRENT |
| 8 | `/#8` | 🐘 The Safari Rescue | Amara | RANGERS |

Every story has the same eight rooms and objectives: packing (word sort),
distances and locations (quiz), past-tense reporting (fill-in-the-blank),
health conditions (matching), should/must/need to, suggestions, listening
with 🔊 replay, and a final code puzzle.

**Quiz rooms use a mastery rule:** wrong picks are marked ✗, stay
eliminated, and come back in a retry round ("⚠️ You made some mistakes!") —
the room only opens when every question is answered correctly. The correct
answer is revealed ✓ only after a second miss. No timers, no fail states.

## Related games

The **Fly & Shop mini-games** (A1–A2, air travel and shopping) live on
their own page: **https://profemanu1999-prog.github.io/fly-shop/**
(the old `fly-shop.html` address here redirects there).

## Edit the content

Open `index.html` and find the two marked blocks near the top of the script:

- `CONFIG` — title, level, pacing, speech rate.
- `STORIES` — the eight adventures. Each entry has the story (friend,
  setting, accident, rescuer, code word) and its eight rooms. Copy a story
  block for a new group; the lobby and direct links update automatically.

## Publish updates

The folder is already live via GitHub Pages — updates are one push:

```sh
git add .
git commit -m "Update games"
git push
```

Pages rebuilds automatically (usually within a minute or two).
