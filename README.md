# ai-slop-games

Simple browser games, hosted on GitHub Pages.

## Games

- [AI Bingo](https://kingofkalk.github.io/ai-slop-games/ai-bingo/) - `ai-bingo/`
- [Bahn-Verspätungswürfel](https://kingofkalk.github.io/ai-slop-games/bahn-verspaetungs-wuerfel/) - `bahn-verspaetungs-wuerfel/`
- [Denkfehler in Diskussionen](https://kingofkalk.github.io/ai-slop-games/denkfehler/) - `denkfehler/`
- [El Clásico Bingo](https://kingofkalk.github.io/ai-slop-games/el-clasico-bingo/) - `el-clasico-bingo/`
- [Skandal-Quartett BRD](https://kingofkalk.github.io/ai-slop-games/skandal-quartett-brd/) - `skandal-quartett-brd/`
- [Skandal-Quartett SPD](https://kingofkalk.github.io/ai-slop-games/skandal-quartett-spd/) - `skandal-quartett-spd/`

## Adding a game

- Create a top-level folder with a self-contained `index.html`.
- Add it to the games list and its test to the tests list; keep both lists sorted alphabetically by game name.
- Push to `main`: `.github/workflows/pages.yml` deploys every top-level folder that contains an `index.html`.
- `docs/` and `tests/` are never published.

## One-time setup

- Repo Settings > Pages > Source: **GitHub Actions**.

## Tests

```bash
node tests/ai-bingo.test.js
node tests/bahn-verspaetungs-wuerfel.test.js
node tests/denkfehler.test.js
node tests/el-clasico-bingo.test.js
node tests/skandal-quartett-brd.test.js
node tests/skandal-quartett-spd.test.js
```
