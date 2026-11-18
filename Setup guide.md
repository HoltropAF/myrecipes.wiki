You don't need this page to use myrecipes. Anyone can sign in to the [shared app](https://myrecipes-pi.vercel.app/) with an email address and start cooking.

This guide is for having your own copy, with your own database and your own web address. It costs nothing and involves no coding: you click through a few websites and copy two values from one to the other. If you'd like to be led through it one screen at a time, the app has a [setup wizard](https://myrecipes-pi.vercel.app/setup.html) covering the same ground, in English and Dutch.

A copy of your own is also the way to full control. It doesn't depend on the shared app at all: if the shared database is asleep or the maintainer stops running it, your copy carries on, and your recipes are in a database only you manage. The one thing you take on is keeping your own free database awake, which is explained below and takes five minutes to set up once.

The one thing to arrange first is a free **GitHub** account at [github.com/signup](https://github.com/signup). GitHub keeps your copy of the code, and Vercel needs it to put that copy online. For Supabase and Vercel you can then simply choose **Continue with GitHub**, so there are no extra passwords to remember.

## 1. Create your database

1. Go to **supabase.com**, sign in, and click **New project**. Name it `myrecipes`, choose any database password, and create it. It takes a couple of minutes.
2. Open [supabase-schema.sql](https://github.com/HoltropAF/myrecipes/blob/main/supabase-schema.sql), copy everything using the copy button at the top right, paste it into Supabase's **SQL Editor** and click **Run**. You should see "Success. No rows returned". This one script sets up everything: the tables, the privacy rules, the storage for recipe photos and a starter list of ingredients for the allergen labels.
3. Open **Project Settings → API** and keep that page open. You need the **Project URL** and the **anon public** key in a moment.

## 2. Put your app online

Click this button:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FHoltropAF%2Fmyrecipes&env=VITE_SUPABASE_URL,VITE_SUPABASE_ANON_KEY&envDescription=The%20Project%20URL%20and%20anon%20public%20key%20from%20your%20Supabase%20project&envLink=https%3A%2F%2Fgithub.com%2FHoltropAF%2Fmyrecipes%2Fwiki%2FSetup-guide&project-name=myrecipes&repository-name=myrecipes)

Vercel asks you to sign in with GitHub and makes your own copy of the code. When it asks for `VITE_SUPABASE_URL`, paste your Project URL, and for `VITE_SUPABASE_ANON_KEY`, your anon public key. Click **Deploy**. After about a minute you get an address like `myrecipes-xyz.vercel.app`. That's your app.

## 3. Connect sign-in

Sign-in works by emailing you a link, and Supabase needs to know where that link should lead. In Supabase, open **Authentication → URL Configuration**. Set **Site URL** to your new address, for example `https://myrecipes-xyz.vercel.app`, add the same address followed by `/**` under **Redirect URLs**, and save.

That's it. Open your address, enter your email and tap the link you receive. To put the app on your phone, open the address there and choose **Add to Home screen**.

Moving over from the shared app? In the shared app, go to **Settings → Backup & export** and download a **Full backup**. In your own copy, use **Import a backup** on the same screen and choose that file.

## Keeping your database awake

A free Supabase project goes to sleep after seven days without visits. Nothing is deleted, but the app can't load your recipes until you wake it: sign in at **supabase.com**, open your project and click **Restore project**.

To stop it happening, a small automatic visit every few days is enough. [cron-job.org](https://cron-job.org) does this for free: create a cronjob with your Supabase Project URL and set it to run every five days.

## Locking the allergen dictionary

The ingredient dictionary behind the allergen labels is shared by everyone on your copy. As long as nobody is listed as its editor, every signed-in person can change it. If other people use your copy, make yourself the only editor: in Supabase open **Authentication → Users**, copy your own **User UID**, then run this in the **SQL Editor** with your id filled in. Everyone else can then still add words or set their own tags, but only for their own recipes.

```sql
insert into dictionary_editors (user_id) values ('your-user-uid-here');
```

## Making it yours

Your copy carries the original maker's links in the Settings footer. To change them, open your repository on GitHub, go to `src/components/views/SettingsView.jsx`, click the pencil icon, search for `settings-footer-links`, edit the links and click **Commit changes**. Vercel updates your app within a minute. The demo cookbook that guests see lives in `src/lib/demoData.js`, if you'd like to show your own recipes there.

When you want to change more than that, the [[Developer guide]] is the place to go.
