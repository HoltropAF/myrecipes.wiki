# Using AI to manage recipes

← [[Home]] | [[Backup and export]]

---

This page explains how to use AI assistants — specifically **Claude** (from Anthropic) and **ChatGPT** (from OpenAI) — to extract recipes from websites, format them for the app, and keep your ingredient reference table populated.

### Why AI is useful here

The app stores recipes in a specific JSON structure. Typing recipes manually works but is time-consuming. AI models are very good at reading a recipe page and converting it to structured data.

AI is also useful for:

- Extracting recipes from screenshots, PDFs, or printed books (just paste the text)
- Translating recipes to another language while preserving the structure
- Populating the `ingredient_tags` reference table with allergen data

---

### The recipe JSON structure

This is the structure the app expects. Paste it into your prompts so the AI knows exactly what format to produce.

```json
{
  "title": "Recipe title",
  "tagline": "Short one-line subtitle (optional)",
  "category": "Main dishes",
  "subcategory": "Weeknight",
  "servings": 4,
  "total_minutes": 30,
  "freezer_friendly": true,
  "notes": "Any storage or prep notes",
  "tags": ["quick", "freezes well"],
  "ingredients": [
    {
      "group": null,
      "items": [
        { "id": "ing_1", "amount": 300, "unit": "g", "name": "kipfilet", "note": null },
        { "id": "ing_2", "amount": 1, "unit": null, "name": "ui, gesnipperd", "note": null }
      ]
    },
    {
      "group": "Voor de saus",
      "items": [
        { "id": "ing_3", "amount": 400, "unit": "ml", "name": "kokosmelk", "note": "Volle kokosmelk" }
      ]
    }
  ],
  "steps": [
    {
      "group": null,
      "items": [
        { "id": "step_1", "content": "Verhit de olie in een pan op middelhoog vuur.", "timer_seconds": null },
        { "id": "step_2", "content": "Bak de ui 5 minuten tot glazig.", "timer_seconds": 300 }
      ]
    }
  ]
}
```

**Key rules for the AI:**

- `id` fields must be unique strings — `"ing_1"`, `"ing_2"`, `"step_1"` etc. work fine.
- `amount` must be a number or `null` — convert fractions to decimals (½ → 0.5, ¼ → 0.25).
- `unit` is a short string like `"g"`, `"ml"`, `"el"`, `"tl"`, `"kop"`, `"stuk"`, or `null`.
- `group` is `null` when ingredients are not split into sections.
- `timer_seconds` is a number in seconds, or `null`.

---

### Extracting a recipe from a URL — Claude

