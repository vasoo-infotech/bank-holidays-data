# Bank holiday data

Bank holiday lists read by the Bank Account Balance Check Android app. GitHub Pages serves them, and the app checks
`v1/index.json` once a week.

- `v1/index.json`: format, the time the set was made, and the sha256 and size of every file. The app uses a download only
  when this index is newer than its own copy and every file matches it.
- `v1/holidays_{cc}.json`: one country's hand-checked list from official sources.
- `v1/nager.json`: the countries the app reads live from Nager.Date.

The files are made by `tools/holidays/holidays.py --publish <this folder>` in the app project. Do not edit them here by hand.
