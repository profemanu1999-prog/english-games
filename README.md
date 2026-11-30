# English Games 🎮

Two series of English learning games, hosted on GitHub Pages:

- **English Escape Rooms** (A2–B1) — eight rescue adventures, one per class group.
- **Fly & Shop mini-games** (A1–A2) — thirteen small games about air travel and shopping.

**https://profemanu1999-prog.github.io/english-games/**

## Series 1: English Escape Rooms (A2–B1)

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

## Series 2: Fly & Shop mini-games (A1–A2)

**https://profemanu1999-prog.github.io/english-games/fly-shop.html**

Eight short games, one per learning objective — play them in any order and
collect three stars (3★ = a perfect game) in every one. Shared by all
groups; each game has a direct link so a teacher can assign one per group.

| # | Game | Objective | Mechanic |
| - | ---- | --------- | -------- |
| 1 | ✈️ Air Travel Words | Air travel vocabulary | Matching |
| 2 | 🛍️ The Shopping Bag | Shopping vocabulary | Word sort |
| 3 | 🤔 Fix the Mix-Up | Managing misunderstandings | Quiz |
| 4 | 💭 I Want / I'd Like | Wants and preferences | Quiz |
| 5 | ❓ Question Time | who / what / when / where / why / how | Quiz |
| 6 | 🔤 Spell Your Name | Spelling names | Listen & type |
| 7 | 🧱 Build the Sentence | Simple statement structures | Word order |
| 8 | 📢 The Announcement | Key information in short audio | Audio quiz |

**Progress tracking:** finished games get a green ✓ on the hub and the
count is saved in the browser (it survives reloading). Each end screen
shows how many games are left, and completing all eight shows a
**congratulations** message and a banner on the hub. A small
"↺ Reset progress" link clears everything (with a confirmation).

Direct links: `fly-shop.html#6` starts Game 6, and so on (`#1`–`#8`).

A1–A2 difficulty: 3 options per question, short sentences, **slow speech**
(rate 0.75), emoji support, no timers. Quizzes keep the mastery retry
rule. The listening games use the browser's built-in text-to-speech; if a
device has no speech voices, the audio is shown as text instead.

## Edit the content

- `index.html` (escape rooms) — `CONFIG` and the `STORIES` array hold every
  adventure and room. Copy a story block for a new group.
- `fly-shop.html` (mini-games) — `CONFIG` and the `GAMES` array hold the
  thirteen games. Copy a game block for a new one; the hub and direct links
  update automatically.

## Publish updates

The folder is already live via GitHub Pages — updates are one push:

```sh
git add .
git commit -m "Update games"
git push
```

Pages rebuilds automatically (usually within a minute or two).
