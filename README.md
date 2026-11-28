# tea-notes

The notes behind https://germanr.github.io/tea/. The page reads and saves `notes.json` through the GitHub API. Each save is one commit.

- `journal` maps a tea id to `{tried, v, notes, wish, aka, at}`. `v` is the verdict: 1 Ehh, 2 Alright, 3 Nice, 4 Favorite. `aka` is the name the tea was first written down under. `at` is the time of the last change, in milliseconds.
- `extras` lists the teas that are not on the menu: `{name, type, origin, desc}`. Their ids start with `x-`.

The tea ids come from the `MENU` array in `index.html` of the `germanr/tea` repository.
