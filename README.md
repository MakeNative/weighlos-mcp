# Weighlos MCP server

[Deutsch](README.de.md)

Weighlos is an app for iPhone and Android with an AI trainer. The trainer builds your plan with phases and milestones,
plus meal and workout plans. You ask it in the chat or dictate your question, you tell it what you ate or trained and it
logs it, and you decide in the chat which messages it sends you on its own. Logging food takes a photo or a few words.
In a group, you invite your friends by link.

The Weighlos MCP server brings part of this into ChatGPT, Claude and other programs that speak the Model Context
Protocol (MCP). You ask in your normal chat, and the assistant gets the numbers from Weighlos: nutrition facts from the
Weighlos food catalogue, an AI estimate of a meal, a calorie goal within the health limits of the app, a preview of a
plan up to a goal weight, meal and workout plans for 1 to 7 days and, with a connected Weighlos account, your food
diary, your weigh-ins and your current plan.

| | |
| --- | --- |
| Endpoint | `https://api.weighlos.com/mcp` |
| Transport | Streamable HTTP, stateless, JSON responses |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Languages | English and German: set `language` to `en` or `de`; other languages get English |
| Units | Metric inputs (kg, cm, g); `log_weight` also takes lb and st |

Values are estimates for healthy adults. Weighlos is not a medical device.

This repository holds the documentation, the tool schemas and example conversations. It contains no server code.

## Tools

| Tool | What it does | Account |
| --- | --- | --- |
| [`lookup_food`](tools/lookup_food.json) | Calories, protein, carbohydrates and fat of one food or packaged product from the Weighlos catalogue: per 100 g (drinks per 100 ml), per serving and for a given amount | no |
| [`estimate_meal`](tools/estimate_meal.json) | AI estimate of a meal described in words, as in the Weighlos food diary, with totals and the estimated parts | no |
| [`calorie_target`](tools/calorie_target.json) | Basal metabolic rate, daily energy need, BMI and a daily calorie goal within the health limits of the app | no |
| [`sample_plan`](tools/sample_plan.json) | Preview of a plan up to a goal weight: up to three phases with daily calorie goal and weekly goals, and the expected date; Weighlos keeps at most a name and a short description | no |
| [`meal_plan`](tools/meal_plan.json) | Meal plan for 1 to 7 days with dishes from the Weighlos recipe catalogue, with calories, protein, cooking time and ingredients, optionally with a name and a short description | no |
| [`workout_plan`](tools/workout_plan.json) | Workout plan for 1 to 7 days with exercises from the Weighlos catalogue, with sets, repetitions or seconds, and rest; the Weighlos AI names the plan and its training days | no |
| [`log_food`](tools/log_food.json) | Adds food and drinks described in words to the food diary, estimated by the Weighlos AI | **yes** |
| [`log_weight`](tools/log_weight.json) | Adds a weigh-in for a day that has none yet | **yes** |
| [`today_summary`](tools/today_summary.json) | Reads one day: calories eaten and left, nutrients, water, activity and the diary entries | **yes** |
| [`week_progress`](tools/week_progress.json) | Reads the last 7 days: logged days, days within the calorie goal, average calories and weigh-ins | **yes** |
| [`current_plan`](tools/current_plan.json) | Reads the current plan: phase and week, daily goal, this week's goals and the goal weight with the expected date | **yes** |

Under a plan from `meal_plan`, `workout_plan` or `sample_plan`, an "Add to Weighlos" link opens the plan in the app.
Answers with a result from `lookup_food`, `estimate_meal` and `calorie_target` end with a "Continue in Weighlos" link to
www.weighlos.app. Answers of the account tools have no link.

### Plan names

`meal_plan` and `sample_plan` take two optional arguments that the assistant writes in the language of the chat:
`plan_name` (up to 60 characters) and `plan_description` (up to 200 characters). The tool descriptions ask the
assistant to leave out weekdays, weight or health promises and personal details such as first names. For
`workout_plan`, the Weighlos AI writes the name, a short description and the names of the training days.

Weighlos checks these texts before it uses them. It drops a text that names a weekday, a weight or goal weight together
with a time span, a guarantee, a comparison with numbers, a weight-loss injection or another medicine, a healing
promise, a disease, or a promise against pain or other complaints. The plan still comes, just without that text; a
dropped name is replaced by a standard name such as "Weight-loss plan".

