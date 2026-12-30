# Changing your account in the chat

Tools: [`save_plan`](../tools/save_plan.json), [`read_plan`](../tools/read_plan.json),
[`change_plan`](../tools/change_plan.json), [`set_fixed_activity`](../tools/set_fixed_activity.json),
[`log_water`](../tools/log_water.json), [`change_diary`](../tools/change_diary.json),
[`log_workout`](../tools/log_workout.json), [`change_workout_log`](../tools/change_workout_log.json),
[`read_profile`](../tools/read_profile.json), [`change_profile`](../tools/change_profile.json),
[`read_own_items`](../tools/read_own_items.json), [`save_own_item`](../tools/save_own_item.json). These tools need a
connected Weighlos account; see the [README](../README.md#authentication). Reading and logging food and weight is in
[Your account in the chat](account.md).

These are examples, not recordings. The calls use the argument names of the schemas in [`tools/`](../tools/). The
answers show the real shape of the server's `status` and its fields, with placeholders in angle brackets instead of
account data; the wording of the text differs by language and over time.

## Adding something saves at once

**User:** I just drank 500 ml of water.

**Assistant calls** `log_water`:

```json
{
  "amount": 500,
  "unit": "ml",
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"`, `added_l` and `water_l`, the new total of today. If the same call comes
again within 2 minutes, the answer is `status: "duplicate"`; the assistant adds the water again only when you want it,
with `add_again: true`.

Without a question, Weighlos also saves: food, a weigh-in for a day that has none, a workout or another sport, a plan when
none of its kind runs, a fixed activity that replaces no other, a new allergy, dislike or injured body area, and an own
exercise or dish.

## Changing or deleting: first a question, then a yes

Everything that changes, replaces or deletes what already exists works in two calls. The first call saves nothing.

**User:** The muesli this morning had only 300 kcal, change that.

The assistant reads the day with `today_summary` to get the number and the name of the entry. Then it calls
`change_diary`:

```json
{
  "what": "food",
  "action": "change",
  "number": 2,
  "name": "Muesli",
  "new_kcal": 300,
  "language": "en"
}
```

**Weighlos answers** with `status: "needs_confirmation"`, a question with before and after, and a `confirmation`:

```text
Change "<muesli>" from <kcal> kcal to 300 kcal? Nothing is saved yet.
```

The assistant shows you this question. Only after you say yes does it call again with the same values and the
confirmation:

```json
{
  "what": "food",
  "action": "change",
  "number": 2,
  "name": "Muesli",
  "new_kcal": 300,
  "confirmation": "<confirmation from the last answer>",
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"`. If the day, the entry or the content no longer fit the question, Weighlos
asks again instead of saving. Weighlos cannot see whether you said yes: the chat program has to ask you.

**User:** Delete the apple I logged yesterday.

Same two steps with `"what": "food"`, `"action": "delete"`, the `date` of yesterday and the `number` and `name` of the
entry. A deleted entry is gone, as in the app. If no entry or several entries fit, the answer is
`status: "needs_choice"` and lists the entries of that day. `change_diary` also corrects or deletes a weigh-in
(`"what": "weight"`) and sets today's water total anew (`"what": "water"`, `"action": "change"`, `new_amount` with
`unit`).

## Logging a workout

**User:** I did today's workout, squats 3 × 8 with 60 kg, the rest as planned.

**Assistant calls** `log_workout`:

```json
{
  "exercises": [
    { "exercise": "Squats", "sets": 3, "reps": 8, "weight_kg": 60 }
  ],
  "rest_as_planned": true,
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"` and what was ticked off. Without `exercises`, the whole session of the
running workout plan counts as done as planned. Values are sent only when you named them.

**User:** I went swimming for 40 minutes today.

```json
{
  "sport": "Swimming",
  "minutes": 40,
  "language": "en"
}
```

Weighlos works out the calories if you name none. `log_workout` never changes what is already logged.

## Changing logged training

**User:** What did I train yesterday, and with which weights?

**Assistant calls** `change_workout_log` with only `action` and `date`. This changes nothing; the answer shows what was
logged that day, with sets and weights, and numbers every exercise:

```json
{
  "action": "change",
  "date": "<yesterday, YYYY-MM-DD>",
  "language": "en"
}
```

**User:** For the squats it was 65 kg.

```json
{
  "action": "change",
  "date": "<yesterday, YYYY-MM-DD>",
  "exercises": [
    { "exercise": "Squats", "weight_kg": 65 }
  ],
  "language": "en"
}
```

**Weighlos answers** with `status: "needs_confirmation"` and the question; after your yes, the assistant sends the same
call with `confirmation`. With `"action": "delete"`, the call deletes the named exercises, a sport entry (`number` or
`sport`) or, with none of them, the whole session; deleting a whole session also deletes its results and the sport entry
that belongs to it.

## A fixed activity

**User:** I dance salsa every Wednesday at 8:30 pm. Add that as a fixed activity.

