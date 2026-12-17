## Getting in

<img src="images/how-start.png" align="right" hspace="14" width="250" alt="The sign-in card: 1 your email address, 2 the Send magic link button, 3 Continue as guest">

Open [myrecipes-pi.vercel.app](https://myrecipes-pi.vercel.app/) on your phone or computer. Type your email address **(1)** and tap **Send magic link** **(2)**. A moment later an email arrives with a link; tap it and you're in. There is no password to remember. Open the link on the same device you want to use the app on, and if the email doesn't show up, have a look in your spam folder.

The first time you sign in, a short welcome asks for your language and your units, and offers a handful of starter recipes so the app doesn't feel empty. You can delete those any time.

If you only want to see what the app is like, tap **Continue as guest** **(3)**. You get a full demo cookbook to click through, but nothing you change is kept, and adding or editing recipes needs a real account.

To keep the app on your phone like a normal app, open it in your browser and choose **Add to Home screen**: from the ⋮ menu in Chrome on Android, or from the Share menu in Safari on iPhone. It then opens full screen, without the browser bar.

<br clear="all">

## Finding your way around

<img src="images/tab-bar.png" align="left" hspace="14" width="330" alt="The bottom bar: 1 Recipes, 2 List, 3 Home, 4 Meal Prep, 5 Settings">

Everything hangs off the bar at the bottom. **Recipes** **(1)** is your cookbook. **List** **(2)** is the shopping list. The round button in the middle **(3)** takes you Home, a notebook page with tonight's plan and your short lists, where the **⋯** button opens the kitchen tools to help you choose what to cook. **Meal Prep** **(4)** is the week planner, and **Settings** **(5)** holds your preferences and backups.

On the Recipes, List and Meal Prep tabs a round **+** button floats above the bar. It's the quickest way to add a recipe, import one from a website, group recipes together, or log something you cooked. On Android the back gesture closes whatever sheet is open first, so you never accidentally leave the app.

<br clear="all">

## Your first recipe

Tap **+** and choose **Add recipe**. A short wizard walks you through it: a name, the ingredients, the steps, and a few optional extras like a photo, a category and the cooking time. You don't have to type ingredients one by one: paste a whole list and the app splits it into amounts, units and names, in English or Dutch. Steps work the same way, numbers and all. 

**Don't feel like typing?** Use **Import recipe** instead (on Home under **⋯ Kitchen tools**, or in the **+** menu): paste a link to the recipe, tap **Get recipe**, check the preview and tap **Import**. That works for most recipe websites. For a video or an Instagram post, tap **Open in ChatGPT** or **Open in Claude** on the same screen and paste the chatbot's answer back. [[Features]] explains both.

When you've cooked something, tap **Done** at the end of cooking mode, or **Log a cook** (on Home under **⋯ Kitchen tools**, or in the **+** menu), and give it a thumbs up or down and a note. That log is what powers your stats, the Dopamine Menu and the app's suggestions, so it gets more useful the more you use it.

## Keeping your recipes safe

Your cookbook is stored online, so a new phone or a cleared browser costs you nothing: sign in and it's all there. Still, it's yours, so you can take it with you. In **Settings → Data**:

- **Keep a copy → Data backup**: **Download (JSON)** saves one file with your recipes, cook log, shopping list, meal plans, collections, linked recipes and preferences, plus your birthday and Home lists from this device.
- **Keep a copy → Printable cookbook** builds a nicely laid out PDF of your recipes, through your browser's print dialog.
- **Restore → Import a backup** reads that file back in. It shows what is in it first, adds what's missing, updates what's there and never deletes anything, so restoring the same file twice changes nothing the second time.

Photos stay where they are online; the backup links to them rather than including them.

## Who can see your data

Only you. Every recipe, cook, list item and plan is stored with your account, and the database itself refuses to show it to anyone else, so even a mistake in the app can't leak it to another user. Recipe photos are the one exception to keep in mind: they're stored at a long, unguessable web address, which means anyone you give that exact address to can open the picture. Your optional birthday is different again: it is stored only on the device you typed it on, never sent to the database, removed when you sign out, and included in a backup file (restored only onto a device that has none). Clearing cached data does not remove it; use **Remove** next to the birthday field.

One list is shared on purpose: the ingredient dictionary that decides which ingredients count as dairy, gluten, meat and so on. Its editors keep it, so one person's slip can't change everybody's labels. You can still add a word it's missing, or give a word different tags, in Settings or while adding a recipe. Those changes are saved for your own recipes only, and since nobody checks them, those labels are your own responsibility.

The person running the app (for the shared app, that's the maintainer) can technically see the database, as with any online service. If you'd rather nobody could, the [[Setup guide]] shows how to run your own copy.
