# Backup and export

← [[Home]] | [[Settings]]

---

### Downloading a backup

Go to **Settings → Backup → Download backup (.json)**. This exports all your data as a single JSON file:

```json
{
  "exported_at": "2025-01-01T12:00:00.000Z",
  "app": "myrecipes",
  "version": 1,
  "recipes": [...],
  "cook_log": [...],
  "shopping_list": [...],
  "meal_groups": [...],
  "preferences": {...}
}
```

Store this file somewhere safe — it is the only way to recover your data if your account is ever lost. The format is intentionally human-readable so you can open it in any text editor.

### Exporting as PDF

Go to **Settings → Backup → Export cookbook (PDF)**. This generates a print-ready PDF of all your recipes, organised by category with a table of contents. The PDF is created entirely in your browser — you will see a print preview where you can save as PDF.

### Re-importing data

There is no automated import UI yet. To restore from a backup, a developer can run a script against the Supabase database, or paste recipe objects one at a time using the Supabase Table Editor. An import wizard may be added in a future version.

---

Next: [[Using AI to manage recipes]]
