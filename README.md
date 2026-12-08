# FIFA 19 Player Atlas

Search and compare 18,207 FIFA 19 player records by club, nationality, position, age, overall rating, and potential.

[Open Player Atlas](https://danyalshujaat.github.io/fifa19-player-atlas/)

## Explore the data

- Search by player or club, then narrow the list by position, nationality, or minimum overall rating.
- Select a row to see the player's ratings, value, and wage. Sort by overall rating, potential, potential minus overall, or age.
- The overall-versus-potential chart plots up to 900 players from the filtered, sorted list. The age chart and match count use every filtered record.

## Run locally

Run this from the repository root, then open <http://localhost:8000>.

```sh
python -m http.server 8000
```

The browser loads [players.json](players.json) over HTTP. There is no build step.

## Rebuild the player data

The [FIFA 19 complete player dataset](https://www.kaggle.com/karangadiya/fifa19) contains in-game values and ratings. Save the original CSV from Kaggle or the [GitHub mirror](https://github.com/yubialam/FIFA-19-complete-player-dataset) as `source-data.csv` in the repository root, then run:

```sh
python prepare_data.py
```

[prepare_data.py](prepare_data.py) extracts the fields used by the browser. Potential minus overall is a difference between two game ratings.
