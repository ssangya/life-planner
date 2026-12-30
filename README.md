# Life planner

A personal planner for any year, in one HTML file. There is nothing to install and no build step.

![The planner on three phones, showing Today, Health and the quick panel](docs/phones.jpg)

*The purple theme, with sample entries. The pastel theme below is the default; switch in Settings.*

![The Health page on a computer](docs/health.jpg)

## What it does

| Page | What you can do |
|---|---|
| Today | Habits, to-dos, water, mood, journal and today's spending |
| Calendar | Plans for each day, month by month |
| Health | Water, sleep, steps, workouts, meals and groceries |
| Goals | Up to three goals with progress |
| Finances | Money in and out, by month and category |
| Upgrade | What you are reading, your thoughts, and what you learned today |
| Vision board | Illustrated cards for what you want this year |
| Year in dots | A dot for each day, coloured by mood |
| Monthly reset | A checklist and three reflections for each month |

The round **+** button, or `#quick` at the end of the address, opens a panel for ticking habits and adding an expense.

## Use it

**Put it online with GitHub Pages (recommended).** Fork this repository, then open Settings, Pages, choose "Deploy from a branch", and pick your main branch and the root folder. Open the address GitHub gives you.

**Run it on your computer:**

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You can also double-click `index.html`, but browsers can be less reliable at saving for pages opened as files, so use one of the options above for real entries.

**Publish it as a Claude artifact.** Ask Claude to publish `index.html` with the `db` and `user` capabilities. Entries then save to each signed-in person's own private storage and follow them between devices.

## Choose the year

The planner follows the current year. To use another one, open **Settings** and change **Planner year**. Plans, moods, money and other dated entries stay with their own year, and so does your word for the year. Habits, goals, books and the vision board carry over.

## Choose the colours

Open **Settings** and pick **Pastel** or **Purple** under Colour theme. You can also set your own two accent colours there.

## Where your entries are kept

- **On your own site or computer:** in that browser only. They do not sync between devices, and clearing the browser's site data erases them. Use **Settings, Backup** to download a copy or move to another browser.
- **As a Claude artifact:** in your private storage there.

No entries are ever written to this repository. The page loads its fonts from Google Fonts and makes no other outside requests when you host it yourself.

## Change it

Everything is in `index.html`: styles, then the page, then the script. Good places to start:

- `:root` and `:root[data-look=purple]`, near the top: the colours of each theme
- `TYPES` and `MINS`: workouts and their lengths
- `CATS`: spending categories
- `STEPS`: the monthly reset checklist

## Licence

[MIT](LICENSE)
