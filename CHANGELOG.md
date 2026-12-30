# Changelog

Changes to the documentation, examples and schemas in this repository.

## 30 December 2026

The documentation describes the server as it runs on api.weighlos.com since 29 December 2026, with 23 tools.

### Added

- Twelve new tools in `tools/`, in the README (English and German) and in the examples: `save_plan`, `read_plan`,
  `change_plan`, `set_fixed_activity`, `log_water`, `change_diary`, `log_workout`, `change_workout_log`,
  `read_profile`, `change_profile`, `read_own_items` and `save_own_item`. All twelve need a connected account.
- `examples/account-changes.md`: example calls for the new tools.
- In the README: what the assistant reads, writes, changes and deletes with a connected account, and that changes ask
  for a confirmation first; a notice about the links to Weighlos at the end of results.

### Changed

- The files in `tools/` for the 11 existing tools are the current `tools/list` answers: `language` takes 13 languages
  (`de`, `en`, `fr`, `es`, `it`, `nl`, `pl`, `pt`, `sv`, `da`, `fi`, `nb`, `cs`) instead of two, and `meal_plan`,
  `sample_plan` and `workout_plan` list `save_hint`. `today_summary` also returns the day's weight, a number and a time
  for every entry and activity, and the fields `reserved_kcal` and `reservations`.

## 10 December 2026

First public version. It describes the server as it runs on api.weighlos.com since 10 December 2026, with all 11
tools, account linking and the plan tools.

### Added

- README in English (`README.md`) and German (`README.de.md`): tools, plan names, endpoint, connecting in Claude,
  ChatGPT and other MCP clients, authentication, privacy, limits and support.
- `tools/`: one JSON file per tool for all 11 tools, exactly as the server lists them in `tools/list`.
- `examples/`: example conversations for nutrition facts and meal estimates, calorie goal and plan preview, meal and
  workout plans, and the account tools.
- `server.json` in the format of the official MCP registry (remote server, Streamable HTTP).
- `LICENSE`: CC BY 4.0 for the documentation, examples and schemas.

### State of the server

- Daily calorie goals and plans never go below 800 kcal and, when height and weight are known, never below the basal
  metabolic rate or more than 2,200 kcal below the daily need. A wished pace counts up to 2 kg of weight loss per week,
  and up to 0.5 kg for gaining.
- `meal_plan` and `sample_plan` take an optional `plan_name` and `plan_description`; `workout_plan` answers with a
  name, a short description and day names written by the Weighlos AI. Weighlos keeps these texts with the plan for
  30 days. `sample_plan` is therefore no longer marked as read-only.
