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
diary, your weigh-ins, your running plans and your settings. With the account, the assistant can also add, change and
delete entries, after a question where something that exists is changed (see
[With a connected account](#with-a-connected-account)).

| | |
| --- | --- |
| Endpoint | `https://api.weighlos.com/mcp` |
| Transport | Streamable HTTP, stateless, JSON responses |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Languages | 13 languages: set `language` to `de`, `en`, `fr`, `es`, `it`, `nl`, `pl`, `pt`, `sv`, `da`, `fi`, `nb` or `cs`; other languages get English |
| Units | Metric inputs (kg, cm, g); `log_weight` also takes lb and st, `log_water` takes l, ml and fl_oz, `change_diary` takes the units of the entry |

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
| [`today_summary`](tools/today_summary.json) | Reads one day: calories eaten and left, nutrients, water, activity, the day's weight and the diary entries with number and time | **yes** |
| [`week_progress`](tools/week_progress.json) | Reads the last 7 days: logged days, days within the calorie goal, average calories and weigh-ins | **yes** |
| [`current_plan`](tools/current_plan.json) | Reads the current plan: phase and week, daily goal, this week's goals and the goal weight with the expected date | **yes** |
| [`save_plan`](tools/save_plan.json) | Adds a meal, workout or weight-loss plan that Weighlos made in a chat to the account; a running plan of the same kind is replaced only after a yes | **yes** |
| [`read_plan`](tools/read_plan.json) | Reads the running meal or workout plan: one plan week with dishes and kcal or exercises with sets, repetitions, times and weights, fixed activities and what is ticked off | **yes** |
| [`change_plan`](tools/change_plan.json) | Changes the running meal or workout plan: swaps, adds and removes dishes and exercises, sets the values of an exercise, makes the workout plan easier or harder; asks first, saves after a yes | **yes** |
| [`set_fixed_activity`](tools/set_fixed_activity.json) | Adds, changes or removes a weekly fixed activity such as a dance class, which then stands in the workout plan; adding saves at once, the rest asks first | **yes** |
| [`log_water`](tools/log_water.json) | Adds water drunk today and returns the new total of the day | **yes** |
| [`change_diary`](tools/change_diary.json) | Corrects or deletes one food entry or weigh-in, or sets today's water total anew; asks first | **yes** |
| [`log_workout`](tools/log_workout.json) | Ticks off the session of the running workout plan, with sets, repetitions and weights if named, or logs another sport | **yes** |
| [`change_workout_log`](tools/change_workout_log.json) | Corrects or deletes logged training and sport entries, and shows what was logged on a day; asks first | **yes** |
| [`read_profile`](tools/read_profile.json) | Reads the daily calorie goal, way of eating, allergies, dislikes and injured body areas | **yes** |
| [`change_profile`](tools/change_profile.json) | Changes these settings; a new allergy, dislike or injured area saves at once, everything else asks first | **yes** |
| [`read_own_items`](tools/read_own_items.json) | Reads the person's own exercises and saved own dishes | **yes** |
| [`save_own_item`](tools/save_own_item.json) | Creates an own exercise or an own dish; changing or deleting an own exercise asks first, own dishes can only be created here | **yes** |

Under a plan from `meal_plan`, `workout_plan` or `sample_plan`, an "Add to Weighlos" link opens the plan in the app, or
on our website when the app is not installed. Answers from `lookup_food`, `estimate_meal` and `calorie_target` end with a
"Continue in Weighlos" link to www.weighlos.app, also when nothing was found; so does a plan request that ends without a
plan. Refusals for safety reasons (under 18, pregnancy or breastfeeding) and answers of the account tools have no link.

Notice about our own promotion: results of lookup_food, estimate_meal and calorie_target end with a "Continue in Weighlos" link to www.weighlos.app, and plans from meal_plan, workout_plan and sample_plan end with an "Add to Weighlos" link that opens the plan in the Weighlos app, or on our website when the app is not installed. These links promote our own app, which also offers a paid subscription. Results carry no affiliate links and no third-party ads.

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
| `log_food`, `log_water`, `log_workout` | false | false | false | false | `oauth2`, scope `account` |
| `log_weight` | false | false | true | false | `oauth2`, scope `account` |
| `today_summary`, `week_progress`, `current_plan`, `read_plan`, `read_profile`, `read_own_items` | true | false | true | false | `oauth2`, scope `account` |
| `save_plan`, `change_plan`, `set_fixed_activity`, `change_diary`, `change_workout_log`, `change_profile`, `save_own_item` | false | true | true | false | `oauth2`, scope `account` |

`meal_plan` and `workout_plan` are not read-only because each call creates one new anonymous plan record, and
`sample_plan` because it may keep a name and a description for its link. None of them changes or deletes anything.
`log_food`, `log_weight`, `log_water` and `log_workout` only add entries and never change or delete one. The seven tools
with `destructiveHint` true can replace, change or delete what is already in the account (a running plan, a diary
entry, a weigh-in, logged training, a setting, an own exercise); they do it only after a question that shows before and
after, and the answer to it carries a `confirmation` that the assistant sends back with the same values (see
[With a connected account](#with-a-connected-account)). `save_plan`, `set_fixed_activity`, `change_profile` and
`save_own_item` also save at once what only adds something.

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
With read-only access, the tools that are not read-only (`meal_plan`, `workout_plan`, `log_food`, `log_weight` and the
other account tools that add, change or delete something) may not be available.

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
calories and nutrients, weight and weight history, calorie goal, water and activity with the sets, repetitions and
weights of your sessions, weight-loss plan, running meal and workout plan with its fixed activities, way of eating,
allergies, dislikes, injured body areas, own exercises and dishes) and what it may add, change and delete (food, drinks
and water in the diary, weight, training and other sport, plans from the chat, the running meal and workout plan and the
fixed activities, calorie goal, way of eating, allergies, dislikes and injured body areas, own exercises and dishes),
that this is health data, and that the data goes to the provider of the program, also outside the EU, where it is not
guaranteed to be protected as well as in the EU. The page does not promise a question before every change, because some
things are saved at once (see [With a connected account](#with-a-connected-account)). Weighlos asks again for every
new connection. Your
password is entered only on the Weighlos page, never in the chat.

**Tokens and connections.**

- An access token is valid for 1 hour. Refresh tokens are single-use; if a used refresh token comes back, the
  connection ends.
- A connection ends after 90 days without use, when the program revokes its token, or when the same program connects
  the same account again.
- Connections made with an earlier version of the consent text have all tools, also the newer ones, without agreeing
  again or signing out. The server does not read the stored version of the text when it answers a call.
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
  of the user ID). The same holds for the name and ingredients of an own dish that `save_own_item` creates without
  calories per portion. A transfer to the USA is based on the standard contractual clauses of the European Commission.
  If Weighlos asks a question before logging, the provisional estimate with your text stays on the server for at most
  30 minutes. Own exercises, water, training and settings go to no AI service of Weighlos.
- What the assistant **reads**: your diary entries of a day with their numbers and times, your weigh-ins, calorie goal,
  water, activity, your weight-loss plan and your running meal and workout plan with dishes, exercises, fixed
  activities and what is ticked off, the sets, repetitions, times and weights of logged training, your daily calorie
  goal, way of eating, allergies, dislikes and injured body areas, and your own exercises and dishes. Of fixed
  activities from your calendar it sees only weekday, time and duration, never the title. It never sees pregnancy,
  eating disorders, illnesses or what the trainer has remembered about you, and `read_profile` shows no age or height.
- What the assistant **writes**: food and drinks, a weigh-in for a day that has none, water of today, training and other
  sport, plans from the chat, fixed activities, new allergies, dislikes and injured body areas, and own exercises and
  dishes. These are saved at once, as an entry from the app.
- What the assistant **changes and deletes**: diary entries, weigh-ins, the water total of today, logged training and
  sport entries, the running meal and workout plan, fixed activities, a running plan of the same kind that `save_plan`
  replaces, the calorie goal, way of eating and focuses, removed allergies, dislikes and injured areas, and own
  exercises (a deleted own exercise leaves all plans and takes its logged results with it; sport entries stay). Own
  dishes can be changed and deleted only in the app. Deleted things are gone, as in the app.
- **Confirmation.** For everything that changes, replaces or deletes what already exists, and for the calorie goal and
  the way of eating, the first call saves nothing. The answer holds a question that shows before and after and a
  `confirmation`; the assistant has to show you the question and call again with the confirmation only after you
  agreed. Weighlos cannot check that you said yes: the chat program does. The second call is saved only if the
  question still fits the account, the day and the content.
- What is logged or changed through the connection is stored in your account like an entry from the app. It stays in
  your diary after you disconnect; you can change or delete it in the app.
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
  With one, the answer only adds a sentence that the assistant can add the plan to the account (`save_hint`).
- `save_plan` takes the link or the code of such a plan and adds it to your account like the app does; it keeps nothing
  new on the server. A plan that the assistant wrote itself in the chat cannot be saved.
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
- Account tools: food, weight, training and other sport work for today and the 6 days before; water only for today.
  `log_food`, `log_weight`, `log_water` and `log_workout` only add, never change or delete. `log_weight` never replaces
  a weigh-in and saves a weight far from the last one only after confirmation. The same food, the same amount of water
  or the same sport within 2 minutes is added again only on request. `log_food` counts towards the AI allowance of the
  account and may ask up to three questions before it logs; `save_own_item` counts towards it when it estimates an own
  dish.
- Changing and deleting: `change_plan`, `set_fixed_activity` (except adding), `change_diary`, `change_workout_log`,
  `save_own_item` (change and delete of an exercise) and `change_profile` (except adding an allergy, dislike or injured
  area) ask first and save only with the `confirmation`. One call of `change_plan` takes up to 20 changes, `change_diary`
  one entry.
- Per account: at most 10 fixed activities, 30 allergies and 30 dislikes. `log_water` takes 50 ml to 5 l per call.
  `read_own_items` shows at most 20 of each kind.
- The calorie goal in `change_profile` and the changes of `change_plan` keep the health limits of the app. If something
  does not fit the settings of the account, the answer says so without naming the reason (an injury, an illness, an
  allergy).
- Requests are limited per IP address and, for the account tools, per account. Above the limit, the server answers
  "too many requests".

## Examples

- [Nutrition facts and meal estimates](examples/nutrition-facts-and-meal-estimates.md) (`lookup_food`, `estimate_meal`)
- [Calorie goal and plan preview](examples/calorie-goal-and-plan-preview.md) (`calorie_target`, `sample_plan`)
- [Meal and workout plans](examples/meal-and-workout-plans.md) (`meal_plan`, `workout_plan`)
- [Your account in the chat](examples/account.md) (`log_food`, `log_weight`, `today_summary`, `week_progress`, `current_plan`)
- [Changing your account in the chat](examples/account-changes.md) (`save_plan`, `read_plan`, `change_plan`, `set_fixed_activity`, `log_water`, `change_diary`, `log_workout`, `change_workout_log`, `read_profile`, `change_profile`, `read_own_items`, `save_own_item`)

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