1. Go to [claude.ai](https://claude.ai) and start a new conversation.
2. Use this prompt (replace the URL with your actual link):

> I want to save a recipe to my personal recipe app. Please fetch this recipe page and convert it to the exact JSON structure below. Keep ingredient names in the original language. Set IDs to "ing_1", "ing_2", etc. for ingredients and "step_1", "step_2", etc. for steps. Convert all fractions to decimals (½ → 0.5, ¼ → 0.25). Leave `note` as null unless the original recipe includes a specific brand or variant tip for that ingredient.
>
> Recipe URL: **[PASTE YOUR URL HERE]**
>
> JSON structure to use:
>
> ```json
> {
>   "title": "", "tagline": "", "category": "", "subcategory": "", "servings": null,
>   "total_minutes": null, "freezer_friendly": null, "notes": "", "tags": [],
>   "ingredients": [{"group": null, "items": [{"id": "", "amount": null, "unit": null, "name": "", "note": null}]}],
>   "steps": [{"group": null, "items": [{"id": "", "content": "", "timer_seconds": null}]}]
> }
> ```
>
> Return only the completed JSON, no explanation.

3. Copy the returned JSON and insert it into Supabase (see below).

---

### Extracting a recipe from a URL — ChatGPT

1. Go to [chatgpt.com](https://chatgpt.com) and start a new conversation.
2. Use this prompt:

> I want to add a recipe to my recipe app. Please read the recipe at this URL and convert it to the JSON format I'll give you. Rules:
> - Keep ingredient names in their original language.
> - `amount` must always be a number (not a string). Convert fractions: ½ = 0.5, ¼ = 0.25, ⅓ = 0.33.
> - `unit` is a short abbreviation like "g", "ml", "el", "tl", "kop", "stuk", or null if the ingredient has no unit.
> - `id` values: use "ing_1", "ing_2", etc. for ingredients and "step_1", "step_2", etc. for steps.
> - If the recipe has separate components (e.g. "for the sauce"), use the `group` field with a label; otherwise set `group` to null.
> - `timer_seconds`: if a step mentions a specific time (e.g. "cook for 10 minutes"), set this to the number of seconds; otherwise null.
> - `note` on ingredients: only fill this in if the original recipe specifies a brand or a specific variant. Otherwise null.
> - Return only the JSON, nothing else.
>
> URL: **[PASTE YOUR URL HERE]**
>
> ```json
> {
>   "title": "", "tagline": "", "category": "", "subcategory": "", "servings": null,
>   "total_minutes": null, "freezer_friendly": null, "notes": "", "tags": [],
>   "ingredients": [{"group": null, "items": [{"id": "", "amount": null, "unit": null, "name": "", "note": null}]}],
>   "steps": [{"group": null, "items": [{"id": "", "content": "", "timer_seconds": null}]}]
> }
> ```

---

### Extracting a recipe from text (no URL)

If you have a recipe on paper, in a PDF, or copied from somewhere:

> Convert the following recipe text to the JSON structure below. Rules are: amount must be a number (convert fractions to decimals), unit is a short abbreviation or null, IDs are "ing_1" etc. and "step_1" etc., note is null unless the text specifies a brand or tip for that specific ingredient. Return only the JSON.
>
> Recipe text:
> [PASTE RECIPE TEXT HERE]
>
> ```json
> {
>   "title": "", "tagline": "", "category": "", "subcategory": "", "servings": null,
>   "total_minutes": null, "freezer_friendly": null, "notes": "", "tags": [],
>   "ingredients": [{"group": null, "items": [{"id": "", "amount": null, "unit": null, "name": "", "note": null}]}],
>   "steps": [{"group": null, "items": [{"id": "", "content": "", "timer_seconds": null}]}]
> }
> ```

---

### Inserting the result into Supabase

Once you have the JSON from the AI:

1. Go to your Supabase project → **Table Editor** → **recipes**.
2. Click **Insert** → **Insert row**.
3. Fill in each field. For `ingredients` and `steps`, paste the JSON arrays directly into those fields.
4. Set `user_id` to your user ID (find this in **Authentication → Users** in the Supabase dashboard).
5. Click **Save**.

---

### Populating the ingredient_tags table

The `ingredient_tags` table powers the allergen badges and diet filters. Each row maps a canonical ingredient name to an array of tags.

| Tag | Meaning |
| --- | --- |
| `meat` | Beef, pork, chicken, lamb, and other animal meat |
| `fish` | All fish |
| `shellfish` | Prawns, crab, lobster, mussels, etc. |
| `dairy` | Milk, cheese, butter, cream, yoghurt |
| `gluten` | Wheat, rye, barley, spelt, pasta, bread, flour |
| `egg` | Chicken eggs and products containing eggs |
| `nuts` | Tree nuts (almonds, walnuts, cashews, etc.) and peanuts |

Use this prompt to generate INSERT statements:

> I have a recipe app with an ingredient_tags table. It maps ingredient names to allergen/diet tags. The allowed tags are: meat, fish, shellfish, dairy, gluten, egg, nuts.
>
> Please generate SQL INSERT statements for the following ingredients. Use the exact ingredient name as the canonical_name (lowercase). Each row should look like:
> `INSERT INTO ingredient_tags (canonical_name, tags) VALUES ('name', ARRAY['tag1','tag2']) ON CONFLICT (canonical_name) DO NOTHING;`
>
> Ingredients to classify:
> [LIST YOUR INGREDIENT NAMES HERE, ONE PER LINE]
>
> Return only the SQL statements. If an ingredient has no allergens, use `ARRAY[]::text[]`.

Paste the output into the Supabase SQL Editor and run it. The `ON CONFLICT DO NOTHING` clause means it is safe to run multiple times.

To find ingredients not yet in the table, run this SQL in the Supabase SQL Editor:

```sql
select distinct lower(item->>'name') as ingredient_name
from recipes,
     jsonb_array_elements(ingredients) as ig,
     jsonb_array_elements(ig->'items') as item
where lower(item->>'name') not in (select lower(canonical_name) from ingredient_tags)
order by 1;
```

---

### Tips for better AI results

- **Be specific about language**: tell the AI "keep ingredient names in Dutch" (or English) to prevent unwanted translation.
- **Give an example**: if the first attempt isn't quite right, paste one correct example row and say "follow this format exactly".
- **Check amounts**: AI sometimes writes amounts as strings (`"2"`) instead of numbers (`2`). If the app shows a blank amount, ask the AI to "ensure all amount values are numbers, not strings".
- **Verify IDs are unique**: if adding multiple recipes at once, make sure `id` values don't collide across recipes.
- **Use Claude for longer recipes**: Claude handles longer context better and tends to be more accurate with structured data formats.

---

Next: [[Developer setup]]
