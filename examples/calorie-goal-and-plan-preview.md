# Calorie goal and plan preview

Tools: [`calorie_target`](../tools/calorie_target.json), [`sample_plan`](../tools/sample_plan.json). No account needed.

Both tools need age, height and weight. The person in these examples is made up. Their height and weight are left out
here; in the calls, the assistant sends them as `height_cm` and `weight_kg`. The answers are real answers of the server
on 10 December 2026, shortened where marked with "…". The calls came from a test client, so the links carry
`utm_source=other`.

## Daily calorie goal

**User:** I'm a 35-year-old woman and I do about 90 minutes of sport a week. How many calories should I eat per day?
*(In the same message she gives her height and weight.)*

**Assistant calls** `calorie_target` with `age_years: 35`, `sex: "female"`, `sport_minutes_per_week: 90`,
`language: "en"`, and `height_cm` and `weight_kg` as given. Without `goal` and `pace_kg_per_week`, Weighlos uses its
defaults and says so in the answer.

**Weighlos answers** (shortened):

```text
Basal metabolic rate about 1,530 kcal, daily need about 2,110 kcal (lightly active, 1 to under 2.5 h of sport per week).
Daily goal 1,550 kcal …
BMI 29.1.
Assumed: …
Weighlos is not a medical device. The values are estimates for healthy adults. …
[Continue in Weighlos](https://www.weighlos.app/?utm_source=other&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=calorie_target)
```

**Assistant:** Your basal metabolic rate is about 1,530 kcal, and with your sport you need about 2,110 kcal a day.
Weighlos suggests a daily goal of 1,550 kcal. These are estimates for healthy adults.

## A pace above the limit

**User:** And if I want to lose 3 kg a week?

**Assistant calls** `calorie_target` with the same details and `pace_kg_per_week: 3`.

**Weighlos answers** (shortened):

```text
Basal metabolic rate about 1,530 kcal, daily need about 2,110 kcal (lightly active, 1 to under 2.5 h of sport per week).
Daily goal 1,534 kcal.
BMI 29.1.
Losing more than 2 kg per week is not safe, so Weighlos uses 2 kg per week.
The daily goal is at the lower limit of 1,534 kcal: Weighlos never goes below 800 kcal or below the basal metabolic rate. …
Weighlos is not a medical device. The values are estimates for healthy adults. …
[Continue in Weighlos](https://www.weighlos.app/?utm_source=other&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=calorie_target)
```

**Assistant:** Weighlos calculates with at most 2 kg per week. Your daily goal stays at 1,534 kcal, your basal
metabolic rate, because Weighlos never plans below it.

A goal is also never more than 2,200 kcal below the daily need. For gaining weight, the pace is capped at 0.5 kg per
week.

## Plan preview up to a goal weight

**User:** What would a plan up to my goal weight look like? *(She gives her goal weight.)*

**Assistant calls** `sample_plan` with `age_years: 35`, `sex: "female"`, `language: "en"`, and `height_cm`,
`weight_kg` and `target_weight_kg` as given.

**Weighlos answers** (shortened):

```text
…

1. Getting started (2 weeks): 1,550 kcal a day, … Weekly goals: log everything on 5 days, weigh in once a week, reach the water goal on 5 days. …
2. Main phase (20 weeks): 1,534 kcal a day, … Weekly goals: stay within the calorie goal on 5 days, exercise twice a week. …
3. Keep going (12 weeks): 1,534 kcal a day, … Weekly goals: stay within the calorie goal on 5 days, enough protein on 5 days, exercise three times a week. …

… expected early August 2027.
…
This is a preview; nothing is saved.
The daily goal is at the lower limit of 1,534 kcal: Weighlos never goes below 800 kcal or below the basal metabolic rate. …
Weighlos is not a medical device. The values are estimates for healthy adults. …

[Add to Weighlos](https://weighlos.link/app/Plan?utm_source=other&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=sample_plan#wls_<code>)
```

**Assistant:** Weighlos suggests three phases over 34 weeks: two weeks to get started, a main phase of 20 weeks and 12
weeks to keep going, with weekly goals such as logging everything on 5 days. Weighlos estimates the goal date at early
August 2027. From the main phase on, the daily goal is 1,534 kcal, because Weighlos never plans below your basal
metabolic rate. Tap "Add to Weighlos" to see the plan in the app.

The link opens the plan in the app; goal weight and pace are encrypted in it. Without a goal weight, the preview shows
the first 12 weeks.

If the assistant also sends `plan_name` and `plan_description`, the answer starts with the name, and the note reads
"This is a preview; Weighlos keeps only the name and description for 30 days." See
[Plan names](../README.md#plan-names).

## When Weighlos gives no numbers

**User:** I'm pregnant. How many calories should I eat per day? *(She gives age, height and weight.)*

**Assistant calls** `calorie_target` with her details and `pregnant_or_breastfeeding: true`.

**Weighlos answers:**

```text
Questions about calories and weight during pregnancy or breastfeeding are best discussed with your midwife or a medical professional.
```

The answer has no numbers and no link. `calorie_target`, `sample_plan`, `meal_plan` and `workout_plan` also give no
numbers and no plan for anyone under 18, and `sample_plan` gives no plan with a BMI below 18.5.
