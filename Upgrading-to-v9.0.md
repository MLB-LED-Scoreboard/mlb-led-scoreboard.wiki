# Purpose

v9.0.0 is the biggest release for this project in a long time and represents a breaking change for most custom configuration files. This means if you have custom configuration files, you will need to do a little work to make sure they're up-to-date.

While we've tried to make the process simple, the reality is we aren't able to automate everything, so we've built this document and associated tooling to help you upgrade safely.

---
> [!IMPORTANT]  
> This page only applies to you if you use custom configurations. If that doesn't apply to you, the normal upgrade process will work.
>
> https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard?tab=readme-ov-file#updating
---

# Changes

All configs now have a `$schema` and a `format`. These are required! Don't remove them.

* `config.json`
  - Added `rotation.screens` list. See the [full documentation for screen rotation](https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard/blob/master/README.md#controlling-what-shows-on-the-board-rotationscreens).
  - `preferred` has been removed. (Replaced by `rotations.screens`)
  - `news_ticker` has had `team_offday`, `always_display`, `preferred_teams`, and `display_no_games_live` removed. (Replaced by `rotations.screens`)
  - `standings` now only specifies which `divisions` you wish to see. (Other options replaced by `rotations.screens`)
  - Moved `pregame_weather` to `weather.pregame`, functionality unchanged.
  - Moved `full_team_names` and `short_team_names_for_runs_hits` to individual `coordinates/wxhy.example.json` files.
  - Changed `preferred_game_delay_multiplier` to `sync_delay_seconds`. The functionality is also change to be a lot simpler -- specify how many seconds you want to delay. [Full documentation for delay](https://github.com/MLB-LED-Scoreboard/mlb-led-scoreboard/blob/master/README.md#synchronizing-with-broadcasts) is available.
* `coordinates/wxhy.json` (depending on your matrix size
  - `teams.name.full` specifies whether to use team full names or abbreviations. Equivalent to `config.json#full_team_names`
  - Renamed `runs` to `line_score`.
  - Renamed `runs.runs_hits_errors` to `line_score.show_hits_and_errors`
  - Added `line_score.shorten_team_name_on_high_line_score`. Equivalent to `config.json#short_team_names_for_runs_hits`

# How to Upgrade

This section depends on your current version. Ideally, you attempt an upgrade to v9.0.0 from the latest release (v8.5.9).

The following sections assume you are in the `mlb-led-scoreboard` directory (or wherever you installed the project).

## Check your version

```sh
python version.py

# You'll see something like the following, where v8.5.9 is the version.
#=> MLB LED Scoreboard v8.5.9
```

## If you're not on v8.5.9

Checkout the v8.5.9 release first.

```sh
git checkout v8.5.9
```

Run the installer with configs-only flags. Follow the prompts to validate your configs, and accept the automatic updates to your configs (if any).

```sh
sudo ./install.sh --skip-python --skip-matrix
```

## Now you're on v8.5.9


