## Using the app

**The sign-in email doesn't arrive.** Give it a minute and check your spam or promotions folder; it comes from Supabase, not from myrecipes. Supabase only sends a few of these emails per hour, so if you tapped the button several times, wait a while before trying again.

**The link opens, but I'm not signed in.** Open the link on the same device and browser where you asked for it. On iPhone, a link from the Mail app opens in Safari, so ask for the link from Safari too, or from the home-screen app.

**I can't add or edit recipes.** You're probably in guest mode; a bar at the top says "Exploring as guest". Guest mode is read-only. Go to Settings, tap **Exit guest mode** and sign in with your email.

**The app shows an empty cookbook or "loading" for a long time.** Pull down to refresh. If you're on a weak connection the app shows the recipes from last time and catches up when it can. If nothing ever loads, the database may be asleep (see below, for your own copy).

**A 💤 bar says the recipe database isn't answering.** The app can reach the internet but not the database behind it, usually because a free Supabase project has gone to sleep. Your recipes from last time stay visible; tap **Try again** in a minute. On the shared app that's for the maintainer to fix; on your own copy, see below.

**Get recipe says it can't read the site.** Either the page doesn't carry the standard recipe data (common for Instagram, TikTok, YouTube, Pinterest and some smaller sites), or the site blocks automatic visits or sits behind a login. Use **Open in ChatGPT** or **Open in Claude** on the same screen instead, and paste the answer back.

**I see "a new version is available".** Tap the banner; the app reloads with the update. If a screen ever goes blank right after an update, close the app fully and open it again.

**A saved change disappeared.** Saving needs a connection. If you were offline, the app shows an error rather than pretending; make the change again once you're back online.

**There are no animations, confetti or snow.** Look at Settings → App → **Fun & motion**: each flourish has its own switch, and **Reduce motion** (or your device's own reduced-motion setting) turns every effect into a plain fade and keeps confetti, snow and haptics off. Haptics also depend on the phone; iPhones don't support them in a web app.

**A timer didn't ring while my phone was locked.** Timers count against the clock, so they show the right time as soon as you look again, but a browser may keep a locked or backgrounded page silent. Your running timers are listed in the small bar at the top of every screen, and they are kept when you leave Cooking mode or reload. A web app cannot ring on a locked phone or after the page is closed, so for long timers also set one in your phone's clock app. In the timer list you can opt in to notifications, which only work while the app is still open in the background.

**My birthday is gone after signing out.** It is kept on the device only and is removed when you sign out, so it doesn't linger on a shared phone. Enter it again in Settings → General, or restore it from a backup file that contains it.

**The allergen labels are wrong.** They come from the shared ingredient dictionary. Fix the entry under Settings → Tags → allergen tags, and every recipe with that ingredient updates.

**Something else is broken.** [Open an issue](https://github.com/HoltropAF/myrecipes/issues) and say what you tapped and what you expected. A screenshot helps a lot.

## Running your own copy

**The app opens but sign-in links go to the wrong address.** In Supabase, open **Authentication → URL Configuration**, set **Site URL** to your own Vercel address and add the same address with `/**` under **Redirect URLs**. See step 3 of the [[Setup guide]].

**The app shows the 💤 "isn't answering" bar, or sign-in says it isn't answering.** Free Supabase projects go to sleep after a week without visits. Sign in at supabase.com, open your project and click **Restore project**; after a minute, reload the app. The [[Setup guide]] explains how to keep it awake.

**Saving a recipe fails with a message about a missing column or table.** Your database is missing a newer part of the setup script. Run [supabase-schema.sql](https://github.com/HoltropAF/myrecipes/blob/main/supabase-schema.sql) again in Supabase's SQL Editor. It's safe to run on a database that's already in use: it only adds what's missing and never touches your recipes.

**Photos don't upload.** Check in Supabase under **Storage** that a bucket called `recipe-photos` exists and is public. If it isn't there, running `supabase-schema.sql` again creates it.

**My Vercel deploy failed.** Open the failed deployment in Vercel and read the last red lines of the build log. The usual cause is a missing `VITE_SUPABASE_URL` or `VITE_SUPABASE_ANON_KEY`; add them under **Settings → Environment Variables** and redeploy. The [[Developer guide]] covers reading errors in more depth.
