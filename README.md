# Squishy Spelling Block Quest

A spelling practice game for young children, set in a blocky pixel world where you collect squishy toys.

The whole game is one file, `index.html`. Open it in any web browser. It needs no install, no server and no account.

## Children and school years

On first use, the child types their name, picks a squishy and chooses their school year:

| School year | Age | Words |
|---|---|---|
| Year 1 | 5–6 | 45 common exception words |
| Year 2 | 6–7 | 64 common exception words |
| Years 3–4 | 7–9 | 104 statutory words, grouped by spelling pattern |
| Years 5–6 | 9–11 | 100 statutory words, grouped by spelling pattern |

The word lists come from the National Curriculum in England (English Appendix 1: Spelling). Every word has a child-friendly sentence that is read aloud.

- Several children can have their own profile on one device, each with their own levels, squishies, streak and tests.
- Difficulty follows the year: shorter spelling tests for younger children, faster bonus games for older ones, and older children can skip the writing step after level 2.
- The quick spelling test uses words the child has reached in their year, plus 2 revision words from the year before.
- **Back up or restore** in Grown-ups turns a child's progress into a code to keep safe or move to another device.

## How it works

Each word goes through three steps:

1. **Look and listen**: the word appears in letter blocks and is read aloud in a sentence.
2. **Cover and write**: the letters are hidden and the child writes the word on paper three times from memory.
3. **Type it in**: the child types the word.

A correct spelling unlocks a bonus game and a collectable squishy. Words are grouped into levels of 8, and finishing a level wins a crowned **big squishy**.

### Help when a word is wrong

- A squishy buddy gives encouragement and says how many letters were right.
- On the next try, the correct letters are filled in and only the gaps need typing.
- After a second miss, the tricky letters glow yellow. Memory tricks appear for common hard words.
- Getting a word right after missing it wins a **sparkly** squishy.

### Bonus games (16)

Dig for the squishy · Squishy rain · Squishy pairs · Squishy pop-up · Fix the word · Copy the squishies · Where did it go? · Build a tower · Spot the odd one · Squish it! · Letter balloons · Missing letter · Squishy jump · Colour sort · Which is right? · Treasure maze

Every bonus game has a skip button.

### Tricky word warm-ups

Words the child struggled with come back for review a day later, then after 2, 4 and 7 days as they get stronger. Each session can start with a short warm-up of up to 4 review words, with a squishy for finishing it. A word counts as **mastered** once it has been spelled right first time on 3 different days.

### Daily streak

The header shows the last 7 days and the current streak. Every 5 days in a row wins a sparkly squishy.

### Squishy friends

The child's four most recent squishies hop along the bottom of the word screens. They speed up to celebrate a correct spelling and slow down after a miss.

### Spelling test

The **Spelling test** button runs a school-style test with no hints. It can cover all the words or one level, in order or mixed up. The results show a score, stars and each word marked right or wrong, with an option to re-test the missed words. Full marks win a sparkly squishy.

## For grown-ups

Open the **Grown-ups** panel to:

- Create, edit, reorder and delete **spelling lists**, one per week. Each list keeps its own progress.
- Paste a whole list at once, one word per line. Add an optional sentence after a `|`, for example `because | I smiled because I was happy.`
- Choose the read-aloud **voice** and speed, and run a **sound check**.
- **Record your own voice** for each word, so the game plays your voice instead of the device's. Recording needs the website version and microphone permission. Recordings are saved on that device only.
- **Jump to a level**, restart a list, or clear the squishy collection.
- See a **progress report**: words spelled, words right first time, words that needed extra tries, and recent test scores.
- Try any bonus game without affecting progress.

The game starts with the 64 Year 2 common exception words.

## Notes

- Progress is saved in the browser on each device (localStorage), so it isn't shared between devices.
- The read-aloud voice comes from the device. On iPad, extra voices can be downloaded under Settings → Accessibility → Read & Speak (or Spoken Content) → Voices.
- Characters and artwork are original designs drawn in code.

## Play it online with GitHub Pages

In this repository go to **Settings → Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`, and save. After a minute or two the game is live at:

`https://davesalisbury80.github.io/squishy-spelling-block-quest/`
