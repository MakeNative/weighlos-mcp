# Your account in the chat

Tools: [`log_food`](../tools/log_food.json), [`log_weight`](../tools/log_weight.json),
[`today_summary`](../tools/today_summary.json), [`week_progress`](../tools/week_progress.json),
[`current_plan`](../tools/current_plan.json). These tools need a connected Weighlos account; see the
[README](../README.md#authentication). Water, diary changes, workouts, fixed activities, settings, own exercises and
dishes and changes to your plans are in [Changing your account in the chat](account-changes.md).

The answers below show the format of the server's text, with placeholders in angle brackets instead of real account
data.

## Connecting

**User:** How does my day look?

**Assistant calls** `today_summary`. Without a connection, Weighlos answers that the account has to be connected, and
the program shows its own button to connect; in Claude it is "Connect".

The button opens the Weighlos sign-in page in the browser: email and password, or Google, Apple or Facebook. Then comes
the consent page with what the program may read and add. After "Agree and connect", you are back in the chat and can
ask again.

## Logging food

**User:** For breakfast I had two slices of wholegrain bread with Gouda and a coffee with milk.

**Assistant calls** `log_food`:

```json
{
  "text": "two slices of wholegrain bread with Gouda and a coffee with milk",
  "meal": "breakfast",
  "language": "en"
}
```

**Weighlos answers** in this format:

```text
Logged as breakfast for today: <dish>, about <kcal> kcal (<protein> protein, <carbs> carbs, <fat> fat).
…
```

The entry appears in the diary of the app as a dish with its ingredients, the next time the app opens. The calories
always come from the Weighlos estimate, as in the app.

When the estimate is uncertain, nothing is logged yet. Weighlos answers with a provisional estimate ("Provisionally
about <kcal> kcal. Nothing logged yet.") and up to three questions with answer choices. The assistant asks you, then
calls `log_food` again with `pending_id` and `answers`, or with `as_is: true` to log the provisional estimate unchanged.

Without `meal`, the time of day decides for today, and earlier days get `snack`. With `date`, you can log for one of the
6 days before today. If the same food comes again within 2 minutes, Weighlos asks first: "That was just logged. Should
it go in a second time?"

## Logging a weigh-in

**User:** Log my weight for today: *(she gives her weight)*.

**Assistant calls** `log_weight` with `weight` and, if she named it, `unit` (`kg`, `lb` or `st`). Without a unit, the
unit set in the Weighlos app applies.

Weighlos saves it only if the day has no weigh-in yet, and answers with the change since the last weigh-in and the
distance to the goal weight. If the day already has one, Weighlos keeps it and says that it can be changed in the app.
If the weight is far from the last weigh-in, Weighlos does not save it and asks whether number and unit are right; the
assistant then calls again with `confirmed: true`.

## Reading the day, the week and the plan

**User:** How does my day look?

**Assistant calls** `today_summary`. **Weighlos answers** in this format:

```text
<kcal> kcal eaten.
Daily goal <kcal> kcal plus <kcal> kcal activity, so <kcal> kcal left.
Protein <g> g, carbs <g> g, fat <g> g.
Water <liters> of <liters> liters.
<activity and steps>
Entries:
- breakfast: <dish>, <kcal> kcal
- lunch: <dish>, <kcal> kcal
```

**User:** How did my week go?

**Assistant calls** `week_progress`. **Weighlos answers** in this format:

```text
Last 7 days: logged on <n> days, <n> of them within the goal (today is still running), on average <kcal> kcal with a goal of <kcal> kcal.
…
```

**User:** Where am I in my plan?

**Assistant calls** `current_plan`. Weighlos answers with the name of the plan, the phase and week, the daily calorie
goal and weekly pace, this week's goals with their progress, and the goal weight with the expected date. It also says
when the plan is paused or finished.

`today_summary` reads today or one of the 6 days before; for older days, the answer points to the app.