If the assistant sends `plan_name`, the first line of the answer is the name, and `structuredContent` has `name` and,
if it passed the check, `description`. Answers of `workout_plan` always start with the name. Weighlos keeps the name
and the description with the plan for 30 days, for `sample_plan` only these two texts (see
[Plans in the chat](#plans-in-the-chat)). The app shows them when the plan is opened in the same language, and adding
the plan to the account keeps them as its name and description. Names and descriptions from the chat never go to the
Weighlos AI.

### The schemas in `tools/`

Each file is one entry of `tools/list` exactly as the server returns it: `name`, `title`, `description`,
`inputSchema`, `outputSchema`, `annotations` and `securitySchemes` (repeated under `_meta`). The server checks argument
types strictly: numbers must be JSON numbers (`"35"` is not a number). Arguments that are not in the schema are
ignored.

| Tools | `readOnlyHint` | `destructiveHint` | `idempotentHint` | `openWorldHint` | `securitySchemes` |
| --- | --- | --- | --- | --- | --- |
| `lookup_food`, `calorie_target` | true | false | true | false | `noauth` |
| `estimate_meal` | true | false | false | false | `noauth` |
| `sample_plan`, `meal_plan`, `workout_plan` | false | false | false | false | `noauth` |
| `log_food` | false | false | false | false | `oauth2`, scope `account` |
| `log_weight` | false | false | true | false | `oauth2`, scope `account` |
| `today_summary`, `week_progress`, `current_plan` | true | false | true | false | `oauth2`, scope `account` |

`meal_plan` and `workout_plan` are not read-only because each call creates one new anonymous plan record, and
`sample_plan` because it may keep a name and a description for its link. None of them changes or deletes anything.
`log_food` and `log_weight` only add entries and never change or delete one.

## Connect

### Claude

1. In Claude, add a custom connector. The menu names change often; Anthropic describes the current steps in
   [Getting started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp).
2. Name `Weighlos`, URL `https://api.weighlos.com/mcp`, exactly like this, without a slash at the end.
3. Leave the OAuth client ID and secret empty. For the account tools, choose to sign in when needed.
4. Turn Weighlos on in the chat under "+" › Connectors.

Claude introduces itself to Weighlos with its published client metadata document (CIMD), so it needs no client ID and
no secret. The first time you ask for your own data, Claude shows "Connect": it opens the Weighlos sign-in, then the
consent page, then you are back in the chat.

**Claude Code:**

```bash
claude mcp add --transport http weighlos https://api.weighlos.com/mcp
```

For the account tools, Claude Code opens the sign-in in the browser. Because Claude Code returns to an address on
`localhost`, the consent page shows a warning sentence about it.

### ChatGPT

1. Open ChatGPT in the browser, then "Plugins". Choose "+" and add a custom MCP server.
2. Name `Weighlos`, URL `https://api.weighlos.com/mcp`. Without an account, choose no authentication. For the account
   tools, choose "OAuth" or, if it is offered, "Mixed".
3. Confirm and create it as a plugin.
4. Install the plugin, start a new chat, type `@` and choose Weighlos.

Adding a custom MCP server works only in ChatGPT in the browser, and the menu names can change. Which ChatGPT plans
support it, and with which access, is described in OpenAI's
[Developer mode, apps and full MCP connectors in ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-apps-and-full-mcp-connectors-in-chatgpt-beta).
With read-only access, the tools that create or add something (`meal_plan`, `workout_plan`, `log_food`, `log_weight`)
may not be available.

If you connected Weighlos without sign-in before, remove it once and add it again with OAuth.

### Other MCP clients

Any client with the Streamable HTTP transport can use the tools without an account. The account tools need OAuth 2.1
(see [Authentication](#authentication)).

To try the server, the official MCP Inspector connects with transport "Streamable HTTP" and the URL:

```bash
npx @modelcontextprotocol/inspector --cli https://api.weighlos.com/mcp --transport http --method tools/list
npx @modelcontextprotocol/inspector --cli https://api.weighlos.com/mcp --transport http --method tools/call --tool-name lookup_food --tool-args-json '{"food":"croissant","language":"en"}'
```

## Authentication

The tools without an account need no sign-in, no OAuth and no cookies.

The account tools use OAuth 2.1 with Weighlos as the authorization server:

| | |
| --- | --- |
| Issuer | `https://api.weighlos.com` |
| Protected resource | `https://api.weighlos.com/mcp` |
| Resource metadata | `https://api.weighlos.com/.well-known/oauth-protected-resource/mcp` (also without `/mcp`) |
| Authorization server metadata | `https://api.weighlos.com/.well-known/oauth-authorization-server` |
| Endpoints | `/oauth/authorize`, `/oauth/token`, `/oauth/register`, `/oauth/revoke` |
| Grant types | `authorization_code` with PKCE (`S256`), `refresh_token` |
| Clients | public clients, no client secret (`token_endpoint_auth_methods_supported: ["none"]`) |
| Scope | `account` |
| Redirect URIs | `https` addresses, or `http` on `localhost`, `127.0.0.1` or `[::1]` |

**Client registration.** Weighlos supports client ID metadata documents (CIMD,
`client_id_metadata_document_supported: true`): a client uses the `https` address of its published metadata document
as its client ID. Claude, Claude Code and ChatGPT identify themselves this way. Other clients can also use dynamic
client registration at `/oauth/register`.

**Sign-in and consent.** The authorization endpoint opens a Weighlos page. You sign in with email and password or with
Google, Apple or Facebook, and agree on a consent page. The page names the program, what it may read (food diary with
calories and nutrients, weight and weight history, calorie goal, water and activity, plan) and what it may add (food
and drinks, weight), that this is health data, and that the data goes to the provider of the program, also outside the
EU, where it is not guaranteed to be protected as well as in the EU. Weighlos asks again for every new connection. Your
password is entered only on the Weighlos page, never in the chat.

**Tokens and connections.**

- An access token is valid for 1 hour. Refresh tokens are single-use; if a used refresh token comes back, the
  connection ends.
- A connection ends after 90 days without use, when the program revokes its token, or when the same program connects
  the same account again.
- Keys are stored only as hashes and are deleted when the connection ends.
- Calling an account tool without a valid token returns an authentication challenge (HTTP 401 with
  `WWW-Authenticate`), or a tool error that makes the program show its own connect button.

**Disconnect** in the Weighlos app under Settings › Connected AI assistants. It takes effect at once: the next call of
the program gets HTTP 401, and the program has to sign in and agree again. Deleting the Weighlos account ends all
connections.

## Privacy

The full text is in the Weighlos privacy policy:
[AI Assistants such as ChatGPT and Claude (MCP)](https://www.weighlos.app/privacy-policy#ai-assistants) (English) and
[KI-Assistenten wie ChatGPT und Claude (MCP)](https://www.weighlos.app/datenschutz#ki-assistenten) (German).

### Without an account

- No account, no sign-in, no cookies.
- For a calorie goal or a plan preview, the assistant sends the details you give it. Weighlos uses them only to
  calculate the answer.
- Weighlos does not store or log any question, meal text or body data. Errors are recorded only with the name of the
  tool and of the error.
- The server stores only daily counts: how often each tool was used on a day, per platform (ChatGPT, Claude or other).
  They are deleted after 183 days.
- The IP address is used only to limit the number of requests and is kept for at most 2 minutes. Like any web server,
  the server of api.weighlos.com (Google Cloud, Frankfurt data centre) writes every request to an access log with IP
  address, time, requested address and User-Agent; the log is deleted automatically after a limited period.
- For `estimate_meal`, Weighlos sends the meal text to the AI service that the app uses for estimates, Anthropic by
  default. No user ID is sent. A transfer to the USA is based on the standard contractual clauses of the European
  Commission.
- ChatGPT (OpenAI) and Claude (Anthropic) process the conversation under their own responsibility and their own terms.
- The "Continue in Weighlos" link contains only the platform, the channel, the campaign and the tool (UTM parameters).

### With a connected account

- When you ask about your data in the chat or log something there, it goes to the provider of the program: OpenAI for
  ChatGPT, Anthropic for Claude, or the provider of another program. The provider processes it under its own
  responsibility and terms, also in the USA. You choose this transfer when you agree on the consent page. Outside the
  EU, it is not guaranteed that your data is protected as well as in the EU.
- When you log food, the Weighlos AI estimates it from your text. The text goes to the AI service that the app uses for
  estimates, Anthropic by default: without your name, but with a pseudonymous identifier of your account (a keyed hash
  of the user ID). A transfer to the USA is based on the standard contractual clauses of the European Commission. If
  Weighlos asks a question before logging, the provisional estimate with your text stays on the server for at most 30
  minutes.
- What is logged through the connection is stored in your account like an entry from the app. It stays in your diary
  after you disconnect; you can change or delete it in the app.
- For every connection, Weighlos keeps a record of your consent (program, client ID, platform, redirect address, time
  of consent, version and language of the consent text, start, last use, end and reason) until the account is deleted.
- The sign-in page sets one technically necessary cookie for at most 30 minutes and no measurement or advertising
  cookies. For the Google, Apple and Facebook buttons, it loads the Firebase script from Google.
- Passwords, keys, meal texts and body data are written to no log. Sign-ins, consents and account requests are counted
  only as daily counts per platform, without reference to the account, and deleted after 183 days.

### Plans in the chat

The full text is in the section
[Plans in the chat](https://www.weighlos.app/privacy-policy#ai-assistants-plans) of the privacy policy.

- `meal_plan`, `workout_plan` and `sample_plan` need no account and use no account data, also with a connected account.
- Weighlos keeps a meal or workout plan for 30 days so that the link can show it: the plan itself with its name and
  short description, if it has them, its kind, the program, the language, the number of days, the day it was made and
  the last day of the link. It does not keep your name, account, IP address, User-Agent, time of day, age, height,
  weight, sex, allergies, dislikes, injured areas or cuisines. The code in the link is stored only as a hash.
- For the plan up to a goal weight, Weighlos keeps only its name and short description, if it has them, with the
  program, the language, the day it was made and the last day of the link. Goal weight and pace are encrypted in the
  link. After the 30 days, Weighlos deletes the name and the description.
- Anyone who has the link can view the plan and add it to their own account. The link is valid for 30 days.
- For a meal or workout plan, Weighlos sends your wishes (for example calories, diet, allergies, dislikes, level,
  equipment, injured areas) to the AI service that the app uses for plans, Anthropic by default. Your name, a user ID,
  age, height, weight and sex are not sent. A transfer to the USA is based on the standard contractual clauses of the
  European Commission. The plan up to a goal weight is calculated without AI.
- If your device does not open the link in the app, it runs through the link service Dub (weighlos.link), which also
  processes data in the USA. Browsers do not send the part after `#`, which holds the code, to Dub or to a website. Only
  if you tap Google Play on www.weighlos.app/plan does the code go to Google Play, which passes it to the app after the
  installation.

## Limits

- Weighlos is meant for adults (18 and over). `calorie_target` and the plan tools give no numbers and no plan to
  anyone under 18 or during pregnancy or breastfeeding. With a BMI below 18.5, there is no goal or plan for losing
  weight.
- Daily calorie goals never go below 800 kcal or below the basal metabolic rate, whichever is higher, and never more
  than 2,200 kcal below the estimated daily need.
- Pace: without a wish, `calorie_target` and `sample_plan`, and `meal_plan` when it calculates the daily calories,
  use 0.5 kg of weight loss per week. A wish counts up to 2 kg per week; a faster one is capped at 2 kg, and the answer
  says so. For gaining, the cap is 0.5 kg per week.
- `meal_plan`: no day below 800 kcal; with height and weight, also not below the basal metabolic rate and not more than
  2,200 kcal below the daily need. A lower wish is raised, and the answer says so. At most 5,000 kcal a day. With only
  the daily calories, BMI and basal metabolic rate cannot be checked.
- With a BMI of 35 or more, the answers on losing weight add that medical support makes sense.
- Text length: `lookup_food` up to 100 characters, `estimate_meal` up to 300, `log_food` up to 500.
- `estimate_meal` uses a daily budget of AI estimates for all users together. When it is used up, the answer comes from
  the Weighlos catalogue and the total is only rough.
- `meal_plan` and `workout_plan`: 1 to 7 days, the answer comes within 45 seconds, and there is a daily number of AI
  plans for all users together. Every call makes a new plan. Keto and paleo meal plans may be available only in the app.
- Account tools: logging and reading work for today and the 6 days before. `log_food` and `log_weight` only add, never
  change or delete. `log_weight` never replaces a weigh-in and saves a weight far from the last one only after
  confirmation. The same food within 2 minutes is added again only on request. `log_food` counts towards the AI
  allowance of the account and may ask up to three questions before it logs.
- Requests are limited per IP address and, for the account tools, per account. Above the limit, the server answers
  "too many requests".

## Examples

- [Nutrition facts and meal estimates](examples/nutrition-facts-and-meal-estimates.md) (`lookup_food`, `estimate_meal`)
- [Calorie goal and plan preview](examples/calorie-goal-and-plan-preview.md) (`calorie_target`, `sample_plan`)
- [Meal and workout plans](examples/meal-and-workout-plans.md) (`meal_plan`, `workout_plan`)
- [Your account in the chat](examples/account.md) (`log_food`, `log_weight`, `today_summary`, `week_progress`, `current_plan`)

## Support

Questions about Weighlos and this server: [info@weighlos.com](mailto:info@weighlos.com). Contact details:
[www.weighlos.app/impressum](https://www.weighlos.app/impressum).

More about Weighlos in ChatGPT and Claude: [www.weighlos.app/ki-assistenten](https://www.weighlos.app/ki-assistenten)
(German).

## About this repository

This repository is owned by MakeNative. The Weighlos app and the Weighlos MCP server belong to Weighlos
(Weighlos UG (haftungsbeschränkt)).

The documentation, examples and schemas in this repository are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([LICENSE](LICENSE)).

[`server.json`](server.json) describes the server in the format of the official MCP registry.
