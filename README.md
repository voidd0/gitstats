# gitstats

Statistics for a local git repository: commits, contributors, lines of code by language, hotspots, activity heatmap and more. Use it to get a quick picture of a repo you have just cloned.

[![npm](https://img.shields.io/npm/v/@v0idd0/gitstats?color=00f6d0&labelColor=050914)](https://www.npmjs.com/package/@v0idd0/gitstats)
[![test](https://github.com/voidd0/gitstats/actions/workflows/test.yml/badge.svg)](https://github.com/voidd0/gitstats/actions/workflows/test.yml)
[![license](https://img.shields.io/badge/license-MIT-00f6d0?labelColor=050914)](LICENSE)

## Install

```bash
npm install -g @v0idd0/gitstats
```

Or run it once without installing: `npx @v0idd0/gitstats --help`. Needs Node.js 18 or newer. No dependencies, but the `git` command must be on your PATH.

## Example

Summary and lines of code for a clone of expressjs/cors (`git clone --depth 200`). Output from a real run on 2026-11-26:

```console
$ gitstats --summary --loc

  gitstats
  ────────────────────────────

  SUMMARY
  ───────
  Repository:   cors
  Commits:      202
  Contributors: 38
  First commit: 2016-08-25
  Last commit:  2026-04-07 (8 months ago)

  LINES OF CODE
  ─────────────
  js          1,172  ████████████████████  59%
  yml           387  ███████░░░░░░░░░░░░░  20%
  md            343  ██████░░░░░░░░░░░░░░  17%
  json           43  █░░░░░░░░░░░░░░░░░░░  2%
  other          29  ░░░░░░░░░░░░░░░░░░░░  1%
  ─────────────────────────────────────────────
  Total:      1,974 lines
```

The five most-changed files in the same clone.

```console
$ gitstats --hotspots --top 5

  gitstats
  ────────────────────────────
  HOTSPOTS (most-changed files)
  ────────
     77  ██████████████  package.json
     59  ███████████░░░  .travis.yml
     29  █████░░░░░░░░░  README.md
     16  ███░░░░░░░░░░░  .github/workflows/ci.yml
     11  ██░░░░░░░░░░░░  lib/index.js
```

## Usage

```text
gitstats v2.0.5
git statistics CLI

Usage:
  gitstats [path] [metrics...] [filters...] [format]

Metrics:
  --summary              Quick one-block overview (default when no metric is picked)
  -l, --loc              Lines of code by extension
  -c, --commits          Commits by month
  --contributors         Contributors leaderboard
  -H, --heatmap          Activity heatmap (52 weeks, ASCII)
  --hotspots             Most-changed files (bug hotspot / churn analysis)
  --bus-factor           How many authors cover 50% of commits
  --weekday              Commit distribution by day of week
  --hours                Commit distribution by hour of day (0-23)
  --burn                 Additions vs deletions per month
  --releases             Release cadence (time between git tags)
  --streak               Longest + current daily commit streak
  --coauthors            Co-Authored-By leaderboard
  -a, --author <name>    Per-author stats (use alone or with other metrics)

Filters:
  --since <date>         Only include commits on/after this date
  --until <date>         Only include commits on/before this date
  --last-month           Alias for --since <30 days ago>
  --last-year            Alias for --since <1 year ago>
  --range <rev1..rev2>   Limit to a ref range (e.g. v1.0..v2.0)

Output:
  --json                 Emit JSON (respects --hotspots / --bus-factor / --streak etc)
  --csv                  Emit CSV (contributors, loc, or summary)
  --top <N>              Limit rows for hotspots/contributors (default 20)
  -h, --help             Show this help
  --version              Show version

Examples:
  gitstats
  gitstats /path/to/repo
  gitstats --loc --commits --heatmap
  gitstats --hotspots --top 30
  gitstats --bus-factor
  gitstats --streak --author "Jane Doe"
  gitstats --releases
  gitstats --range v1.0.0..v2.0.0 --contributors
  gitstats --json --hotspots | jq '.[0]'

Docs and issues: https://github.com/voidd0/gitstats
```

## Notes

The numbers cover the history that is present in the clone, so a shallow clone reports fewer commits than the full repository. Add `--json` to most metrics for machine output.

## License

MIT, see [LICENSE](LICENSE).

---

Made by [vøiddo](https://voiddo.com/?src=gh). More command line tools: [voiddo.com/packages](https://voiddo.com/packages/?src=gh).
We also run data scrapers for job boards, shops and ad libraries: [voiddo.com/scrapers](https://voiddo.com/scrapers/?src=gh).
