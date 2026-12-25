# Family Dashboard Template

A home dashboard for a wall display, TV, tablet or phone. It shows your photos, the weather and the clock, and gives the kids a place for chores, rewards, reading, learning and workouts. It's free to run: GitHub hosts the site, and your data lives in your own private Google Sheet.

It works as soon as you publish it, using made-up people and sample photos. Connect your own Sheet when you're ready.

| Page | What it does |
|---|---|
| **Home** | Photo slideshow, clock, weather, and this week's workout status |
| **Calendar** | All your Google Calendars together, by week or month |
| **Chores** | Kids tap chores to earn "Space Bucks" and trade them for rewards |
| **Parents** | Quick bonus buttons behind a separate Parent PIN |
| **Workouts** | Weekly goals, points, a sticker chart for little ones, and a yearly grid |
| **Reading** | A book challenge with goals by category and a pace chart |
| **Learn** | Activity ideas, a daily quest, and minutes by subject |
| **Play** | "What should we do?" picker for games, building sets, indoor and outdoor ideas |
| **Map** | Your area on Google Maps |
| **Upload** | Add photos from any phone (optional) |

## Set it up

You need a free GitHub account and a Google account. You won't install anything or write any code.

1. [Get your own copy](docs/1-get-your-own-copy.md) (10 minutes). You'll have a working demo site.
2. [Connect a Google Sheet](docs/2-google-sheet.md) (15 minutes). This replaces the demo data with yours.
3. Then, in any order:
   - [Chores and rewards](docs/3-chores-and-rewards.md)
   - [Workouts](docs/4-workouts.md)
   - [Reading and learning](docs/5-reading-and-learning.md)
   - [Google Calendar](docs/6-calendar.md)
   - [Photos](docs/7-photos.md)
   - [Weather, map, games and colors](docs/8-customize.md)
   - [Put it on a wall display](docs/9-wall-display.md)

Stuck? See [Troubleshooting](docs/troubleshooting.md). Before you add anything personal, read [Privacy](docs/privacy.md).

## How it fits together

```
 Your screens  ──►  GitHub Pages            the pages, with nothing personal in them
      │
      └──────────►  Apps Script web app     checks the PIN
                         │
                         ├──►  your Google Sheet      people, chores, rewards, logs
                         └──►  your Google Calendars
```

- `_config.yml`: the settings you edit
- `backend/Code.gs`: the script you paste into your Google Sheet
- `assets/photos/`: slideshow photos
- `assets/data/`: the board game and building set lists

Developers: `bundle install && bundle exec jekyll serve` runs it locally. `node tests/backend.test.js` tests the backend.

## Credits

Sample photos are from Unsplash and Pexels and are listed in `_data/photos.yml`. Weather by [Open-Meteo](https://open-meteo.com). Charts by [Chart.js](https://www.chartjs.org) (MIT). Confetti by [canvas-confetti](https://github.com/catdad/canvas-confetti) (ISC).