**Assistant calls** `set_fixed_activity`:

```json
{
  "action": "add",
  "activity": "Salsa",
  "weekdays": ["wednesday"],
  "start_time": "20:30",
  "duration_minutes": 90,
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"`. The activity then stands in the workout plan. Adding saves at once, unless
the new activity would replace another one at the same time. Changing and removing ask first:

```json
{
  "action": "change",
  "activity": "Salsa",
  "weekdays": ["wednesday"],
  "start_time": "20:30",
  "new_values": { "start_time": "19:30" },
  "language": "en"
}
```

The answer is `status: "needs_confirmation"` with a question and a `confirmation`; the second call sends the same values
and the confirmation. An account has at most 10 fixed activities. Activities that come from the calendar of the phone
cannot be changed in the chat, and the answers show them without a title.

## The running plan

**User:** What is in my workout plan this week?

**Assistant calls** `read_plan` with `kind: "workout"` (or `"meal"`); `date` can name any day of the wanted week.
**Weighlos answers** with `status: "plan"`: the days, dishes with kcal or exercises with sets, repetitions, times and
weights, the fixed activities and what is ticked off. Without a running plan of that kind, the status is `none`.

**User:** Make the squats 12 reps tomorrow.

**Assistant calls** `change_plan`:

```json
{
  "kind": "workout",
  "changes": [
    { "action": "set_values", "date": "<tomorrow, YYYY-MM-DD>", "item": "Squats", "reps": 12 }
  ],
  "language": "en"
}
```

**Weighlos answers** with `status: "needs_confirmation"`, every change with before and after, and a `confirmation`.
After your yes, the same call with `confirmation` saves it. A call takes up to 20 changes; each applies to one day, to the
rest of the week (`"date": "week"`) or to all weeks (`"date": "all_weeks"`), never to anything in the past or already
ticked off. `swap`, `add` and `remove` work with dishes and exercises that Weighlos knows, plus your own; `easier` and
`harder` make the workout plan easier or harder by 10, 20 or 30 % (`amount`).

**User:** Add that plan to my Weighlos account.

After `meal_plan`, `workout_plan` or `sample_plan`, the assistant calls `save_plan` with the link of that plan from the
answer (or its code):

```json
{
  "plan": "<the url of the plan_link from the answer that made the plan>",
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"` and what it adjusted to the account. If a plan of the same kind already
runs, the answer is `status: "needs_confirmation"` and names it; only after you agreed does the assistant call again
with `"replace_running_plan": true`. A plan that the assistant wrote itself in the chat cannot be saved.

## Your settings

**User:** What are my way of eating and my daily goal?

**Assistant calls** `read_profile` (only `language`). **Weighlos answers** with the daily calorie goal, way of eating with
its focuses, allergies, dislikes and injured body areas. It shows no age, height, pregnancy or illness.

**User:** My left knee is injured. Add that.

**Assistant calls** `change_profile`:

```json
{
  "add_injured_areas": ["left knee"],
  "language": "en"
}
```

Adding an allergy, a dislike or an injured area saves at once (`status: "saved"`).

**User:** Set my daily goal to 1,900 kcal.

```json
{
  "calorie_goal_kcal": 1900,
  "language": "en"
}
```

The daily goal, the way of eating, the focuses and every removal ask first: `status: "needs_confirmation"`, then the same
call with `confirmation`. The health limits of the app apply; if the goal does not fit the account, the answer says so
without naming the reason (`status: "not_possible"`).

## Own exercises and dishes

**User:** Which dishes have I saved?

**Assistant calls** `read_own_items` with `"kind": "dish"` (without `kind`, both kinds). A part of a name is enough for
`name`.

**User:** Save my lentil soup as a dish, 4 portions: 400 g lentils, 3 carrots, 1 onion.

**Assistant calls** `save_own_item`:

```json
{
  "action": "create",
  "kind": "dish",
  "name": "Lentil soup",
  "portions": 4,
  "ingredients": ["400 g lentils", "3 carrots", "1 onion"],
  "language": "en"
}
```

**Weighlos answers** with `status: "saved"`. Without `kcal_per_portion`, the Weighlos AI estimates the values per
portion, which counts towards the AI allowance of the account. The dish appears among the saved dishes in the app.
Own dishes can only be created in the chat; changing and deleting them works in the app.

**User:** Create the exercise "Door frame stretch", 3 sets of 40 seconds.

```json
{
  "action": "create",
  "kind": "exercise",
  "name": "Door frame stretch",
  "format": "hold",
  "sets": 3,
  "seconds": 40,
  "language": "en"
}
```

The new exercise gets into the plan with `change_plan` (a change with `"action": "add"`).
Changing or deleting an own exercise (`"action": "change"` or `"delete"`) asks first. Deleting takes the exercise out of
all plans and deletes its logged results; the sport entries stay, and it cannot be undone.
