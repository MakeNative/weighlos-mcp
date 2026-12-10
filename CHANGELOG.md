# Changelog

Changes to the documentation, examples and schemas in this repository.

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
