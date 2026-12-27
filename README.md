# ⚽🏈 Live Scores — Tesla Edition

A single-file live scoreboard for FIFA World Cup matches and NFL games, designed for the Tesla in-car browser: dark theme, huge touch targets, no hover interactions, and automatic refresh while parked or charging.

[Live site](https://whileyoucharge.app/)

Always free and no ads! If you think of a something send me a PR ❤️

![On a Tesla screen](demo.jpg)

**Features**
- FIFA / NFL switcher with large Tesla-friendly tabs
- Live scores for FIFA matches and the current NFL week, with a game switcher
- Play-by-play commentary feed with team colors (FIFA goals, cards, and subs; NFL drives, touchdowns, turnovers, and penalties)
- FIFA: animated team stats, lineups on a pitch, and a full-screen GOAL! celebration
- NFL: quarter and game clock, down & distance, possession, timeouts, quarter-by-quarter linescores, team stats, and game leaders
- Full-screen animated celebration when a live score changes (GOAL! or TOUCHDOWN!)
- Auto-refresh every 20s during live games (90s otherwise)

**Data source:** ESPN's public scoreboard/summary API for `soccer/fifa.world` and `football/nfl` — no API key required, CORS-enabled.

## Run locally

```bash
python3 -m http.server 8765
# open http://localhost:8765
```

Open NFL directly with `http://localhost:8765/?sport=nfl`.

## Get it in your Tesla

The Tesla browser needs a public URL. The simplest free option is GitHub Pages:

```bash
git add index.html README.md
git commit -m "World Cup live tracker"
gh repo create tesfifa --public --source=. --push
gh api repos/{owner}/tesfifa/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```

Then open `https://<your-username>.github.io/tesfifa/` in the Tesla browser and bookmark it. (Netlify Drop or Vercel work just as well — it's one static file.)

## Notes

- Tracks the FIFA World Cup (`fifa.world`) and the NFL (`football/nfl`). For the Club World Cup, change the FIFA API path in `index.html` to use `fifa.cwc`.
- Use the FIFA / NFL buttons at the top of the screen to switch sports. The last choice is remembered on that browser.
- Tap the screen during a goal or touchdown celebration to dismiss it early.
- On phones, the app shows a redirect message pointing to the Tesla-friendly URL — this is a Tesla-screen experience, not a mobile one.
- If a sport has no games on the board, the app shows an empty-slate message instead of a blank screen.

## Support

If this made a charging stop more fun, [☕ buy me a coffee](https://buymeacoffee.com/sajingeo).

## License

[MIT](LICENSE) — powered by [ESPN](https://www.espn.com/).
