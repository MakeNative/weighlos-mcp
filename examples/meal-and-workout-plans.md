# Meal and workout plans

Tools: [`meal_plan`](../tools/meal_plan.json), [`workout_plan`](../tools/workout_plan.json). No account needed.

Every call makes a new plan with the Weighlos AI. The answers below therefore show the format of the server's text, with
placeholders in angle brackets instead of a real plan.

## A meal plan

**User:** I'm 35. Make me a vegetarian meal plan for 3 days with 1,800 kcal, without nuts, with a snack.

**Assistant calls** `meal_plan`, with a name and a short description for the plan:

```json
{
  "age_years": 35,
  "days": 3,
  "daily_kcal": 1800,
  "diet": "vegetarian",
  "allergies": ["nuts"],
  "meals": ["breakfast", "lunch", "dinner", "snack"],
  "language": "en",
  "plan_name": "Green and nut-free",
  "plan_description": "Three vegetarian days without nuts, each with a snack."
}
```

**Weighlos answers** in this format:

```text
Green and nut-free
Meal plan for 3 days, vegetarian, without nuts:

Day 1: <kcal> kcal, <protein> g protein
- Breakfast: <dish>, <kcal> kcal, <protein> g protein, <minutes> min
- Lunch: <dish>, …
- Dinner: <dish>, …
- Snack: <dish>, …

Day 2: …

Day 3: …

Traces of allergens cannot be ruled out.
Weighlos is not a medical device. The values are estimates for healthy adults. …

[Add to Weighlos](https://weighlos.link/app/Plan?utm_source=claude&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=meal_plan#wlm_<code>)
```

The structured result also has the name, the description and the ingredients of every dish. The dishes come from the
Weighlos recipe catalogue; when none fits, the Weighlos AI writes one (at most 4 per plan).

**Assistant:** Here is your vegetarian plan for 3 days without nuts … Tap "Add to Weighlos" to see it in the app and add
it to your account.

Good to know:

- The age is required, and either `daily_kcal` or `height_cm` and `weight_kg`. With height and weight, Weighlos
  calculates the daily calories from height, weight, sex, sport and goal.
- Without wishes, the plan has 7 days with breakfast, lunch and dinner and a standard diet. A plan needs at least two
  main meals.
- No day goes below 800 kcal. With height and weight, no day goes below the basal metabolic rate or more than
  2,200 kcal below the daily need either. If the wish is lower, Weighlos raises it and says so in the answer.
- `plan_name` and `plan_description` are optional. Without `plan_name`, the answer has no name line. A name or
  description that does not pass the check of Weighlos is left out; see [Plan names](../README.md#plan-names).
- Allergies and dislikes: at most 10 each, each up to 40 characters. With allergies, and for a gluten-free or
  dairy-free plan, the answer adds: "Traces of allergens cannot be ruled out."
- Keto and paleo may be planned only in the app; the answer then says so.
- Weighlos keeps the plan with its name and description for 30 days without personal data. Allergies and dislikes are
  not kept.

## A workout plan

**User:** I'm 35 and a beginner, I have a yoga mat and 40 minutes. Make me a workout plan for one week.

**Assistant calls** `workout_plan`:

```json
{
  "age_years": 35,
  "level": "beginner",
  "equipment": ["yoga_mat"],
  "minutes_per_session": 40,
  "language": "en"
}
```

**Weighlos answers** in this format:

```text
<plan name>
<short description>
Workout plan for 7 days, 3 sessions of 40 minutes, beginner, yoga mat:

- Day <n>, <day name>: <exercise> <sets and repetitions or seconds>, …
- Day <n>, <day name>: …
- Day <n>, <day name>: …
- Days <n>, <n>, <n> and <n>: rest days

Assumed: 3 sessions; general fitness.
Weighlos is not a medical device. The values are estimates for healthy adults. …

[Add to Weighlos](https://weighlos.link/app/Plan?utm_source=claude&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=workout_plan#wlw_<code>)
```

**Assistant:** Here is your week: three sessions of 40 minutes for beginners with your yoga mat … Tap "Add to Weighlos"
to take it over in the app.

Good to know:

- The age is required. Without wishes, the plan has 7 days with 3 sessions of 45 minutes for beginners (4 from
  intermediate on), general fitness, at home without equipment.
- At most 4 sessions in 7 days for beginners and 6 for everyone else, so that a rest day remains. 10 to 120 minutes per
  session, for beginners at most 90.
- The Weighlos AI names the plan and its training days and writes the short description. Weighlos checks these texts
  like the plan names from the chat; without a name that passes, the plan is called "7-Day Workout Plan", and a day
  without a name gets its focus, such as "full body".
- Days have numbers instead of weekdays, and there are no starting weights.
- With `injured_areas`, Weighlos leaves out exercises that strain them.

## When there is no plan

- If the daily number of AI plans for all users is used up, the answer is: "All plans for today have been taken. New
  ones are available after midnight (German time)."
- If a workout plan takes too long: "This is taking too long right now, please try again in a moment." For a meal plan
  that takes too long, Weighlos fills the plan with the best matching dishes from the catalogue.
- For anyone under 18, during pregnancy or breastfeeding, and for a meal plan with the goal `lose` and a BMI below
  18.5, there is no plan and no link.

## The "Add to Weighlos" link

The link is valid for 30 days. Anyone who has it can view the plan and add it to their own Weighlos account. Adding it
takes the plan over as an ordinary plan of the account, with its name and description when the app has the language of
the plan. The code after `#` is stored on the server only as a hash.
