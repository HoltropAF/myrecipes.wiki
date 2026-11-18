myrecipes is a personal recipe book for your phone. You keep the recipes you actually cook, cook from them one step at a time, send the ingredients to a shopping list that sorts itself by supermarket aisle, and plan the week ahead. When you can't decide, it decides for you.

Most people never need more than the app. Open [myrecipes](https://myrecipes-pi.vercel.app/), enter your email, tap the link you receive, and you have your own private cookbook. Want to look around first? Tap **Continue as guest** for a demo cookbook full of recipes; nothing you do there is saved.

This wiki has three parts.

**Using the app.** [[Using the app]] gets you from an empty cookbook to your first dinner and explains how to keep a backup. [[Features]] walks through everything the app can do, tab by tab. [[Troubleshooting]] helps when something doesn't behave.

**Your own copy.** myrecipes is open source, so you can run your own version on a free database and free hosting. The [[Setup guide]] gets you there without writing any code.

**For developers.** The [[Developer guide]] has the map of where everything runs and lives, and explains how to work on the code.

## Common questions

**Is it free?** Yes. The shared app is free, and so is running your own copy.

**Who can see my recipes?** Only you. Every recipe, list and plan is tied to your account, and the database refuses to hand it to anyone else. [[Using the app]] explains the details.

**Does it work on iPhone and Android?** Yes, and on a computer. It runs in the browser and you can add it to your home screen, where it opens full screen like any other app.

**Can I use it in Dutch?** Yes. The app speaks English and Dutch; switch in Settings. Your recipes stay in whatever language you wrote them.

**What if I lose my phone?** Your cookbook lives online, so you sign in on the new phone and everything is there.

**What if the shared app is down?** The shared app runs on a free database that can fall asleep when nobody has used it for a week, and while it sleeps nobody can sign in. If you'd rather not depend on that, run your own copy with the [[Setup guide]]: it has its own database and web address, so it keeps working whatever happens to the shared one. A free database of your own can nap too, so keep it awake with the free ping described in the guide. Your recipes come along with a backup from Settings.

**Can I get my recipes out?** Yes. Settings makes a complete backup file, or a printable PDF cookbook.

**Are the allergen labels reliable?** Treat them as a hint. They are worked out automatically from ingredient names and can be wrong, so always check the ingredients yourself.

**Can I change it or help?** The code is open under the MIT licence. The [[Developer guide]] shows how to work on it.

Built by [@annuhfloor](https://instagram.com/AnnuhFloor). 🥟
