# Changelog

All notable changes to this project are listed here. Versions are dated by month, like `v2026.11`.

## Unreleased

- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Charts redrawn with Bezel Charts 1.12.0. The numbers are unchanged; only small drawing details differ
- **A film of the story.** A 2½-minute narrated film of the Summer Games, made with Bezel Film, in `film/`,
  with a preview at the top of the README
- Notes on the charts now use plain years, now that bezel-charts 1.0.1 reads them as labels
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before

## v2026.11 · November 2026

The rebuild, from a small script into a full history of the Summer Games.

- **The rings now interlock.** `main.py` is rewritten so rings pass over and under each other, in the official colour
  order, and can be saved as an SVG
- **The story of the Games**, from Olympia in 776 BC to Paris 2024, with every fact traced to the IOC
- **Every Games** from 1896 to 2032 in `data/games.csv`: host, continent, dates, nations, athletes, sports and events
- **All-time medal table** for the top 30 teams, with gold, silver and bronze
- **Sports timeline** of 48 sports across 30 Games, and medal events per sport
- 17 charts: 16 using all ten [bezel-charts](https://pypi.org/project/bezel-charts/) chart types, plus a hand-drawn timeline
- Data sources listed in the README and `data/sources.json`, with tests that check the data against the IOC's totals
- Checks on every pull request, Dependabot, a security policy and a social preview image

## 2024

- First version: a Matplotlib script that drew five overlapping rings
