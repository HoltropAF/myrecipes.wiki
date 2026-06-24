# Getting started

← [[Home]]

---

### Signing in

myrecipes uses **magic link** authentication — there is no password. When you tap **Sign in**, enter your email address and tap **Send magic link**. You will receive an email within a few seconds. Tap the link inside and you are signed in. The link is single-use and expires after 24 hours, but once you are signed in, the app remembers you on that device.

If you don't see the email, check your spam or junk folder. The sender is Supabase (the database service that powers the app).

### Guest mode

Tap **Try as guest** on the sign-in screen to browse a set of example recipes without creating an account. Guest mode is read-only — you can explore every part of the app but changes are not saved and there is no shopping list persistence. Tap **Sign out** in Settings to leave guest mode.

### Adding the app to your home screen

Once you have added the app to your home screen it opens full-screen (no browser address bar) and works like a native app.

- **iPhone (Safari):** tap the Share button → scroll down → **Add to Home Screen** → **Add**.
- **Android (Chrome):** tap ⋮ (top-right) → **Add to Home screen** → **Add**.

### Your data

All your recipes, cooking logs, and shopping list items are private to your account. Nobody else can see or access them. Data is stored in a secure PostgreSQL database (via Supabase) with row-level security — meaning the database itself enforces that each user can only read and write their own data, even if someone were to inspect the API directly.

---

Next: [[Recipes tab]]
