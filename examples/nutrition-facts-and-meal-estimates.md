# Nutrition facts and meal estimates

Tools: [`lookup_food`](../tools/lookup_food.json), [`estimate_meal`](../tools/estimate_meal.json). No account needed.

The answers below are real answers of the server on 10 December 2026. Catalogue values can change, and an AI estimate
can differ from call to call. The calls came from a test client, so the links carry `utm_source=other`; from ChatGPT or
Claude they carry `chatgpt` or `claude`.

## A food from the catalogue (German)

**User:** Wie viele Kalorien haben 50 g Haferflocken?

**Assistant calls** `lookup_food`:

```json
{ "food": "Haferflocken", "amount": 50, "language": "de" }
```

**Weighlos answers** (the line with other matches is shortened):

```text
Haferflocken
Je 100 g: 381 kcal, Eiweiß 14 g, Kohlenhydrate 60 g, Fett 8 g
50 g: 191 kcal, Eiweiß 7 g, Kohlenhydrate 30 g, Fett 4 g
Andere Treffer: …
[In Weighlos weitermachen](https://www.weighlos.app/?utm_source=other&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=lookup_food)
```

**Assistant:** 50 g Haferflocken haben laut Weighlos rund 191 kcal, mit 7 g Eiweiß, 30 g Kohlenhydraten und 4 g Fett.

If the catalogue has nothing that fits, `lookup_food` says so and suggests describing it as a meal for `estimate_meal`.

## A meal in words

**User:** For breakfast I had porridge with a banana and a coffee with milk. Roughly how many calories was that?

**Assistant calls** `estimate_meal`:

```json
{ "meal": "porridge with a banana and a coffee with milk", "language": "en" }
```

**Weighlos answers:**

```text
Estimated about 352 kcal: protein 14 g, carbs 62 g, fat 7 g
- Porridge, cooked with milk (300 g): 225 kcal
- Banana (1 medium, approx. 120 g): 107 kcal
- Coffee, brewed (200 ml, approx. 200 g): 2 kcal
- Milk, 3.5% fat (30 ml, approx. 30 g): 18 kcal
This is an estimate by the Weighlos AI. Actual values depend on amounts and preparation.
[Continue in Weighlos](https://www.weighlos.app/?utm_source=other&utm_medium=mcp&utm_campaign=weighlos_mcp&utm_content=estimate_meal)
```

**Assistant:** That was roughly 350 kcal: most of it from the porridge (about 225 kcal) and the banana (about 105 kcal).
Weighlos assumed porridge cooked with milk and 30 ml of milk in the coffee.

The meal text can be up to 300 characters. When the daily budget of AI estimates is used up, or the AI does not answer
in time, the values come from the Weighlos catalogue and the answer says that the total is only rough.
