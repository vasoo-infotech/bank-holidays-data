# Bank holiday data

Bank holiday lists read by the Bank Account Balance Check Android app. GitHub Pages serves them, and the app checks
`v1/index.json` once a week.

- `v1/index.json`: format, the time the set was made, and the sha256 and size of every file. The app uses a download only
  when this index is newer than its own copy and every file matches it.
- `v1/holidays_{cc}.json`: one country's list. Most countries are checked against official sources; 60 start from the MIT-licensed
  python package [holidays](https://pypi.org/project/holidays/) and are corrected where banks differ.

The files are made by `tools/holidays/holidays.py --publish <this folder>` in the app project. Do not edit them here by hand.
