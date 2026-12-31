# What's new in Cook

What changed in every Cook app, newest first. This file is generated each day
from the products' own changelogs by `scripts/aggregate.py`; do not edit it by
hand. Each product's full history is linked from its heading.

## December 2026

### [Cook for iOS](https://github.com/cook-md/ios-app/blob/HEAD/CHANGELOG.md)

#### 0.21.0 · 2026-12-29

**Added**

- Colours in the editor: ingredients, cookware, timers, sections and the meals
  of a meal plan each have their own while you write, so a missing brace shows
  at once.
  <img src="changelog/0.21.0/editor-colours.png" alt="A recipe in the editor with its ingredients, cookware and timers in colour" width="300">
- Suggestions while you write: type `@` or `#` in the editor and tap a name
  above the keyboard. Recipes offer the ingredients and cookware you already
  used and the products of your aisles; meal plans offer your recipes first, so
  nobody has to type where a recipe is. In a meal plan the row above the
  keyboard has `-`, which begins a recipe's line, and `\`, which ends a meal's,
  in the place of `#` and `~`.
  <img src="changelog/0.21.0/editor-suggestions.png" alt="A recipe suggested above the keyboard while writing a meal plan" width="300">
- Take a copy of all your recipes: Export all recipes, in Settings under Recipe
  Storage, puts them in one .zip with their photos, meal plans and folders. Save
  it to Files or send it wherever you like. It's there when your recipes are kept
  in the app itself.
  <img src="changelog/0.21.0/export-all-recipes.png" alt="Export all recipes in Settings, under the current folder" width="300">
- Nutrition for every recipe: with Cook Basic or Cook Pro, a recipe without
  nutrition values gets them worked out from its ingredients, in the Nutrition
  tab on its page. They are an estimate, and the tab says how many ingredients
  were counted. Your recipe stays as you wrote it.
- See a recipe's nutrition: a recipe that has nutrition values shows them in a
  new Nutrition tab on its page. Add them to a recipe of yours with
  `nutrition:` at the top of its text. You can turn the tab off in Settings,
  under Features.
  <img src="changelog/0.21.0/nutrition-tab.png" alt="A recipe's Nutrition tab with energy, protein, fat and more for one serving" width="300">
- Turn off what you don't use: Settings has a new Features card with a switch
  for the shopping list, meal plans and favourites. Turning a feature off hides
  it. Nothing is deleted: meal plans you already have stay among your recipes,
  and everything comes back when you turn the feature on again.

**Changed**

- When a site won't let us import a recipe from its link, such as NYT
  Cooking, the import screen now offers **Open in browser**: the page opens
  right there, and you tap **Clip Recipe**.
- If you have free sync from before Cook had plans, you can now get Cook Basic
  or Cook Pro in the app when you tap something your account doesn't have. Your
  free sync and imports stay yours, even if you cancel later.
- "Meal plan has been updated", "Ingredients have been added to the shopping
  list" on a meal plan, and "… isn't here yet" for a link to a recipe you
  don't have now show in the bar at the bottom, as every other message does,
  instead of a black box in the middle of the screen.
- Meal plans no longer have a scale button. A plan shows the portions written
  in it, and you can still scale each recipe on its own page. A plan you had
  scaled is back to its written portions.

#### 0.20.0 · 2026-12-25

**Added**

- Sort your shopping list into the aisles of your store with CookBot, which comes
  with Cook Pro. Look through its suggestion, move what belongs elsewhere, and
  save. When it finds another name for something you have, such as spring onion
  and green onion, your list shows the two as one, unless you keep them separate.
  <img src="changelog/0.20.0/aisle-setup.png" alt="Suggested aisles, with the line Same as Green onion under Spring onion" width="300">
- Prefer to set your aisles up yourself? When you have none yet, the shopping
  list says how to write them down.
- Put an item in the right aisle straight from the shopping list: hold one that
  is under Other and choose the aisle. Cook remembers it for next time.
- Add to the shopping list with Siri. Say "Add to my shopping list in Cook" and
  then what you need, such as "2 liters of milk and 3 lemons", or "Add
  ingredients for Pancakes to my shopping list in Cook" for a whole recipe or
  meal plan. Both are in Shortcuts too.

**Changed**

- Cook no longer adds a ready-made list of aisles to a recipes folder that has
  none. If you have one, it stays as it is.
- Clear the shopping list from the new "…" menu: Clear all.

**Fixed**

- Adding a recipe no longer replaces a shopping list that could not be read,
  for example while iCloud is still downloading it.
- A recipe whose name ends in braces, such as "Cake {gf}", no longer empties
  the shopping list or turns into another recipe on it.

#### 0.19.0 · 2026-12-23

**Added**

- Cook speaks Italian, Dutch and Swedish: the app, its widgets, the share
  sheet and the Siri phrases follow your phone's language, or the one you
  choose for Cook in the Settings app.

**Changed**

- The shopping list understands more of what you type. "Parsley 2 bunches",
  "2 cans chopped tomatoes" and "2 cucchiai di olio" are now read as a name and
  an amount, in English, German, French, Dutch, Spanish, Italian, Portuguese
  and Swedish. It still works offline.

**Fixed**

- The links at the foot of the Cook Cloud plans page go one under another when
  they do not fit on one line, as in German, French and Russian.
- A timer no longer vanishes a moment after it is started. It could drop
  out of the list and show up under Recents as finished, while its alarm
  went on counting and rang later for a timer no screen listed; this was
  seen on the day Cook's alarms were first allowed. A timer now ends only
  when its own time is up.
- An alarm that is ringing shows the timer's name and "Time's up!" on the
  Lock Screen and a bell in the Dynamic Island. Before, it could be an empty
  black box, and an empty black gap in the Dynamic Island.
- Opening Cook while several alarms ring stops all of them, not only the
  first, so none is left ringing or as an empty box on the Lock Screen.
- A running timer no longer rings twice after Cook was closed and opened
  again: it keeps the alarm it had instead of getting a second one.
- The first timer started after you allow Cook's alarms gets its alarm too.
  Before, that one timer could be left without it.
- A free trial of one day reads "Free for 1 day" on the Cook Cloud plans page,
  in every language, and in Russian a trial of a week reads "7 дней".
- Signing in, the countdown to sending the code again says "1 second", not
  "1 seconds".

#### 0.18.0 · 2026-12-17

**Added**

- Make a meal plan in the app: tap "+" and New meal plan. It opens on the
  coming week with breakfast, lunch and dinner for each day, ready to fill in,
  and shows up above your recipes once you save it.
  <img src="changelog/0.18.0/meal-plan-editing.png" alt="The editor with a new meal plan: a dated week with breakfast, lunch and dinner for each day" width="300">
- Change a meal plan you have: Edit meal plan in its "…" menu, or Edit when
  you long-press it in the list. A plan with a mistake in its text has the
  button next to the mistake.
- Open a meal plan (`.menu`) someone sent you: from Files, Mail or AirDrop it
  shows as a plan, with its days and meals, and a tap opens a recipe you have.
  To keep it, choose Import a file in the "+" menu; it goes into Plans.
  <img src="changelog/0.18.0/meal-plan-files.png" alt="A meal plan sent by a friend, with its days, meals and recipes" width="300">
- Files, Mail and Messages preview a meal plan as they do a recipe.
- A link in a recipe's note can open another of your recipes, such as
  `[Spinach pie](<./Spinach pie.cook>)`, on the recipe's page and while you
  cook. A link to an email address opens a new message. Touch and hold a note
  to see the address each web or email link leads to.
  <img src="changelog/0.18.0/note-links.png" alt="A pizza dough recipe whose note links to a shaping guide and to a spinach pie recipe" width="300">
- Export a recipe from its "…" menu: as a PDF to print or send, with its
  photos, or as text to paste into a message or a note. Both use the servings
  you picked.
  <img src="changelog/0.18.0/recipe-export.png" alt="The recipe's menu with Export as PDF and Export as Text" width="300">
- Export a meal plan as a PDF from the "…" at the top of the plan, to print
  it or put it on the fridge.
- Add your own photos to a recipe: open its "…" menu and tap Add photo to take
  one or choose one from your library. While cooking, Add photo in the "…" menu
  adds a photo to the step on screen. You can replace or delete a photo there
  too.
  <img src="changelog/0.18.0/recipe-photos.png" alt="A recipe's menu with Add photo open" width="300">

**Changed**

- The "+" menu has a line between making a recipe or a meal plan yourself and
  the ways to bring one in.
- Cook now speaks to you the same way on every screen in German, French,
  Russian, Spanish and Brazilian Portuguese. German always says "du" and
  French always says "vous", where some screens used to switch. Each
  language now uses one word for each thing: Settings, Done, Delete versus
  Remove, a subscription plan, the shopping list. Its typography is
  corrected too: ellipses, French spacing before "?" and "!", and the
  quotation marks each language uses.
- Fixed translations that said the wrong thing. A Russian sign-up line
  said you agree to the privacy policy. A Portuguese subscription line had
  lost "renews automatically". A French time left came out ungrammatical
  for times in hours. "Timer ID" was left in English. A Russian count of
  21 servings came out as "one serving". The Cook Cloud plan screen's
  title is no longer cut off in French, Russian and Portuguese, and Settings
  calls the service Cook Cloud everywhere, not "Cookcloud".
- The app calls itself Cook everywhere, as on your home screen: on the welcome screen, when you share a recipe or photos to it, and when you turn on sync.
- Clearer words in German and French: the shopping list's Aisle tab is "Abteilung", Start cooking is "Kochen starten" in onboarding too, and the timer that rings next is "Prochain". A Time's up card left for more than a day says "2 days ago" in every language, and German gets the grammar right ("vor 2 Tagen").

**Fixed**

- A link to a recipe with an accent in its name opens it, from another recipe
  or from a meal plan. Before, the app could say the recipe was not there.
- Search finds recipes whether or not you type the accents: "crepes" finds
  "Crêpes", and "crêpes" finds "Crepes".
- Photos of a recipe with an accent in its name show, and can be replaced or
  deleted, also when the files came from another device or program.
- A recipe with a long block of details at the top, such as nutrition values,
  shows its title, time and tags in the recipe lists.
- Finishing a recipe in cooking mode while one of its timers is still running now asks whether to stop the timers or keep them going. Before, the finished recipe stayed in Kitchen among the recipes being cooked. Kept timers go on in Kitchen, each on its own with the recipe's name, and the recipe moves to Recents. Stopped timers come back with Undo, along with the recipe.
  <img src="changelog/0.18.0/finish-asks-about-timers.png" alt="Cooking mode asking “Stop this recipe’s timers?” with Stop timers, Keep timers and Cancel" width="300">
- A meal plan linked from a recipe opens as a plan, with its days. It used to
  open as a recipe, with Start cooking.
- A link to a meal plan opens the plan, not a recipe page with its text.
- A recipe with a mistake in its text, such as a pan or an ingredient with no
  name, no longer closes the app. Its page says what is wrong and on which
  line, shows the text so you can still read it, and has a button to edit it.
  Meal plans do the same.
  <img src="changelog/0.18.0/recipe-mistakes.png" alt="A soup recipe saying that a pan on line 8 has no name, with its text below" width="300">
- Bold, italics and links in a recipe's notes look as they should, without
  the asterisks and brackets around them.
- A recipe photo that was replaced, here or on another of your devices, shows
  in the recipe lists and in Kitchen instead of the old one.

#### 0.17.0 · 2026-12-13

**Added**

- Kitchen now keeps the recipes you are cooking. Tap **Start cooking**, and
  when you swipe the recipe down, the recipe waits in Kitchen: its photo,
  where you are (the section, or the start of the step) and a bar for how
  far you have got, with its timers under it. Tap it to go back to the page
  you left, at the same scale, also after you close the app. **Start
  cooking** on the recipe's page goes on from there too. Looking at a
  timer's step does not move your place.
- **Finish cooking**, in cooking mode's **…** menu, or **Finish** on the
  last step, finishes the recipe and moves it to **Recents**, with how long
  you cooked it; **Undo** on the recipe's page brings it back. It leaves the
  recipe's timers running: a recipe that still has timers keeps a card for
  them in Kitchen until they are done, and moves to Recents then.
- When the food is ready, hold the recipe's card and choose **Finish
  cooking**: the recipe moves to Recents, its running and paused timers
  stop, and **Undo** brings the recipe and those timers back. **Finish all
  recipes**, in the **…** menu, asks first, then finishes every recipe in
  Kitchen and stops their timers; timers you started in Kitchen keep
  running.
- Tap a recipe in Recents to open its page and cook it again. A recipe you
  have not touched for 36 hours moves to Recents as "Not finished", and its
  paused timers stop. A recipe with a timer still running stays in Kitchen.
  To take a recipe off Recents, swipe it left and tap **remove**, or hold it
  and choose **Remove from Recents**; **Undo** brings it back. The app still
  remembers that you cooked it, and the next time you cook it, it comes
  back to Recents when you finish.
  <img src="changelog/0.17.0/kitchen-active-recipes.png" alt="Kitchen with Nut roll being cooked at Assembly and Carbonara at a later step, each with a bar part filled, and Soft egg in Recents, cooked for 1 min" width="300">
- The screen stays on while you cook: while Cook is open and in front,
  on any screen of the app, the screen does not turn off. To let it turn
  off as usual, tap the sun at the top right of Kitchen, beside "…"; a
  note at the bottom says so, and a second tap keeps it on again. Cook
  remembers your choice. Cooking mode keeps the screen on by itself, as
  before.
  <img src="changelog/0.17.0/kitchen-display-on.png" alt="Kitchen with two timers running, the filled sun at the top right beside …, and the note Screen stays on while you cook" width="300">

**Changed**

- Cooking mode's top now names the recipe, and under it the section and
  the step you are on, with a thin line for how far you have got. In a
  recipe with sections, tap it to jump to another section.
- The **…** button at the top right has **All ingredients**, every
  ingredient of the recipe at once as its page lists them, each once with
  its amounts added up, and **Finish
  cooking**, which takes you back to the recipe's page with **Undo**. The
  last step has a **Finish** button that does the same.
- Cooking more than one recipe? A button with a pot at the top left lists
  them: tap one to switch to it, at its place. The recipe you leave waits
  in Kitchen.
- **Done** and **Back** are gone from cooking mode: swipe the recipe down
  to leave it, and it waits in Kitchen. On a phone turned sideways, where
  the recipe cannot be swiped down, a back arrow is still there.
  <img src="changelog/0.17.0/kitchen-cooking-bar.png" alt="Cooking mode for Nut roll with the menu of its sections open under the recipe's name, Dough checked" width="300">
- A time in a recipe's step is now a button: tap it and its timer starts at
  once, counting down right there in the step. Tap it again to pause or go
  on, or touch and hold it for **Pause**, **+1 min** and **Stop**
  (**Resume** and **Stop** while it is paused); Stop puts the time back,
  ready to start again. When its time is up and Cook shows the Time's up
  card, the time says **Time's up** too, and a tap on it stops the alarm, as
  **Stop** on the card does.
- The sheet with a wheel that a time in a step used to open is gone, and
  with it choosing another length before you start. A range ("10–15 min")
  starts at its shorter time; when Cook shows the Time's up card, the card
  offers the rest. For a little longer, start the time and use **+1 min**;
  for another length, start a custom timer in the Timers sheet, where
  **Edit timer** can change it.
- A step's text in cooking mode has more room between its lines, and starts
  at the same left edge as the step's ingredients.
- The timers button in cooking mode now shows the time left on this
  recipe's next timer, and from two timers a small badge with how many are
  going, paused ones included. It opens a new **Timers** sheet: quick
  timers, a custom timer with a name, this recipe's running and paused
  timers with the next one on top, and the recipe's other times, each ready
  to start. In a recipe with no times and nothing going, it opens ready to
  set a custom timer. Touch and hold a timer there to pause or resume it, add a
  minute, or stop it; a timer you started yourself has **Edit timer** and
  **Delete** in place of Stop, and for a few seconds **Undo** brings a
  deleted one back. The old list's round arrow and its swipe to delete are
  gone: stop or delete a timer from its touch-and-hold menu.
  <img src="changelog/0.17.0/kitchen-cooking-timers.png" alt="Cooking mode for Nut roll on Step 2, with 30 min counting down in the step's text and the timers button showing its time" width="300">
- The Timers tab is now **Kitchen**. Start a timer from the chips at the top:
  1, 5 or 10 minutes, or Custom for any length and a name of your own;
  tap Custom again to put it away.
  <img src="changelog/0.17.0/kitchen-tab.png" alt="The Kitchen tab with one running timer in the Next up card" width="300">
- A recipe's timers share one card under the recipe's name. For a recipe you
  are not cooking, tap the name to open it in cooking mode at the step of the
  timer that rings first, with the amounts at the scale you last used; a
  timer with no step opens the recipe's own page. The timer that rings
  first is marked "Next up". The list is put in order, soonest first, each
  time you come back to Kitchen and when its top timer goes, so nothing
  jumps while you touch it: a new timer joins at the bottom, and the top
  row, the one large row, turns grey when you pause it.
- A timer you started in Kitchen, or from cooking mode's quick timers, moves
  to Recents when it finishes, and one tap starts it again. Swipe a timer
  left to delete it (to stop it, for a timer written in a recipe).
- A timer is called by the name its recipe gives it (a timer the recipe
  calls "bake" shows as "Bake"), else by its section, else by the start of
  its step. One you start yourself is "Quick timer" or the name you typed.
  Notifications and alarms name your own timers together with their length.
  Pause and resume are on each row; a timer no longer has a screen of its own.
- In the timer wheel, in Kitchen and in cooking mode, VoiceOver now names
  the columns: hours, minutes, seconds.
- Touch and hold a timer in Kitchen for a menu: pause it, give it one more
  minute with **+1 min**, open its step in the recipe, or delete it (stop
  it, for a timer written in a recipe).
  <img src="changelog/0.17.0/kitchen-timer-actions.png" alt="A timer in Kitchen held down, with a menu of Pause, Edit timer, +1 min and Delete" width="300">
- Set a timer a little wrong? Hold a timer you started yourself and choose
  **Edit timer** to add or remove time without starting over. The timer
  keeps running while you choose, and you cannot remove it down to nothing
  by accident. For a timer low on the screen, the list moves up so the whole
  panel is in view.
- Deleted the wrong timer? **Undo** shows at the bottom of Kitchen for a few
  seconds and brings the timer back with the clock where it should be: the
  time it was away is counted. Undo goes when you leave Kitchen.
- The new **…** button at the top of Kitchen has **Delete all timers**, for
  clearing up when the cooking is done: every running and paused timer goes,
  Recents stays, and Undo brings all of them back.
- With VoiceOver or Switch Control, the menu's actions are offered by name on
  each timer's row, with no need to touch and hold.
- When a timer runs out while Cook is open, a dark card comes up at the
  bottom of the screen, on whatever screen you are on, in place of the
  sheet that covered everything. The screen under it stays usable: you can
  keep scrolling, tapping and typing beside the card. Tap **+1 min** to
  give the timer one more minute, or **Stop**. Stop puts a timer from a
  recipe's text back on its step, ready to start again; a timer you set
  yourself, in Kitchen or in cooking mode, stays in Recents. On iOS 26, if
  you allowed Cook to use alarms, Cook leaves its timers to the system's
  alarms: no card comes up, and Kitchen marks no recipe.
- A timer from a range in a recipe ("25–30 minutes") says "check it" and
  also offers the rest of the range, such as **+5 min**.
- On a card for a recipe's timer, tap the top of the card to open the
  recipe, at the timer's step when it has one (not while you are writing a
  recipe). The card stays up until you answer it, and rings while Cook is
  open.
- When several timers run out, they wait on one card: the first to run out
  is on top, marked "1 of 2" when two are waiting, and answering it brings
  up the next. One bell rings for all of them.
  <img src="changelog/0.17.0/kitchen-times-up-card.png" alt="Kitchen with a running Quick timer and Tea and Eggs in Recents; at the bottom a dark card reads Eggs, time's up, Your timer, 1 of 2, with +1 min and Stop, and a second card's edge shows under it" width="300">
- In Kitchen, a recipe whose timer has run out is marked "Time's up" and
  comes first until you answer its card. The Undo toast and the end of the
  list stay above the card.
- With no recipes yet, My recipes now says to tap **+** to add your first
  recipe, or to start with the sample recipes. It used to say that recipes
  arrive by syncing from a computer.
- The offer at the end of onboarding now leads with the Cook Basic free trial
  instead of Cook Pro, and names the plan: "Try Cook Basic free for 7 days",
  with Basic's price after the trial. Cook Pro is still one tap away under
  "Explore plans".
- When you cook several recipes, the list behind the pot at the top left of
  cooking mode keeps the same order whichever recipe is open: the recipes in
  the order you started them, the one on screen checked. Choosing another
  recipe there now takes you straight to the step you left it at, without the
  recipe sliding down and back up.
- In Kitchen, recipes you're cooking with no timer running stay in the order
  you started them: opening one and closing it no longer moves it to the top.
- A recipe you're cooking, opened from Kitchen, from a timer or from a link to
  a step, now slides up already in cooking mode, instead of showing the recipe
  first and then moving on to the step.

**Fixed**

- On a phone turned sideways, a recipe's page now has a close button at the
  top left. Before, it could not be closed without turning the phone back.
- VoiceOver now names cooking mode's **Previous step** and **Next step**
  arrows, and says when one is dimmed.
- Two equal times in one step ("boil 5 min … rest 5 min") are now two
  separate timers. Before, only the first could be tapped, and both were one
  timer, so the second could not be started while the first ran.
- Ingredients ticked off on a mise en place page stay ticked when you switch
  to another recipe and back, or close the recipe and continue it from
  Kitchen.
- On a mise en place page you can tick an ingredient by tapping anywhere on its
  row, not only on its name, box or quantity.

#### 0.16.0 · 2026-12-03

**Added**

- Your recipes now show in the Files app. With recipes kept in Cook's own storage,
  open Files › Browse and tap **Cook** under Locations: every recipe and photo is
  there as a plain file you can open, edit, copy out or add to. The first time,
  Files asks you to turn the location on. With another recipes folder chosen in
  Settings, the Cook location holds only a note saying that your recipes are in
  that folder.
- Opening a recipe from Files that is already in your recipes folder opens the
  recipe itself, instead of offering to save a second copy.
- Photos in HEIC, HEIF, WebP, AVIF and GIF format now sync with Cook Cloud. Before,
  only JPEG and PNG did, so a photo taken on an iPhone and saved next to a recipe
  stayed on that one device.

**Changed**

- The Cook Pro plan card describes the CookBot allowance as "about 28
  prompts a month" where it said "28 conversations".
- A `.cook` file opened from Files, Mail or AirDrop now just shows the recipe:
  the preview no longer has **Save to Drafts**. To add the file to your recipes,
  tap **+** and **Import a file**, or put it in your recipes folder in Files.
- A recipe opened from a meal plan opens at the amount the plan asks for:
  `@./Pancakes{4%servings}` shows four servings, `@./Pancakes{2}` twice the
  recipe, and `@./Pancakes{}` follows the plan's own scale. A recipe whose
  amount is in another unit, such as `{1%slice}`, opens as before.
- A meal plan shows each recipe by its name alone, without the folders it is
  in, so a line no longer runs out of room.
- What a meal plan says before its first day now sits in a plain card at the
  top, not under an orange day bar with a dot and no name. A day with a name
  but no date no longer ends in a dot.
- A meal plan asking for servings of a recipe (`@./Pancakes{10%servings}`)
  now says "10 servings" next to it instead of "x10", and adds 10 servings'
  worth to the shopping list. Before, it added ten times the recipe. A recipe
  linked with another unit, such as `@./Sauce{150%g}`, now goes on the list
  once instead of 150 times.

**Fixed**

- On a recipe's "Add to list" sheet, adding only its linked recipes (without
  the recipe itself) now adds the amount the recipe asks for. A link asking
  for 4 servings of a 2-serving sauce adds the sauce twice, not four times.
  A link given in another unit, such as `{150%g}`, adds it once.
- A recipe whose photo is a web link no longer holds up the other photos
  in the recipe list while it downloads.
- On a Mac running macOS 15 or earlier, Cook no longer quits as soon as it
  opens.
- A recipe previewed from Files, Mail or Messages starts right under the bar at the
  top, with its title sharp. There was an empty band above the title, and on recent
  iOS versions the title was blurred.
- After you edit a recipe, its photo is the one the recipe now has: removing
  or changing `image:` no longer leaves the old photo on screen until you open
  the recipe again.
- In German and French, the recipe list's empty and sync messages now speak to
  you the same way as the rest of the app (du, vous), instead of switching
  between forms from one tab to the next.
- A recipe on the shopping list stays there when you move it to another
  folder or rename it, in the app or in Files, with the same number of
  servings and the same linked recipes.
- Step photos land on the same steps as in Cook Editor and CookCLI. Every
  section counts when numbering `Recipe.Section.Step.jpg`, an opening note or
  a section of notes only included, so the photos of the sections after one
  are no longer shifted. Photos numbered across the whole recipe
  (`Roast Chicken.3.jpg`) show on recipes with sections too.
- Signing out, or switching sync to another account, right after a sync no
  longer risks a "database disk image is malformed" error the next time you
  turn sync on.
- A recipe whose photo is a web address downloads it once when you open it,
  not twice, and the recipe list's photos no longer wait for it.

### [Cook for Android](https://github.com/cook-md/android-app/blob/HEAD/CHANGELOG.md)

#### 0.22.0 · 2026-12-29

**Added**

- Colours while you write: the recipe and meal plan editor shows ingredients,
  cookware, timers, amounts, sections and meals each in their own colour, so a
  missing bracket is easy to see.
  <img src="changelog/0.22.0/editor-colours.png" alt="A recipe in the editor with its ingredients, cookware and timers in colour" width="300">
- Suggestions while you write: type `@` or `#` in the editor and tap a name
  above the keyboard. Recipes offer the ingredients and cookware you already
  used and the products of your aisles; meal plans offer your recipes first, so
  nobody has to type where a recipe is. The new row also has undo, redo and the
  Cooklang symbols, which are hard to find on a phone's keyboard.
  <img src="changelog/0.22.0/editor-suggestions.png" alt="Two recipes suggested above the keyboard while writing a meal plan" width="300">
- Line numbers in the recipe and meal plan editor.
- Take a copy of all your recipes: Export all recipes, in Settings under Recipe
  Storage, puts them in one .zip with their photos, meal plans and folders. Save
  it to your phone or to Drive. It's there when your recipes are kept in the app
  itself.
  <img src="changelog/0.22.0/export-all-recipes.png" alt="Export all recipes in Settings, under the current folder" width="300">
- The Nutrition tab works out the nutrition of recipes that don't have it, from
  their ingredients. Comes with Cook Basic and Cook Pro.
- Recipes with nutrition values in their metadata show them in a Nutrition tab.
  Settings has a switch to hide it.
- Turn off what you don't use: Settings has a new Features card with a switch
  for the shopping list, meal plans and favourites. Turning a feature off hides
  it. Nothing is deleted: meal plans you already have stay among your recipes,
  and everything comes back when you turn the feature on again.

**Changed**

- Accounts with free sync from before Cook Cloud's plans can now buy a plan
  for what theirs lacks. Their free sync and imports stay if they cancel.
- Short messages such as "Meal plan has been updated" and "Couldn't save the recipe" now all look
  the same. They no longer cover the buttons at the bottom of a recipe, a meal plan or cooking
  mode, and are no longer hidden behind the keyboard.
- Meal plans no longer have a scale button. A plan shows the portions written
  in it, and you can still scale each recipe on its own page. A plan you had
  scaled is back to its written portions.

**Fixed**

- Tapping the back arrow in Settings twice in a row no longer leaves an empty
  screen.
- After you tap a timer's notification, the Recipe tab opens your recipes again.
  It used to stay on Kitchen.
- The first time you use the app, Back goes from any tab to My recipes. It used
  to walk through every tab you had visited.

#### 0.21.0 · 2026-12-25

**Added**

- Sort your shopping list into the aisles of your store with CookBot, which
  comes with Cook Pro. Look through its suggestion, move what belongs
  elsewhere, and accept. When it finds another name for something you have,
  such as spring onion and green onion, your list shows the two as one, unless
  you keep them separate.
  <img src="changelog/0.21.0/aisle-sort.png" alt="Suggested aisles, with the line Same as green onion under Spring onion" width="300">
- Put an item in an aisle yourself: hold it under "Other" on your shopping
  list and pick one. This needs no plan and no connection.
- When you have no aisles yet, the shopping list says how to write them down.
- Add your shopping list to Google Tasks from the share menu, so it's on your
  phone's Google Tasks widget. What's left to buy goes into a "Cook Shopping
  List" list in aisle order, with amounts as notes. Add it again after a
  change: new items take their place, and amounts are updated. Nothing you
  tick in Google Tasks comes back to Cook.

#### 0.20.0 · 2026-12-23

**Added**

- Cook now speaks Italian, Dutch and Swedish. The app follows your phone's
  language; on Android 13 and later you can also pick one just for Cook in
  Settings > App language. The sample recipes and the web pages the app opens
  stay in English.

**Changed**

- The shopping list understands more of what you type. "Parsley 2 bunches",
  "2 cans chopped tomatoes" and "2 cucchiai di olio" are now read as a name and
  an amount, in English, German, French, Dutch, Spanish, Italian, Portuguese
  and Swedish. It still works offline.

**Fixed**

- The Skip button in the first questions no longer breaks over two lines in
  German, or in other languages with larger text.

#### 0.19.0 · 2026-12-18

**Added**

- Choose the language Cook speaks, apart from your phone's: Settings has a new
  App language row that opens Android's language list for the app (English,
  Deutsch, Español, Français or Português) and shows the one in use. On
  Android 13 and later; the same choice is in your phone's Settings under
  Apps › Cook › Language.
  <img src="changelog/0.19.0/app-language.png" alt="Settings with the new Language section: App language, System default" width="300">
- Export a recipe from the menu on its page as a PDF to print or send, with
  its photos, or as text to paste into a message or a note. Both use the
  servings you picked.
  <img src="changelog/0.19.0/export-pdf-text-recipe.png" alt="The first page of a recipe exported as a PDF, with its photo, facts, ingredients and cookware" width="300">
- Share the shopping list as a PDF: the aisles in two columns, each item with
  a tick box, the ones you already have printed ticked.
  <img src="changelog/0.19.0/export-pdf-text-shopping-list.png" alt="A shopping list PDF with its aisles in two columns and three items ticked off" width="300">
- Export a meal plan as a PDF from the menu on its page, to print or send:
  every day with its meals, the recipes and their portions at the plan's
  scale, and its notes.
  <img src="changelog/0.19.0/export-pdf-text-meal-plan.png" alt="A week's meal plan exported as a PDF, each day with its meals and recipes" width="300">
- Write a meal plan in the app: tap + and choose New meal plan. It starts as a
  week from today with breakfast, lunch and dinner, ready for you to add your
  recipes, and is saved to your Plans folder.
  <img src="changelog/0.19.0/meal-plan-editor.png" alt="A new meal plan, starting as a week from today with its meals" width="300">
- Change a meal plan you already have: choose Edit meal plan from the ⋯ menu on
  its page, or Edit from its ⋮ menu in a folder.
- Notes in a recipe show their bold, italics and links. Write
  `> **Make ahead:** keeps *3 days*, see the [video](https://example.com)`,
  or link to another of your recipes with `[Spinach pie](<./Spinach pie.cook>)`
  and tap it to open that recipe, also while cooking. A web address in a note
  can now be tapped on the Steps tab too.
  <img src="changelog/0.19.0/note-formatting.png" alt="A flatbread recipe whose note has bold and italic words, a web link and a link to Spinach pie" width="300">
- See where a link in a recipe's note leads before you open it: press and
  hold the note to get its web and email links with their addresses.
  <img src="changelog/0.19.0/note-link-menu.png" alt="A flatbread recipe with a menu under its note, showing the addresses of the shaping guide and of Write to us" width="300">
- Add your own photos to a recipe. Choose Add photo in the recipe's ⋮ menu for
  its title photo, or in cooking mode's ⋮ menu for the step you are on. Take a
  photo or pick one from your gallery; you can replace or delete it later.
  <img src="changelog/0.19.0/recipe-photos.png" alt="The Add photo sheet over a recipe, with Take photo and Choose from gallery" width="300">

**Changed**

- In the + menu on My recipes, a line now separates what you write yourself, a
  recipe or a meal plan, from the ways to import a recipe.
- Cook now needs Android 9 or later. On Android 8, the version you have keeps
  working, but there are no more updates.
- Search ignores accents: "crepes" finds "Crêpes", and the other way round.
- A recipe with no ingredients or no steps no longer shows an empty Ingredients
  or Steps tab, as cookware and details already did.

**Fixed**

- Tags written as a list, one to a line, as **Create manually** writes them,
  now show on the recipe, on its row in My recipes and in Favourites by tag.
- A link to another recipe opens it however its file is spelled: a link to a
  meal plan, to a file ending in `.COOK`, through another folder, or to a name
  with an accent that was saved on an iPhone or iPad. The same goes for
  recipes in a meal plan and for `cook://my/` links.
- Tapping a link to a recipe that is not there says "Recipe unavailable"
  instead of opening an error page.
- Closing a menu or a sheet with a back swipe no longer sometimes closes the
  whole app.
- With TalkBack on, the bin at the top of the shopping list is now read out as
  "Clear shopping list" instead of as a button with no name.
- A recipe with many lines of details at the top, such as a full nutrition
  table, now shows its title, photo and tags in lists.
- A recipe with an accent in its name, such as "Crème brûlée", keeps its photos
  when the recipe and the photos came from different devices.
- The German, Spanish, French and Portuguese versions read as one app: each
  addresses you the same way on every screen, uses one word for each thing
  (signing in, importing a recipe, your plan), and matches the iPhone app's
  wording. Spanish is now Spain's throughout, and Portuguese is Brazil's.
- In Spanish, French and Portuguese, the Terms of Use and Privacy Policy
  links on the sign-up screen can be tapped again, and so can the "here"
  link on the About screen in German.
- The Scale sheet's button reads as an action in every language, durations
  are abbreviated the same way for one minute as for two, and a few wrong
  translations are fixed, such as Portuguese "dairy-free" saying
  "lactose-free".
- A note written as `> text` in a meal plan now shows as a note, without the
  `>` in front of it, as it does on iPhone.
- Meal plan days show their date as your plan writes it, year first (2026-12-07), on the
  screen and in the PDF, as on iPhone, so 7 December no longer reads as July 12.
- A recipe with a mistake in its text, such as a pan with no name, can be
  opened again. Its page says what is wrong and on which line, shows the text,
  and has a button to fix it; once you save the fix, the recipe is back. The
  editor's preview shows the mistakes while you write, and a recipe you import
  or are sent can be looked at and saved even if it has one.
  <img src="changelog/0.19.0/recipe-mistakes.png" alt="A tomato soup recipe that can't be shown, with the two lines to fix and an Edit recipe button" width="300">
- On a recipe's page you can swipe to the next tab from anywhere below a short
  list, not only on the list itself.
- A recipe you just saved and then renamed, moved or deleted in another app
  no longer stays in Cook as a second copy that can't be moved. It used to
  linger for up to ten minutes when your recipes are in a folder on the phone
  or in a cloud drive.

#### 0.18.0 · 2026-12-13

**Added**

- In a recipe with sections, tap the recipe's name at the top of cooking mode
  to jump to another section.
  <img src="changelog/0.18.0/cooking-mode-bar.png" alt="Cooking mode for a made-up lasagne recipe with the sections menu open under the recipe's name" width="300">
- All ingredients, in cooking mode's ⋮ menu, lists the recipe's ingredients
  as the recipe's page does: each ingredient once, its amounts from every
  section added up, at the size you are cooking.
- On the last step, Finish ends the recipe, as Finish cooking in the ⋮ menu
  does. You land on the recipe's page, where Recipe finished has Undo.
- Cooking more than one recipe? The pot button at the top lists them: tap one
  to go to its cooking mode, at the step you were on.
- With TalkBack, cooking mode's Back, Previous step, Next step and Timer
  buttons now say what they are.
- In cooking mode, a time in a step is a button: tap it to start its timer,
  and it counts down right there in the step. Tap again to pause or go on;
  touch and hold for +1 min and Stop. When the time is up it says so while its
  Time's up card shows.
- The timers button at the bottom shows the time left on your next timer for
  this recipe, and how many are going once there are three or more.
- The timers button opens all of this recipe's timers: start a quick or custom
  timer, see what is running and the recipe's other times, and touch and hold
  a timer to pause it, add a minute or stop it; a timer you added yourself can
  also be changed or deleted, with Undo.
  <img src="changelog/0.18.0/cooking-mode-timers.png" alt="A step of a made-up soup recipe with a running timer in its text and the timers button showing its time" width="300">
- The screen stays on while you cook: the sun at the top of Kitchen keeps
  it on while Cook is open, on any screen of the app. It is on unless you
  switch it off; tap the sun to let the screen turn off as usual, and tap it
  again to keep it on. Cook remembers your choice. Cooking mode keeps the
  screen on as it always has.
  <img src="changelog/0.18.0/keep-display-on.png" alt="Kitchen with the sun filled in and the message Screen stays on while you cook" width="300">
- Done with a recipe? Press and hold it in Kitchen and choose Finish recipe:
  it moves to Recents and its timers stop. Changed your mind? The Recipe
  finished message has Undo, and the recipe comes back, at the
  step you were on, with its running and paused timers. The same menu has
  Open step, and a recipe under Recents has Open recipe.
  <img src="changelog/0.18.0/kitchen-finish-from-kitchen.png" alt="A recipe's menu in Kitchen with Open step and Finish recipe" width="300">
- Finish all recipes, in Kitchen's ⋮ menu, asks first, then puts every
  recipe you are cooking away at once and stops their timers, with Undo.
  Timers you started in Kitchen itself are left as they are.
- If a recipe you are cooking was deleted, or renamed or moved outside the
  app, tapping it in Kitchen says it isn't here, and you can still finish it
  from its menu.
- A recipe you start cooking now waits for you in Kitchen, with the step you
  were on: tap it to go on where you were. When the dish is done, choose
  Finish cooking in cooking mode's ⋮ menu; finished recipes sit under Recents
  with how long you cooked. A recipe left for a day and a half is put away by
  itself, and its paused timers with it, while a recipe with a timer still
  running stays.
  <img src="changelog/0.18.0/kitchen-recipe-waits.png" alt="Kitchen with two recipes being cooked, each at its step with a progress bar, one with a paused timer, and two finished recipes under Recents" width="300">
- Don't want a recipe under Recents? Swipe it left and tap the red tile, or
  press and hold it and choose Remove from Recents. Removed from Recents has
  Undo. The recipe comes back to Recents the next time you cook it.
- Press and hold a timer in Kitchen for everything else you can do with it:
  pause or resume it, give it one more minute, open the recipe step it
  belongs to, or stop or delete it. Edit timer adds time to a timer you set
  yourself, or takes some off, while it keeps counting.
  <img src="changelog/0.18.0/kitchen-timer-actions.png" alt="A timer's menu in Kitchen with Pause, Edit timer, +1 min and Delete" width="300">
- Deleted a timer by mistake? The Timer deleted message has Undo, and the
  timer comes back with the time it would have had.
- Delete all timers, in Kitchen's ⋮ menu, clears every running and paused
  timer at once, with Undo.
- Type a timer's length instead of turning the wheel: the keyboard button
  next to Start switches between the two.
- When a timer runs out while you are using the app, a card comes up at the
  bottom of the screen with the timer’s name and its recipe: Stop, one more
  minute, or, for a timer with a range like 25–30 minutes, the rest of the
  range. The alarm keeps sounding while the card is on screen. Tap the card
  to go back to the step it belongs to. It stays with you as you move around
  the app, and with several timers up it says how many are waiting and shows
  the next one after each answer. While the card is showing, the timer’s
  notification no longer drops down over the screen. In Kitchen, the recipe
  whose timer is up is marked “Time’s up”, and comes to the top of the list.
  <img src="changelog/0.18.0/kitchen-times-up-card.png" alt="Cooking mode at a recipe step with a Time’s up card for a quick timer, with +1 min and Stop" width="300">

**Changed**

- Cooking mode's top bar shows the recipe's name, and under it the section and
  step you are on, where it used to show only the page's title in capitals.
  The orange line under it now fills as you go through the whole recipe,
  instead of starting again in each section.
- In cooking mode, tapping a time in a step starts its timer straight away,
  where it used to open a sheet with a wheel to set it first. To time
  something else, start a custom timer from the timers button.
- Cooking mode's step text is larger and easier to read from a distance, and
  the buttons at the bottom are bigger to tap.
- With no recipes yet, My recipes now says to tap **+** to add your first
  recipe, or to start with the sample recipes. It used to say that recipes
  arrive by syncing from a computer.
- Finishing a recipe in cooking mode while one of its timers is running or
  paused now asks whether to stop its timers. **Stop timers** stops them, and
  Undo on "Recipe finished" brings back both the recipe and its timers.
  **Keep timers** leaves them running in Kitchen, each on a card of its own
  that names the recipe, and the finished recipe goes to Recents straight
  away. In Kitchen, a recipe now has a card only while you're cooking it.
- The Timer tab is now Kitchen: one place for everything that is counting
  down. Run as many timers as you need, start one with a tap (1, 5 or 10
  minutes) or set your own to the second and give it a name. Timers you
  started while cooking a recipe sit together under that recipe; tap it to go
  back to the step. The timer that rings first sits at the top, large, marked
  Next up. Kitchen puts things in that order when you come back to it, or when
  the timer on top is done; a timer you start joins at the bottom until then.
  Timers that have rung wait under Recents to be started again, and swiping a
  timer left removes it.
  <img src="changelog/0.18.0/kitchen-tab.png" alt="The Kitchen tab with a recipe's timer marked Next up, two more timers and one under Recents" width="300">
- A paused timer stays paused when you leave the recipe, close the app or
  restart the phone.
- A timer's notification says which timer it is (“Tea · 4 min”) and has a
  Stop button.
- Timers in cooking mode can be set to the second, and up to 23 hours.
- Tapping a timer’s notification opens the app and leaves the notification
  where it is, Stop button and all, instead of clearing it.
- Cooking mode's mise en place page is now a checklist: tap an ingredient as
  you set it out and it's ticked and crossed off. Each ingredient's prep note
  ("diced", "minced") shows under its name, and an ingredient used with
  different notes, like diced onion and onion rings, gets a row for each.
  Your ticks stay for as long as you're cooking the recipe, also when you
  switch to another recipe and back, or leave cooking mode and resume it.
  Cooking the recipe again starts the list afresh.
  <img src="changelog/0.18.0/mise-en-place-checklist.png" alt="Cooking mode's mise en place for a made-up onion relish, with the minced garlic and diced onion ticked and crossed off and the prep notes under the names" width="300">
- The offer at the end of onboarding now leads with the Cook Basic free trial
  instead of Cook Pro, and names the plan: "Try Cook Basic free for 7 days",
  with Basic's price after the trial. Cook Pro is still one tap away under
  "Explore plans".

**Fixed**

- A timer's alarm now rings at your phone's alarm volume, like the clock
  app's alarms. It used to follow the media volume, so with media turned
  down or muted a timer could run out without a sound.
- A timer’s notification no longer pops up and sounds a second time when its
  alarm stops ringing.
- The screen no longer goes to sleep in cooking mode after you open a timer’s
  notification while cooking mode is already open, or go back from it.
- A timer’s alarm no longer goes quiet before the ring is over when your
  phone’s alarm sound is short: the sound plays again until the ring ends.

#### 0.17.0 · 2026-12-03

**Added**

- Your recipes show up in other apps. The app's own recipes folder appears as
  "Cook" in the system file picker and in file managers that list app folders.
  Open a recipe in a text editor, drop in a `.cook` file, rename or move things
  around: the app picks the change up, and so does sync. While you use a folder
  of your own, "Cook" holds a short README saying where your recipes are and
  how to switch back.
  <img src="changelog/0.17.0/815.png" alt="The system file picker listing the Cook folder with a Dinner folder and Pancakes.cook" width="300">
- Go back to the app's own folder from Settings. With a folder of your own
  selected, "Change" under Recipe Storage now offers "Internal app folder" as
  well as "Choose a folder…". Your folder and its recipes stay as they are.

**Changed**

- A `.cook` or `.menu` file opened from another app, a mail attachment or
  Downloads is now shown as a preview only, with no Save button. To keep it,
  move the file into your recipes folder with a file manager. "Import a file"
  is gone from the + menu for the same reason. Recipes shared by link still
  have Save.
- The Cook Pro plan card describes the CookBot allowance as "about 28
  prompts a month" where it said "28 conversations".
- Tapping a recipe on a meal plan opens it at the amount the plan asks for:
  `@./Pancakes{4%servings}` opens at four servings, `@./Pancakes{2}` at twice
  the recipe. The plan's amount is not kept: opened from the recipe list, the
  recipe is at its own scale again.
- A meal plan shows each recipe by its name alone, without the folders it is
  in, and next to it the amount the plan asks for: "4 servings" for servings,
  "x2" for a number, and any other amount as written ("1 slice").
- What a meal plan says before its first day sits at the top on its own,
  instead of under a "Day 1" bar.

**Fixed**

- Adding a recipe to the shopping list works when a recipe it links to has a
  mistake in it. Before, nothing was added. Now the recipe's own ingredients
  go on the list, with a note naming the linked recipe that couldn't be read.
- Adding photos to clip a recipe no longer closes the app on a phone with
  no app to pick photos with. It now says so, and how to turn the Files app
  back on.
- In cooking mode, a step with no ingredients starts on the left like every
  other step, instead of sitting in the middle of the screen.
- The mise en place page lists each ingredient once, with the amounts added
  up, as the recipe page does. Before, an ingredient mentioned in two steps
  was listed twice.
- In Report problem, the Enter key starts a new line in your message
  instead of sending the form, so you can write a message in paragraphs.
  Send it with the Done button.
- "Last synced … ago" in Settings keeps counting while you look at it,
  instead of staying at "0 secs ago" until something else changes.
- A recipe that links another one by servings, like a burrito with
  `@./Beans{4%servings}`, now adds the right amount of beans to the shopping
  list: four servings of a recipe that serves two is twice that recipe, not
  four times. This holds whether you add the whole burrito or only the beans.
  A link written with another unit, like `@./Salsa{1%jar}`, no longer
  multiplies the salsa.
- After you buy a plan, the paywall keeps showing that it's confirming your
  purchase instead of flicking back to the list of plans. If you picked the
  yearly plan and came back from Google Play without buying, yearly stays
  selected.
- Settings shows the name of the recipe folder you chose, like "Recipes",
  instead of a code like "/tree/primar...ts/Recipes".
- Step photos land on the same steps as in Cook Editor and CookCLI. A photo
  named `Recipe.Section.Step.jpg` shows on that step of that section; before,
  every section after the first repeated the first section's photos. Every
  section counts when numbering, an opening note or a section of notes only
  included. Photos numbered across the whole recipe (`Roast Chicken.3.jpg`)
  now continue into the later sections instead of starting over in each one.
- A recipe timer of 20 seconds, or any time with seconds that aren't a
  multiple of 15, opens with that time instead of 0:00, so it can be started
  from the recipe.
- Every timer alarm rings with sound. Before, when an alarm rang out without
  being dismissed, the next one only vibrated.
- Tapping pause just as a timer reaches zero no longer crashes the app when
  you then tap play. The timer rings as it should.

### [cook.md](changelogs/cook-cloud.md)

#### 0.23.144 · 2026-12-29

**Added**

- The iPhone and Android help pages explain how to save a copy of all your
  recipes as one file, what is in it, and how to put recipes back.
- The help for the iPhone and Android apps explains how to add nutrition
  values to a recipe.

**Changed**

- The Android app's help explains how to turn off features you don't use, and
  how to change the amounts in a meal plan now that a plan has no scale button.
- The iPhone app's help explains how to turn off features you don't use, and
  how to change the amounts in a meal plan now that a plan has no scale button.
- The apps' help says how nutrition is worked out with Cook Basic, and what is
  sent for it.
- The "Add your recipes" page in the phone apps has a card for batch import:
  bring a whole collection from another recipe app, or a list of recipe links.

**Fixed**

- Importing a recipe from an empty photo, for example one that is still
  downloading to your phone, now tells you which photo it is instead of
  reporting a problem on our side.

#### 0.23.143 · 2026-12-28

**Fixed**

- Imports: steps like "place all the ingredients in a blender" now more often
  name the ingredients with their amounts, so they reach your shopping list.
- Imports: when a recipe uses butter in two parts ("4 tablespoons", then "the
  remaining 10"), your shopping list more often has all of it.
- Imports: "half a lemon" in a list of ingredients is saved as ½ lemon.

#### 0.23.142 · 2026-12-28

**Changed**

- When a site won't let us read its recipes, the phone app now tells you how
  to import the page anyway: open it with "Browse the web" and tap "Clip
  Recipe". The website says the same, next to the browser extension.

#### 0.23.141 · 2026-12-27

**Changed**

- Import, Batch import, Kickstart, Download, Contact and the device code page
  look like the rest of the app: the same titles, cards, fields and buttons.
- Signed in, **Pricing** and the other public pages have a "← Your tools" link
  back to the app, and **Download** shows the app's menu.

**Fixed**

- A failed or running batch import no longer shows an empty "Recipes" line.
- The fields of the import forms have names a screen reader can read.
- On Pricing, a long button label wraps instead of being cut off.

#### 0.23.140 · 2026-12-27

**Fixed**

- The help pages no longer show the cook.md logo twice when you are signed in.

#### 0.23.139 · 2026-12-27

**Changed**

- **Settings** is one place now: Account, Preferences, Subscription and API
  keys are tabs of the same page, and the menu has one Settings item instead
  of Subscription, Profile and Sign out. Signing out is on the Account tab.
- Your import preferences and your diet, allergies and other food answers are
  together under Preferences.
- The Subscription page says what your plan includes in plain words, such as
  "50 photo imports a month".

**Fixed**

- The profile form no longer has an email field that looked editable but was
  never saved. To change your address, write to us.
- If your subscription has ended, the Subscription page offers the same plan
  again, not only the other one.

#### 0.23.138 · 2026-12-27

**Added**

- **Conversions**: every recipe you turned into Cooklang while signed in, on
  the web and in the apps, is now listed in one place. Open it, download the
  `.cook` file again, or retry one that failed.
- **Shares**: see the recipe links you made while signed in, copy them again,
  or stop sharing. A stopped link no longer works for anyone.

**Changed**

- The menu on cook.md has names next to its icons, and on a phone it opens
  from the top of the page instead of taking up the left side. It is also
  there when you read a shared recipe while signed in.
- Shared recipes, converted recipes and My recipes now look the same, in the
  font of the rest of the site, with servings buttons and cook mode on all
  three.

**Fixed**

- The link to your recent conversions on the Import page no longer sends you
  to the home page.
- A recipe name with an apostrophe shows correctly in the browser tab.

#### 0.23.137 · 2026-12-26

**Changed**

- When CookBot turns a link or a pasted text into a recipe, or searches the web,
  it now takes a little from your monthly CookBot allowance: about a twentieth
  of what a prompt takes for a recipe, and a fiftieth for a search.

#### 0.23.135 · 2026-12-25

**Changed**

- When a recipe import fails because of a problem on our side, the page says so in plain words. It showed technical text before.

**Fixed**

- Recipe pack answers given without signing in no longer change the allergies and tastes saved in an account with the same email. CookBot uses such answers after the emailed link was opened.
- The refund button on the subscription page works again. A refund that our support makes ends the subscription too.

#### 0.23.134 · 2026-12-25

**Changed**

- The privacy policy says how long Anthropic, which powers CookBot and checks
  imported recipes, keeps what it receives: normally about 30 days.

**Fixed**

- CookBot could fail to answer when your cooking preferences were written
  in a language with non-English letters, or had an emoji or a long dash in
  an unlucky place. It now answers whatever they contain.

#### 0.23.133 · 2026-12-25

**Changed**

- What you write to CookBot, and its answers, are now deleted from our server
  after 3 days instead of 90. The privacy policy says so, and says what CookBot
  gets when you ask it to sort your shopping list.
- Recipe packs no longer bring a ready-made list of store aisles, so your
  shopping list is not sorted for a store that is not yours. To set up your
  own, see "Sort the aisles your way" in Help. Packs you already have stay as
  they are.

#### 0.23.132 · 2026-12-24

**Fixed**

- CookBot in Cook Editor no longer asks you to sign in again when cook.md is
  briefly unavailable.

#### 0.23.131 · 2026-12-24

**Changed**

- After five wrong sign-in codes, the next code we email you has twelve digits
  instead of six. Type or paste it the same way. Once you have signed in, codes
  have six digits again.

**Fixed**

- CookBot in Cook Editor can now turn a recipe link or pasted recipe text into a
  Cooklang recipe. Before, every conversion failed.

#### 0.23.130 · 2026-12-23

**Changed**

- Importing a whole collection now gives every recipe the same checks as a
  single import: missing ingredients and wrong amounts are caught and
  repaired, and a recipe that is only an ingredient list is kept as its list.
- When some recipes of a collection can't be converted, the email says how
  many, and the download has a `failed-recipes.txt` with their names and why.
- CookBot answers a plain nutrition question about a recipe or a meal plan
  with one standard report, where it used to write a new one each time.

#### 0.23.128 · 2026-12-17

**Added**

- History for your recipes on cook.md: open a recipe under My recipes and
  choose History to see its earlier versions, read any of them, see what
  changed, and restore one. The version you had stays in the history.

**Fixed**

- Imports: a saved ingredient list with no cooking steps now gets its amounts
  and ingredients right far more often. "350gm pork ribs", "1 medium clove
  garlic, chopped" and "1 gallon water" reach your shopping list as pork ribs,
  garlic and water, and "300 calories" stays off it.
- Imports: "2 tbsp olive or avocado oil" puts one oil on your shopping list,
  not both.
- Imports: fewer ingredients go missing when a cooking step was saved as a
  note.
- Sync: a change on one device reaches your other connected devices at once.
  It often took up to a minute.

#### 0.23.126 · 2026-12-16

**Changed**

- The privacy policy explains what the Android app does when you add your
  shopping list to Google Tasks: what it reads, what stays on your phone, and
  how to take the access back.

#### 0.23.125 · 2026-12-14

**Added**

- A new guide, Plan Christmas dinner with a menu file: every dish in one
  `.menu` file, scaled for your table, with make-ahead jobs on Christmas Eve,
  one shopping list, and the plan on your iPhone while you cook. Next year
  you start from this year's file.

#### 0.23.124 · 2026-12-13

**Changed**

- The Android help is rebuilt the same way, for version 0.18.0: a short page
  for each task, with new screenshots, and a page of its own for Kitchen and
  timers. Old links still land on the right section.
- The Help & FAQ inside the phone apps calls the timer tab by its new name,
  Kitchen.
- The iPhone and iPad help is rebuilt for the redesigned app: a short page
  for each task (adding recipes, finding them, cooking, Kitchen and timers,
  the shopping list, meal plans, sync), each starting with steps and new
  screenshots. Old links still land on the right section.
- The help centre is grouped into sections: phone apps, adding recipes, on
  a computer, learning Cooklang, and AI tools for developers.
- The "How to add recipes" page and the Help & FAQ inside the phone apps
  describe the apps as they are now: everything starts at the + button on
  My recipes, photo and video imports are marked as part of Cook Basic, and
  the pages say where to copy .cook files you already have. The FAQ gains
  answers on sample recipes, what is free, and meal plans.

**Fixed**

- Cookify keeps an ingredient list with a sentence or two around it (a
  caption with a storage tip, a cookbook teaser that points to a page) as
  a recipe of its lines, instead of failing with "No recipe found".
- Cookify no longer removes a correct amount while tidying a recipe: butter
  listed for the crust, the filling and the topping keeps all three amounts,
  and an ingredient keeps its amount where the recipe first uses it.

#### 0.23.123 · 2026-12-09

**Changed**

- The "page not found" and "something went wrong" pages have a new look,
  with drawings in the style of the home page and links back to cook.md,
  the blog and help.

**Fixed**

- Imported recipes stay in the language they were written in. Some Dutch
  recipes came back translated into Afrikaans, and many imported in bulk
  (from a list of links or another app's export) came back in English.

#### 0.23.122 · 2026-12-08

**Added**

- Pictures in blog posts can have a short caption underneath. The meal
  planning mistakes post now explains each of its three pictures.

#### 0.23.121 · 2026-12-06

**Changed**

- The Cook Editor, CookBot, home and mobile pages show real, readable
  screenshots: a recipe and its source, the shopping list, a week's plan, a
  report checking the plan against targets, and CookBot fixing a plan that
  missed one. The post on saving Instagram recipes shows a caption going
  into Cookify and the recipe that comes back.

#### 0.23.120 · 2026-12-05

**Changed**

- Every blog post has a hand-drawn header illustration, shown above the post
  and beside it in the blog list. Links to a post, the blog or any other
  cook.md page now show a picture card when shared on social media and in
  chat apps.
- A shared recipe's link preview is redesigned: a dark card with the recipe's
  name, time and servings, and its first photo when the recipe has one.
  Links shared before today get the new card too.

#### 0.23.117 · 2026-12-03

**Changed**

- The iOS help explains where to find your recipes in the Files app (a
  location called Cook) and what you can do with them there. It also says
  that opening a `.cook` file from another app shows the recipe without
  adding it, and how to import it to keep it.
- The Android help explains how to open your recipes in a file manager or
  any app's file picker, where they appear as Cook, and that opening a
  `.cook` file from another app only previews it.
- The iOS and Android help and the in-app FAQ say how step photos are
  named in a recipe with sections. Every section counts, also one that
  holds only notes, as in Cook Editor and CookCLI.

#### 0.23.116 · 2026-12-03

**Changed**

- The `/for/` pages are no longer linked from the home page, `/pricing` or
  the footer. The pages themselves are unchanged and stay in the sitemap.

#### 0.23.115 · 2026-12-02

**Changed**

- The post on five common meal-planning mistakes opens with an illustration.

#### 0.23.114 · 2026-12-02

**Added**

- A second gift discount code: `BROWSER` takes 20% off a gift year of Cook
  Basic or Cook Pro until 31 December 2026, with the code already applied
  at cook.md/gift/thebrowser.
- A reader who arrives from an ad that carries a gift discount code is
  shown the offer on blog posts and in the strip above the landing pages,
  with a link to the page where the code is applied.

**Changed**

- The gift pages for an offer (cook.md/gift/recomendo, cook.md/gift/thebrowser)
  say that the year can be bought for oneself.

#### 0.23.113 · 2026-12-02

**Changed**

- cook.md/gift/recomendo says, above the gift form, what the person
  receiving the gift needs (a phone or a computer, no card) and which of the
  two gifts to pick, and notes that the nutrition check matches ingredients
  written in English.
- The CookBot allowance is described as "about 28 prompts a month" where it
  used to say "28 conversations".
- Pages that offer the CookBot trial say it needs a card and that nothing
  is charged until it ends.
- The import page opens with the link field, under the heading "Import a
  recipe".
- The Cook Editor page is shorter: plugins and report templates are one
  block with links to the guides.
- On a computer the home page offers Cook Editor first and the phone app
  second.

**Fixed**

- The Cook Editor and CookBot pages now describe what CookBot reads and
  keeps the same way the help pages do: it can read any file in the folder
  you have open, and conversations are kept for 90 days, then deleted. The
  pages used to say it only saw what you shared and that conversations were
  not stored.
- The pricing, gift, student and diet pages agree on nutrition: nutrition
  data for reports, the API and Cook MCP comes with Cook Basic and Cook Pro;
  nutrition targets checked by CookBot come with Cook Pro.
- The home page and a pricing answer no longer call the mobile apps open
  source. They are free; their source is not public.
- Pricing no longer says Cook Pro writes the shopping list or imports from a
  URL. Both are free.
- On a phone, the CookBot, Cook Editor and pricing pages no longer offer a
  download the phone can't use.

#### 0.23.112 · 2026-12-02

**Added**

- The gift form takes a discount code. `RECOMENDO` takes 20% off a gift
  year of Cook Basic or Cook Pro until 31 December 2026, and
  cook.md/gift/recomendo says what Cook is before the gift form, with the
  code already applied.

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.45.0 · 2026-12-30

**Added**

- **i18n:** add Turkish (tr-TR) UI locale ([#947](https://github.com/cooklang/cookcli/issues/947))
- **server:** limit repeated sign-ins and idle connections
- **server:** make room when many connections are open
- **sync:** link cook.md from the server's own computer

**Fixed**

- **pantry:** see the items of a section written inline ([#948](https://github.com/cooklang/cookcli/issues/948))
- **server:** stricter path, search and startup checks
- **web:** keep buttons, titles and ingredient names on a small phone's screen ([#950](https://github.com/cooklang/cookcli/issues/950))
- **web:** keep the nutrition ring inside its box and tell its slices apart ([#949](https://github.com/cooklang/cookcli/issues/949))

#### 0.44.0 · 2026-12-28

**Added**

- **format:** read nutrition by standard from data files ([#916](https://github.com/cooklang/cookcli/issues/916))
- **recipe:** print headings in the user's language ([#924](https://github.com/cooklang/cookcli/issues/924))
- **web:** choose the nutrition standard ([#918](https://github.com/cooklang/cookcli/issues/918))
- **web:** nutrition dashboard on recipe pages and cards ([#917](https://github.com/cooklang/cookcli/issues/917))
- **web:** show list and mapping metadata as family chips ([#914](https://github.com/cooklang/cookcli/issues/914))
- **web:** show optional ingredients at the step level ([#502](https://github.com/cooklang/cookcli/issues/502))

**Fixed**

- **format:** don't export an unrelated flat key as nutrition ([#933](https://github.com/cooklang/cookcli/issues/933))
- **format:** keep cookware notes in cooklang output ([#928](https://github.com/cooklang/cookcli/issues/928))
- **format:** print named timers as text in every output ([#931](https://github.com/cooklang/cookcli/issues/931)), closes [#930](https://github.com/cooklang/cookcli/issues/930)
- **format:** write LaTeX that compiles for notes and fractions ([#935](https://github.com/cooklang/cookcli/issues/935))
- **lsp:** stop reporting every timer unit as unknown ([#929](https://github.com/cooklang/cookcli/issues/929))
- **server:** answer missing recipes and folders with 404, not 200 ([#915](https://github.com/cooklang/cookcli/issues/915))
- **server:** keep hidden and linked-out folders off the folder pages ([#925](https://github.com/cooklang/cookcli/issues/925))
- **server:** use a pantry created while the server is running ([#926](https://github.com/cooklang/cookcli/issues/926))
- **shopping-list:** expand directories whose name contains a colon ([#908](https://github.com/cooklang/cookcli/issues/908))
- **shopping-list:** infer the output format from every documented -o extension ([#912](https://github.com/cooklang/cookcli/issues/912)), closes [#909](https://github.com/cooklang/cookcli/issues/909)
- **shopping-list:** store and expand accepted optional recipe references separately ([#867](https://github.com/cooklang/cookcli/issues/867))
- **web:** keep recipe lines inside the day cards of a meal plan ([#920](https://github.com/cooklang/cookcli/issues/920))
- **web:** keep the nutrition bubble open when the keyboard scrolls the page ([#944](https://github.com/cooklang/cookcli/issues/944))
- **web:** link a recipe that fails to parse to the editor ([#923](https://github.com/cooklang/cookcli/issues/923))
- **web:** make "Written for N servings" readable in the light theme ([#919](https://github.com/cooklang/cookcli/issues/919))
- **web:** restore the scroll position before the first paint after a scale change ([#913](https://github.com/cooklang/cookcli/issues/913))

#### 0.43.1 · 2026-12-19

**Fixed**

- **sync:** keep photos of types an older sync client does not list ([#907](https://github.com/cooklang/cookcli/issues/907))
- **web:** render &gt; notes in menus as notes ([#905](https://github.com/cooklang/cookcli/issues/905))

#### 0.43.0 · 2026-12-14

**Added**

- **i18n:** add Arabic (ar-SA) UI locale ([#894](https://github.com/cooklang/cookcli/issues/894))
- **i18n:** add Czech (cs-CZ) UI locale ([#893](https://github.com/cooklang/cookcli/issues/893))
- **i18n:** add Simplified Chinese (zh-CN) UI locale ([#892](https://github.com/cooklang/cookcli/issues/892))
- **web:** fit the recipe listing's actions on the title line ([#896](https://github.com/cooklang/cookcli/issues/896))

**Fixed**

- **editor:** draw language-server diagnostics when they arrive ([#886](https://github.com/cooklang/cookcli/issues/886))
- **import:** cooklang-import 0.13.5, amounts in two units as two tags ([#881](https://github.com/cooklang/cookcli/issues/881))
- **report:** seeded cost template prices what it can and flags the rest ([#895](https://github.com/cooklang/cookcli/issues/895))
- **search:** ignore accents when matching ([#845](https://github.com/cooklang/cookcli/issues/845)), closes [#844](https://github.com/cooklang/cookcli/issues/844)
- **server:** keep the cook.md sign-in state away from other sites ([#884](https://github.com/cooklang/cookcli/issues/884))
- **web:** show number and boolean custom metadata as pills ([#839](https://github.com/cooklang/cookcli/issues/839))

#### 0.42.0 · 2026-12-01

**Added**

- range quantities scale and add up (cooklang 0.23.0, spec 0011) ([#865](https://github.com/cooklang/cookcli/issues/865))
- **server:** tag pages, so a recipe can belong to several collections ([#795](https://github.com/cooklang/cookcli/issues/795))
- **ui:** show folder.jpg as a folder's picture in the recipe list
- **ui:** show folder.jpg as a folder's picture in the recipe list
- **web:** show recipe notes in cooking mode ([#855](https://github.com/cooklang/cookcli/issues/855))
- **web:** type, paste and edit items on the shopping list ([#860](https://github.com/cooklang/cookcli/issues/860))

**Fixed**

- **import:** cooklang-import 0.12.0, off the models OpenAI removes on 2027-01-14 ([#834](https://github.com/cooklang/cookcli/issues/834))
- **shopping-list:** count a ring of nested menus once ([#811](https://github.com/cooklang/cookcli/issues/811))
- **shopping-list:** store optional amounts exactly, as the apps do ([#870](https://github.com/cooklang/cookcli/issues/870))
- **ui:** match a folder's picture name in any case
- **web:** link the source name for nested and flat source metadata ([#853](https://github.com/cooklang/cookcli/issues/853)), closes [#848](https://github.com/cooklang/cookcli/issues/848)

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.67 · 2026-12-28

**Fixed**

- **cooklang:** keep a pinned preview pinned when its file is clicked again ([#359](https://github.com/cook-md/editor/issues/359))
- Sentry issues EDITOR-2H, -E, -2J, -1W, -2F ([#358](https://github.com/cook-md/editor/issues/358))

#### 0.1.0-alpha.66 · 2026-12-27

**Added**

- **reports:** food facts, plan recipes without servings, and links that open ([#354](https://github.com/cook-md/editor/issues/354))

#### 0.1.0-alpha.65 · 2026-12-24

**Fixed**

- **cooklang-native:** cooklang 0.23 and nutrition reports that count tins ([#350](https://github.com/cook-md/editor/issues/350))

#### 0.1.0-alpha.64 · 2026-12-23

**Fixed**

- **reports:** list foods without a weight apart from unknown ones ([#344](https://github.com/cook-md/editor/issues/344))

#### 0.1.0-alpha.63 · 2026-12-19

**Added**

- **reports:** built-in nutrition report ([#340](https://github.com/cook-md/editor/issues/340))

#### 0.1.0-alpha.62 · 2026-12-03

**Added**

- **preview:** print and export recipes and menus ([#293](https://github.com/cook-md/editor/issues/293))
- **shopping-list:** name the recipes behind each item ([#294](https://github.com/cook-md/editor/issues/294))

**Fixed**

- **chat:** center the CookBot gate headline ([#291](https://github.com/cook-md/editor/issues/291))
- **chat:** don't load remote images in AI chat replies ([#324](https://github.com/cook-md/editor/issues/324))
- Sentry issues EDITOR-26, -15, -1E, -28 ([#325](https://github.com/cook-md/editor/issues/325))

## November 2026

### [Cook for iOS](https://github.com/cook-md/ios-app/blob/HEAD/CHANGELOG.md)

#### 0.15.0 · 2026-11-30

**Added**

- Choose a recipe's optional ingredients and optional linked recipes when you
  add it to the shopping list. They are listed under "Optional" in the sheet
  that opens from the recipe, unticked, each ingredient with its amount at the
  size you are cooking. Change the recipe's size on the list later and what
  you picked follows it.
- Ranges in a recipe are now real amounts. `@garlic{2-3%cloves}` shows as
  "2–3 cloves", scales with servings (4–6 cloves when doubled) and adds up on
  the shopping list and in mise en place: 2 cloves plus 1–2 cloves is 3–4
  cloves. A range typed with a long dash (2–3) works the same.
- A timer written as a range, such as `~{25-30%minutes}`, counts down from the
  lower end. While it runs, and after it rings, the timer has a "+5 min" button
  that lets it run on to the upper end.
- Add your shopping list to Apple Reminders: the Share button on the shopping
  list has a new "Add to Reminders" item. Everything you have not ticked yet
  goes into a "Cook Shopping List" list in Reminders, one reminder per item
  with the amount as its note, in the order of your aisles. Use it again after
  the list changes and the list in Reminders is brought up to date, with new
  items in their place.
- Add anything to the shopping list, not only recipe ingredients: tap the plus, type
  "Milk 2 l" or "3 lemons", and the amount is picked up as you type. Paste a whole list
  to add it in one go. Items you add yourself join the matching aisle row, and can be
  edited or removed under "Other items" on the Recipe tab. If the same recipes folder is
  on more than one iPhone or iPad, update Cook on all of them before you add your own
  items: an older version of the app damages a shopping list that has them.
  <img src="changelog/0.15.0/shopping-list-manual-items.png" alt="Typing Sugar 1.5kg into the shopping list, with 1.5 kg picked up beside it" width="300">
- Share the shopping list as plain text or as a Markdown checklist, not only as
  a PDF: the Share button on the shopping list now opens a menu with the three.
  Text and Markdown go to the share sheet as text, so you can drop the list
  straight into a message or a note, with the items you have already ticked
  marked as done.

**Changed**

- The shopping list PDF has a new look: two columns, so a week's shopping
  usually fits one printed page, with each amount lined up on the right and
  the date at the top. Items you have already ticked print ticked and greyed
  out, and the header now carries the app's real name, Cook.
  <img src="changelog/0.15.0/shopping-list-pdf.png" alt="A shopping list PDF with aisles in two columns and three items ticked off" width="400">

**Fixed**

- A step timer written as a range no longer shows as "0 minutes" on the recipe
  screen, and a timer with a fraction ("1.5 hours") keeps its half hour there.
- An ingredient or piece of cookware written as optional (`@?chives`,
  `#?whisk`) shows under its own name, without a stray "?" in front.
- Optional ingredients and optional linked recipes are left off the shopping
  list unless you picked them. What you picked in another Cooklang app such
  as CookCLI is listed at the amount you chose there, and a picked recipe
  brings its ingredients.
- When choosing the folder for your recipes hands the app a file instead of
  a folder, the app says so and asks for a folder. Before, it took the file,
  showed an empty recipe list and could not save anything.
- When the app can no longer open the folder your recipes are in, it tells
  you at launch and points you to Settings to choose it again, instead of
  showing an empty recipe list with no explanation.
- Adding a meal plan or a recipe to the shopping list no longer freezes the
  app while its recipes are read. With a long plan in a slow folder that
  could last five seconds.
- Items written straight into the shopping list by other Cooklang tools now show up in
  the app, and an amount written with one under a recipe reads "2 l" instead of "2%l".
- Two worded amounts for the same ingredient ("a pinch" and "to taste") are now listed
  with a space after the comma.

#### 0.14.1 · 2026-11-19

**Fixed**

- Signing in with a large recipe library no longer stops at "Unexpected sync
  error" over an empty list. Recipes and photos now arrive in batches and
  show up as they download, and a sync interrupted by leaving the app picks
  up where it stopped instead of starting again.

#### 0.14.0 · 2026-11-17

**Added**

- Cooking mode now shows a recipe's notes. Each note gets a page of its own,
  in the place the recipe has it: before a step, between steps, or at the
  end. Notes that sit together share one page, and step numbers stay as they
  were. A web address in a note is a link you can tap.
- A Browser tab on Clip Recipe: browse to a recipe — including on sites you
  are signed in to — and clip it straight from the page. Select part of the
  page first to clip only that. "Browse the web" in the plus menu opens it.
  <img src="changelog/0.14.0/clip-recipe-browser.png" alt="A recipe page open in the Browser tab of Clip Recipe, with the Clip Recipe button below it" width="300">
- The app asks for a rating once you have added to the shopping list a few
  times: on the third addition, and once more on the fiftieth.

**Changed**

- "Start free trial" at the end of setup now opens the App Store sheet for
  the plan the card names, in one tap. If you close the sheet, you see all
  the plans. Once you have subscribed, setup ends and your recipes open.
  The card also has a sign-in link, Terms of Use, Privacy Policy and
  Restore.
- The plans screen now says that sync covers your shopping list as well as
  your recipes.
- Siri no longer reads the step aloud when you ask for the next or previous
  one in cooking mode. Say "Read the step in Cook" when you want to hear it.
- The free-trial card at the end of setup now says what the trial gives you:
  "Try all app features free for 7 days".

**Fixed**

- A section that has only notes and no steps is no longer missing from the
  recipe's steps.
- Sync no longer stops with "Sync error" after you leave the app and come
  back to it. Two sync sessions could end up running at once and block each
  other.

### [Cook for Android](https://github.com/cook-md/android-app/blob/HEAD/CHANGELOG.md)

#### 0.16.0 · 2026-11-30

**Added**

- Add anything to the shopping list without a recipe. Tap + on the Shop list tab and type
  "Milk 2 l", "3 lemons" or just "Bread": the amount is picked out as you type and the item
  lands in its aisle, added to a row of the same name if there is one.
  <img src="changelog/0.16.0/851-add-ingredient.png" alt="Typing Milk 2 l into the shopping list, with the amount picked out beside the field and the sugar just added highlighted in its aisle" width="300">
- Paste a whole list into the same field to add it in one go. Each line becomes an item you can
  fix or remove before adding, and Undo takes them all back.
- Items you added by hand are listed under "Other" on the Recipe tab. Long-press one to edit or
  delete it, or swipe it left to delete; the group's menu deletes them all.
- Choose which optional ingredients to buy. A recipe can mark an ingredient or
  a linked recipe as optional (`@?chives{2}`, `@?./Sauces/Aioli{}`); Add to
  list on the recipe now asks which of them you want, next to the linked
  recipes, and leaves the rest off the list.
  <img src="changelog/0.16.0/856-optional-ingredients.png" alt="The Add to list sheet with chives, parmesan and aioli under “Optional”" width="300">
- An amount a recipe gives as a range, such as 2–3 cloves of garlic, now works like any other
  amount. Both ends follow when you scale the recipe, tapping the amount scales the recipe by
  its lower end, and it reads "2–3 cloves" everywhere.
- The shopping list adds ranges up. Two recipes that need 2–3 cloves of garlic and one that
  needs 1 make "garlic 5–7 cloves", and so does a clove you typed in yourself.
- A recipe that uses another recipe a range of times, such as 2–3 batches of sauce, adds the
  lower number to the shopping list, the same as the iPhone app.
- A timer for a range of time, such as 25–30 minutes, starts at 25 minutes. When it goes off
  you can add the 5 minutes that are left, or restart it.

**Changed**

- The share button on the shopping list now opens a menu with two ways to send the list.
  "Export as text" sends what is still to buy as plain lines under each aisle name, leaving
  out what you have ticked off. "Export as Markdown" sends the whole list as a checklist: each
  aisle is a heading and each item a tick box (`- [ ] Milk, 2 l`), so it pastes into a notes
  app as a list you can tick off. In both, an item with no amount is just its name, without a
  stray comma after it.
- Optional ingredients are no longer bought unless you pick them. Until now an
  optional ingredient went on the shopping list like any other; now it is on
  the list only when you tick it while adding the recipe, as in CookCLI and
  the iOS app. Recipes already on your list stop counting their optional
  ingredients too.
- A dish a meal plan marks as optional (`@?./Desserts/Cake{}`) is no longer
  bought when you add the whole plan to the shopping list.

**Fixed**

- Signing in to a large recipe library no longer ends in "Unexpected sync error" over an empty
  list. Recipes now appear as they download, and if the app is closed partway, the next sync
  picks up where it stopped.
- A shopping list that holds only items with no recipe, such as ones typed in on another
  device, no longer shows as empty.
- An amount another app or tool wrote on the shopping list as a fraction ("1/2 cup") now adds
  up with the same ingredient from your recipes, instead of showing beside it as text.
- An optional ingredient chosen in CookCLI is no longer counted twice on the
  shopping list.
- The shopping list no longer runs two ranges of one ingredient together as "2-32-3 cloves".
- A step timer for part of an hour, such as 1.5 hours, now runs for an hour and a half, not
  two hours.
- The timer sheet for a step timer with no name is titled "Timer", not "Timer - ".
- Tapping an amount written as a fraction, such as 1/2 tsp, to scale the recipe now works.
  Before, Save said the number was not valid and the plus and minus buttons did nothing.
- Setting up your first recipes on a slow connection no longer gives up after two
  minutes and hands you the sample recipes instead of the ones picked for you.
- A file in a Google Drive recipes folder that Drive cannot open as a plain file,
  such as a Google Doc named like a recipe, is now left out. Pulling to refresh
  My recipes showed an error every time while one was there.

#### 0.15.0 · 2026-11-17

**Added**

- Cook mode now shows a recipe's notes, on pages of their own in the place they have in the
  recipe. A web address in a note opens in the browser.
- A Browser tab on Clip Recipe: browse to a recipe, including on sites you are signed in to or
  that sit behind a paywall you subscribe to, and clip it from the page. Select part of the
  page first to clip only that. "Browse the web" in the + menu on My recipes opens the
  tab.
  <img src="changelog/0.15.0/847-browser-tab.png" alt="The Browser tab on Clip Recipe showing a recipe page for lemon garlic spaghetti, with the Clip Recipe button below it" width="300">

**Changed**

- Cook mode no longer opens a section with an empty ingredients page when the section uses
  no ingredients.
- "Skip" on any of the questions after "Get started" now closes them and opens an empty recipe
  list, so you can start with only your own recipes. "Get sample recipes" there asks the
  questions again, and "Skip" brings you back to the list without adding anything.
- The free-trial card at the end of setup now says what the trial gives you: "Try all app
  features free for 7 days".
- "Start free trial" on that card now opens the Google Play purchase for the plan the card
  describes, in one tap. If you close the Play sheet you see all plans, as before. Once a plan
  is bought, setup ends and your recipes open.
- The free-trial card now spells out the terms ("No charge today, then … Auto-renews … until
  canceled"), links to the Terms of Use and Privacy Policy, and offers "Already have an
  account? Sign in" when you are signed out. If the account you sign in to already has a
  plan, the card goes away.
- The plans screen now says that sync covers your shopping list as well as your recipes.

**Fixed**

- Stopping a paused timer no longer closes the app.
- A timer that finishes on a phone with no alarm sound set no longer closes the app; it
  vibrates and shows its notification.
- Tapping play on a timer whose time has gone back to zero no longer closes the app.
- On a phone without a system file picker, choosing a recipe folder or importing a file now
  shows a message instead of closing the app.
- A recipe whose title has a `:`, `?` or a similar character no longer shows up twice in a
  folder you chose yourself, and can be moved or renamed straight after it is saved.

### [cook.md](changelogs/cook-cloud.md)

#### 0.23.110 · 2026-11-30

**Fixed**

- Imported recipes keep both parts of an amount like "1 cup plus 2
  tablespoons": each part is tagged, so the shopping list and scaling are
  right, and a part the converter left out is now caught. "1 + 1/4
  cups" and decimal commas ("37,5 g") now scale.
- A link to a PDF now says "This link is a file, not a web page" instead of
  "No recipe found", and a site that blocks our importer is no longer
  reported as a page that does not exist.

#### 0.23.107 · 2026-11-26

**Added**

- A "Give Cook for the holidays" banner above the landing-page nav, linking
  to the gift page. It comes down by itself after 31 December 2026.

#### 0.23.106 · 2026-11-26

**Changed**

- Importing from Paprika, Mealie, Crouton, Nextcloud Cookbook, Cookmate,
  Copy Me That, Recipe Keeper and Plan to Eat brings over more of each
  recipe: its photo (Plan to Eat only links photos, so they stay behind),
  description, servings, prep and cook times, and tags or categories, as
  imports from Mela already did. Servings now come over from Mela and
  Tandoor too.
- One recipe your import can't read no longer fails the whole file: it is
  skipped, and the rest come through.

**Fixed**

- Mealie backups, Cookmate backups and HTML exports, and a zipped Nextcloud
  Cookbook folder no longer say "no recipes found". A Crouton "Export all" ZIP and a single
  Paprika recipe file can be uploaded too.

#### 0.23.105 · 2026-11-26

**Fixed**

- Signing in to Cook Sync from your computer no longer sometimes drops you
  on the dashboard instead of the "Sign in to Cook Sync Agent" page, which
  left the app signed out.
- Importing a Tandoor export brings over every recipe with its ingredients,
  steps, tags, times and photo. Before, the full export said "no recipes
  found", and a single recipe came out empty.

#### 0.23.104 · 2026-11-24

**Fixed**

- Kickstart packs keep to the time you gave for each meal more often: a
  "5–10 minute" breakfast now gets 10-minute recipes instead of 20-minute
  ones, and a vegan pack with a 30-minute limit no longer fills up with
  45-minute dishes.
- A meal you said you have an hour or more for (or batch-cook ahead) is no
  longer filled with the quickest recipes.
- Recipes made with dashi, fish sauce or oyster sauce are now treated as
  containing fish or shellfish, so they stay out of packs for people who
  avoid them, and out of vegetarian packs.

#### 0.23.103 · 2026-11-24

**Added**

- A gift year now ends with two emails to the recipient: the one a week
  before, and a second on the last day, with the link to subscribe.

#### 0.23.102 · 2026-11-24

**Added**

- New on the blog: five common meal-planning mistakes, shown on one ordinary
  week of full days (breakfast, lunch, dinner and snacks) scored with Core
  Vitals, with the changes that took it from 8 to 13 of 17 targets.

**Fixed**

- Redeeming a gift works. In 0.23.100 and 0.23.101 the "Start my year" button
  answered "The change you wanted was rejected" in every browser.

#### 0.23.101 · 2026-11-23

**Fixed**

- The gift page's "Continue to payment" button opens the payment page. In
  0.23.100 it answered "The payment page could not be opened" for everyone.

#### 0.23.100 · 2026-11-23

**Added**

- You can give someone a year of Cook Basic or Cook Pro at cook.md/gift. It is
  one payment that does not renew, sent by email on the day you choose or
  printed, and redeemed at cook.md/redeem without a card.

#### 0.23.99 · 2026-11-22

**Fixed**

- The blog was fact-checked, all 20 posts. Posts no longer say recipe
  imports are part of Cook Pro or that Kickstart gives fifteen recipes,
  the CookBot post says what it can read in your folder, and the Paprika
  and meal-kit comparisons use the vendors' current plans and prices.
- The help pages were checked against the released apps and corrected.
  The iOS and Android pages and the in-app FAQ describe the apps as they
  are now: no storage chooser, recipes can be written and edited on the
  phone, the shopping list syncs, and which imports need a plan.
- The CookBot help says what CookBot can read (any file in the folder you
  have open) and that conversations are kept for 90 days. It used to say
  only shared files were sent and nothing was stored.
- The Sync Agent, Cook Editor, Cookify, Cook MCP, Nutrition API, plugin
  and report-template pages no longer give commands, file paths, limits
  or code samples that do not work. Cook MCP is no longer said to work
  with ChatGPT.

#### 0.23.93 · 2026-11-20

**Added**

- A guide to checking a meal plan against daily nutrient targets, at
  `/help/guides/nutrient-targets`.

#### 0.23.92 · 2026-11-18

**Fixed**

- A sign-in form sent twice no longer shows "Code has expired". Sign-in codes
  last 10 minutes.

#### 0.23.91 · 2026-11-17

**Changed**

- Converting a recipe on the web without signing in is limited to 10 a day.
- The pricing page and the sync help now say that sync covers your shopping
  list as well as your recipes.

#### 0.23.90 · 2026-11-14

**Added**

- The apps page shows a QR code to the store when you open it on a computer.
- The convert page links to the Recipe Clipper browser extension.

**Fixed**

- A message sent through the contact form while signed in may contain links.

#### 0.23.89 · 2026-11-14

**Fixed**

- An import that fails now says why.
- The error page says so when a page or a text holds no recipe.

#### 0.23.88 · 2026-11-13

**Added**

- Bulk import from a pasted list of recipe links, up to 100 at a time. You get
  an email with a zip of `.cook` files, and a `failed-links.txt` naming the
  links that did not convert.

**Fixed**

- An amount written as `6-1/2` is read as a number.
- Converting units keeps a container's count ("2 cans" stays 2 cans).
- A source that is only a list of lines, with no method, keeps its lines
  instead of being refused.

#### 0.23.86 · 2026-11-12

**Fixed**

- Importing a text that is only a link imports the page behind the link.
- Saving an edited recipe keeps its line breaks.

#### 0.23.84 · 2026-11-10

**Added**

- cook.md accepts recipes sent by the Recipe Clipper browser extension.

#### 0.23.82 · 2026-11-10

**Added**

- The home page shows your tools as tiles once you are signed in.
- Bulk import is linked from the home page, the sidebar, the convert help and
  the import form.

#### 0.23.81 · 2026-11-09

**Added**

- Bulk import takes a zip of your own text and Markdown files.

**Changed**

- Bulk import converts up to 2,000 recipes a month.

#### 0.23.80 · 2026-11-08

**Fixed**

- A site that blocks the importer is reported as that, instead of "No recipe
  found".

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.41.0 · 2026-11-07

**Added**

- add some days of a meal plan to the shopping list ([#611](https://github.com/cooklang/cookcli/issues/611))
- **server:** search results page with recipe cards and pictures ([#829](https://github.com/cooklang/cookcli/issues/829)), closes [#828](https://github.com/cooklang/cookcli/issues/828)

**Fixed**

- **deps:** update self_update to 1.3, so zip moves past its advisories ([#827](https://github.com/cooklang/cookcli/issues/827))
- **i18n:** repair Greek locale on main ([#821](https://github.com/cooklang/cookcli/issues/821))
- **server:** render cookware notes in web frontend ([#815](https://github.com/cooklang/cookcli/issues/815))

#### 0.40.0 · 2026-11-03

**Added**

- **i18n:** add Greek translation

**Fixed**

- **aisles:** take no typing or Save in the text tab until the file is in ([#797](https://github.com/cooklang/cookcli/issues/797))
- **build:** write the search index in path order ([#807](https://github.com/cooklang/cookcli/issues/807))
- **editor:** never write back a recipe renamed or deleted in another tab ([#809](https://github.com/cooklang/cookcli/issues/809))
- **editor:** send the pending text before asking for completions ([#805](https://github.com/cooklang/cookcli/issues/805))
- **editor:** show the save status in the page's language
- empty the checked log on Clear instead of removing it ([#814](https://github.com/cooklang/cookcli/issues/814))
- keep the shopping list's owner when rewriting it ([#814](https://github.com/cooklang/cookcli/issues/814))
- list recipes when the collection is on a Windows network drive ([#787](https://github.com/cooklang/cookcli/issues/787))
- recipe and ingredient names in any script ([#803](https://github.com/cooklang/cookcli/issues/803))
- **server:** keep a file's owner when the server rewrites it ([#814](https://github.com/cooklang/cookcli/issues/814))
- **server:** name the language cookie cook_lang so other apps can't shadow it ([#800](https://github.com/cooklang/cookcli/issues/800)), closes [#799](https://github.com/cooklang/cookcli/issues/799)
- **web:** name every form field and hide decorative icons from screen readers ([#801](https://github.com/cooklang/cookcli/issues/801))

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.61 · 2026-11-27

**Added**

- **shopping-list:** merge free-hand lines into the generated list ([#283](https://github.com/cook-md/editor/issues/283))

**Fixed**

- **shopping-list:** keep free-hand lines through the plugin API ([#276](https://github.com/cook-md/editor/issues/276)) ([#277](https://github.com/cook-md/editor/issues/277))

#### 0.1.0-alpha.60 · 2026-11-14

**Fixed**

- **cooklang:** recover the language server instead of failing every keystroke ([#263](https://github.com/cook-md/editor/issues/263))

#### 0.1.0-alpha.59 · 2026-11-11

**Fixed**

- **preview:** stop header badges and actions overflowing in narrow panes ([#261](https://github.com/cook-md/editor/issues/261))

#### 0.1.0-alpha.58 · 2026-11-08

**Fixed**

- editor errors reported in Sentry on alpha.57 ([#252](https://github.com/cook-md/editor/issues/252))

## October 2026

### [Cook for iOS](https://github.com/cook-md/ios-app/blob/HEAD/CHANGELOG.md)

#### 0.13.0 · 2026-10-14

**Added**

- Favourites: tap the heart on a recipe to keep it, and find it on the new
  Favourites tab, as one list or grouped by tag, with its own search. They
  are saved in a `.bookmarks` file at the root of your collection, so they
  travel with your recipes.
- Manage your recipes in the app: create, edit, rename, move and delete
  recipes, move and delete folders, and import a `.cook` file from Files.
  Photos and favourites follow along, and most actions can be undone.
- Search your whole library by title, ingredient or tag, by typing or by
  voice, with recent searches and recently opened recipes ready before you
  type.
- Swipe a recipe or meal plan to add it to the shopping list, favourite it or
  delete it, or hold it for more.

**Changed**

- A new look for the recipe list, the recipe screen, meal plans and the empty
  shopping list. Steps sit on cards, and a recipe a step links to opens with
  a tap.
- "+" on the recipes tab opens a menu: create a recipe, import from a link,
  paste text, scan a photo or pick a file.
- Adding a recipe with linked recipes to the shopping list asks which of them
  to include, and the list keeps exactly what you chose.
- The ingredients and cookware tabs are each one list for the whole recipe,
  with linked recipes first.
- The recipe list shows each recipe by the title written in it.
- A shared recipe zip includes the step photos.

**Fixed**

- Step photos show on recipes without section headings, named
  `Recipe.2.jpg` or `Recipe.1.2.jpg`.
- Menus and `.webp` / `.heic` photos download from iCloud to your other
  devices like `.cook` files and `.jpg` photos.
- A photo set with `image:` at the top of a recipe shows on its screen again.
- On iPad, recipes and Settings open in a larger window, and opening a folder
  no longer makes the list jump.

#### 0.12.0 · 2026-10-07

**Added**

- Clip Recipe has a Text tab: paste a recipe from a note, a message or an
  email and it is turned into a Cooklang recipe.
- Share selected text from another app to Cook and it is converted straight
  away. If you're not signed in and hit the import limit, the text is carried
  into the app so you can sign in and finish there.
- Getting started asks three more questions — allergies, how much time you
  have on a weeknight, and what you'd like Cook to help with — so your first
  recipes fit you better. Recipes with an allergen you pick are left out.
- When your starter recipes are ready, a summary shows how many were added,
  what they were matched to and what to try next. If you don't have a plan
  yet, you can look at the plans from there — or start a free trial, when one
  is available to you.

**Changed**

- Meal plans are free for everyone: every day opens in full and Add all
  ingredients works, signed in or not.
- Hidden files and folders (names starting with a dot) no longer appear in
  your recipe list or in folder counts.

**Fixed**

- Sharing a recipe link to Cook while signed out and hitting the import limit
  now offers to sign in: it opens Cook, which signs you in and imports the
  recipe.
- Opening a folder in a large recipe library no longer freezes the app. Cook
  now reads only the folder you're looking at, and loads each recipe's picture
  as its row appears.
- A folder is no longer hidden when a recipe next to it has the same name.
- Recipes and meal plans whose file extension isn't lowercase, like
  `Pancakes.COOK`, now show up.
- Two recipes in the same folder with the same title no longer collapse into
  one row.
- Cook opens again on iPhones and iPads running iOS 16. It crashed at launch
  while the crash reporter catalogued the app's screens.
- Turning sync on while your recipes live in a custom or iCloud folder no
  longer freezes the app while they are copied over.
- Starting to cook no longer freezes the app while step photos and the aisle
  list are read from a slow folder. Each step's photo appears as you reach it.
- Signing in from the plans screen at the end of getting started brings you
  back to your summary instead of jumping straight to your recipes.
- Tapping "Start cooking" while the plans screen was still opening could stop
  every later plans screen from opening until you relaunched the app. The
  summary now waits for the plans screen to close first.
- The one-time plans offer is no longer used up when the plans could not be
  loaded.
- A recipe with ".cook" in the middle of its name, like `Dr.Cook's Chili.cook`,
  now shows its full name.
- A recipe whose name ends in `.menu` or `.cook` before the extension, like
  `Sunday.Menu.cook`, is found again from the shopping list.
- Opening a recipe that iCloud hasn't downloaded yet no longer freezes the app
  while the file is fetched.

#### 0.11.1 · 2026-10-02

**Added**

- Siri: move between cooking steps and finish cooking by voice.
- "What's new" in Settings → About opens this changelog.
- Hit the import limit without an account? You can now sign in for free
  to keep importing, and the import picks up where it stopped.

**Changed**

- The import gates (photo and social-link imports) use the same wording as the
  web converter.
- Signed-out users are asked to sign in at feature gates instead of being shown
  the purchase paywall.
- Sign-in and import prompts no longer suggest that an account alone
  brings sync, photo imports or meal plans: sync comes with Cook Basic, photo
  and social-link imports with a Cook Cloud plan.

**Fixed**

- Changes in a recipe folder are picked up reliably again.
- Turning on sync no longer freezes the app while it checks a large recipe
  folder.
- Importing a recipe after your cook.md session expired no longer fails with a
  message about image clipping: you're asked to sign in again, and the import
  carries on.
- Importing too quickly now tells you how many seconds to wait.
- Importing a social media link while signed out asks you to sign in,
  instead of stopping after the spinner with nothing on screen.

### [Cook for Android](https://github.com/cook-md/android-app/blob/HEAD/CHANGELOG.md)

#### 0.14.0 · 2026-10-15

**Added**

- Favourites: tap the heart on a recipe page, or use the ⋮ menu on a recipe row, and find
  your saved recipes in the new Favourites tab, optionally grouped by tag. They are kept in
  a `.bookmarks` file in your recipe folder, so the iOS app and the editor see the same list.
- Search: tap the search bar on Recipes or Favourites to find recipes by title, ingredient,
  tag or any word in them, or tap the microphone to search by voice. Before you type, it
  shows your recent searches and the recipes you opened last.
- Write a recipe on your phone with + → Create manually, and edit any recipe's text from the
  ⋮ menu on its page, with a preview before you save.
- The + menu on My recipes also offers Paste and convert, Scan from a photo and Import a file.
- Rename, move or delete a recipe from its ⋮ menu; its photos come along, and Undo brings it
  back.
- Press and hold a folder to move it, copy its link, or delete it.
- Adding a recipe that uses other recipes, like a dressing, to the shopping list asks which
  of them to buy for, so you can skip the ones you already have.
- Swipe a menu right to put the whole menu on the shopping list.
- Tap a linked recipe in the ingredients or steps to open it.
- A More details tab on the recipe page shows extra notes from your recipe file.

**Changed**

- The recipe page, My recipes and the menu page have a new look. Recipe pages show one
  ingredient list, larger photos and easier-to-read steps; recipe rows show time, servings
  and tags.
- Swiping a recipe now reveals a button: swipe right for Add to list, left for Delete (or
  Remove on Favourites).
- Pressing and holding a recipe opens the same menu as its ⋮ button.
- Add to list shows a short message with Undo instead of a pop-up.

**Fixed**

- Photos saved as HEIC, the iPhone's default, now show on recipes (Android 9 and newer).
- The shopping list counts the same ingredients as the iOS app for recipes that use other
  recipes, and finds them when their files end in capitals, like `Pancakes.COOK`.
- The tabs at the bottom of the screen stay in place inside a folder.
- If Add to list can't save the ingredients, the recipe page now says so.
- The welcome, paywall and getting-started screens reach the bottom of the screen with
  gesture navigation, without a pale strip above the home bar.

#### 0.13.0 · 2026-10-08

**Added**

- Getting started now asks about allergies, how much time you have on weeknights
  and what you want help with, so your first recipes fit better — and ends on a
  "Your cookbook is ready" page showing what was added for you.
- Clip a recipe from plain text: the clip screen has a new Text tab where you paste a
  recipe copied from a note, a message or an email, and the app turns it into a recipe
  you can cook from.

**Changed**

- Recipes in a folder are listed in file-name order. A recipe whose `title:` differs
  from its file name shows the title but sits where the file name sorts.
- In meal plans, notes are `-- note` lines, as in the Cook Editor and CookCLI; a `> note`
  line now shows as plain text.
- Meal plans are now free for everyone, signed in or not: every day of a plan is
  open, and you can add a whole plan to your shopping list without a plan or an
  account.

**Fixed**

- Adding a meal plan to the shopping list now buys what the plan says: a dish ordered
  by servings (`{4%servings}` of a recipe that serves two) is added twice, not four
  times, matching the portion shown on the plan.
- Opening your recipes, or a folder of them, is fast however many recipes you
  have: the app now reads only the folder on screen, and only the recipes you
  can see, instead of every recipe in the library. Rows show their file name
  first and fill in the title and photo as they come into view.
- Meal plans are read the same way as in the Cook Editor, CookCLI and the iPhone
  app: a dish ordered by servings (`{4%servings}`) shows how many times the
  recipe is cooked, meal times (`Dinner (19:00):`) are shown, and `-- notes`
  appear as notes.
- The "preparing your recipes" screen at the end of onboarding no longer closes
  after a second or two with the bar half full: it stays up long enough to read
  the cooking facts and fills the bar before your recipes open.
- Turning sync on when your sign-in has lapsed now asks you to sign in again
  instead of showing an error screen that came back every time you closed it.
- Your starter recipes are no longer lost to a slow connection: the download at
  the end of getting started now waits as long as a recipe import does, instead
  of giving up after ten quiet seconds and handing you the demo recipes.
- If the folder you picked for your recipes stops answering — its storage app
  was removed, or the folder itself was deleted — the app now notices on the
  first save and shows the "pick your folder again" banner, instead of failing
  the save with a generic error.

#### 0.12.2 · 2026-10-02

**Added**

- "What's new" in Settings → About opens this changelog.
- Hit the import limit without an account? You can now sign in for free
  to keep importing, and the import picks up where it stopped.
- Meal plans for today and tomorrow now appear at the top of My recipes, so
  tonight's dinner is one tap away.

**Changed**

- Onboarding and sign-in prompts no longer suggest that an account alone
  brings sync, photo imports or meal plans: sync comes with Cook Basic, photo
  and social-link imports with a Cook Cloud plan.

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.39.0 · 2026-10-24

**Added**

- a menu can use another menu as one of its meals ([#609](https://github.com/cooklang/cookcli/issues/609))
- **format:** show exact fractions the same way in every output ([#677](https://github.com/cooklang/cookcli/issues/677))
- **pantry:** list items as rows, like the aisle page ([#653](https://github.com/cooklang/cookcli/issues/653))
- **pantry:** new sections from Add item, rename sections, edit pantry.conf as text ([#629](https://github.com/cooklang/cookcli/issues/629))
- publish a JSON Feed at feed.json next to the Atom and RSS feeds ([#679](https://github.com/cooklang/cookcli/issues/679))
- **release:** version the binary archives and name them by platform ([#650](https://github.com/cooklang/cookcli/issues/650))
- **server:** --proxy-strips-prefix for proxies that remove --url-prefix ([#773](https://github.com/cooklang/cookcli/issues/773)), closes [#772](https://github.com/cooklang/cookcli/issues/772)
- **shopping-list:** --from / --to for some days of a menu ([#612](https://github.com/cooklang/cookcli/issues/612))
- **ui:** open sub-recipes and shopping list recipes at their scale ([#686](https://github.com/cooklang/cookcli/issues/686))
- **web:** ask before leaving a page with unsaved changes ([#674](https://github.com/cooklang/cookcli/issues/674)), closes [#519](https://github.com/cooklang/cookcli/issues/519)
- **web:** choose optional ingredients for the shopping list
- **web:** choose optional ingredients for the shopping list

**Fixed**

- **build:** advertise the web feeds on static pages built with --feed ([#676](https://github.com/cooklang/cookcli/issues/676)), closes [#595](https://github.com/cooklang/cookcli/issues/595)
- **ci:** build the Linux glibc binary in manylinux_2_28 ([#662](https://github.com/cooklang/cookcli/issues/662))
- **ci:** give each release target its own Rust cache ([#657](https://github.com/cooklang/cookcli/issues/657))
- **cli:** resolve config from -b for every command ([#734](https://github.com/cooklang/cookcli/issues/734))
- collapse runs of spaces in names typed for new files ([#768](https://github.com/cooklang/cookcli/issues/768))
- **completions:** exit cleanly when the output pipe closes
- **completions:** exit cleanly when the output pipe closes ([#708](https://github.com/cooklang/cookcli/issues/708))
- **core:** drop the spurious servings warning on &gt;&gt; metadata ([#713](https://github.com/cooklang/cookcli/issues/713)) ([#743](https://github.com/cooklang/cookcli/issues/743))
- **doctor:** warn once on a unit-less textual timer ([#745](https://github.com/cooklang/cookcli/issues/745))
- **editor:** close [- -] comments mid-line, highlight quantities ([#663](https://github.com/cooklang/cookcli/issues/663))
- **editor:** highlight nameless timers, mid-line comments and escapes like the parser ([#667](https://github.com/cooklang/cookcli/issues/667))
- **format:** don't split hyphenated words when wrapping cooklang ([#700](https://github.com/cooklang/cookcli/issues/700)) ([#735](https://github.com/cooklang/cookcli/issues/735))
- **format:** escape a literal backslash as \textbackslash{} in LaTeX ([#744](https://github.com/cooklang/cookcli/issues/744))
- **format:** escape for typst string literals, not markup ([#739](https://github.com/cooklang/cookcli/issues/739))
- **format:** escape user text in markdown output ([#746](https://github.com/cooklang/cookcli/issues/746))
- **format:** keep multiline metadata inside document comments ([#740](https://github.com/cooklang/cookcli/issues/740))
- **format:** re-emit the = scaling lock in cooklang source ([#737](https://github.com/cooklang/cookcli/issues/737))
- **format:** read schema.org durations through cooklang's parser ([#705](https://github.com/cooklang/cookcli/issues/705)) ([#741](https://github.com/cooklang/cookcli/issues/741))
- **format:** write exact quantities in cooklang source ([#701](https://github.com/cooklang/cookcli/issues/701)) ([#736](https://github.com/cooklang/cookcli/issues/736))
- **import:** escape the scraped title in YAML frontmatter ([#730](https://github.com/cooklang/cookcli/issues/730))
- **logout:** remove a corrupt session file instead of keeping it ([#716](https://github.com/cooklang/cookcli/issues/716)) ([#727](https://github.com/cooklang/cookcli/issues/727))
- **pantry:** quote the item name in load warnings, log them once on the server ([#776](https://github.com/cooklang/cookcli/issues/776))
- **pantry:** refuse add collisions with a different kind of entry ([#748](https://github.com/cooklang/cookcli/issues/748))
- **pantry:** refuse quantities and dates the file cannot read back ([#753](https://github.com/cooklang/cookcli/issues/753))
- **parser:** strip a UTF-8 BOM before parsing recipes ([#742](https://github.com/cooklang/cookcli/issues/742))
- point out aisle.conf lines written like a # or -- comment ([#688](https://github.com/cooklang/cookcli/issues/688)), closes [#687](https://github.com/cooklang/cookcli/issues/687)
- refuse scales and quantities that cannot round-trip ([#722](https://github.com/cooklang/cookcli/issues/722)) ([#755](https://github.com/cooklang/cookcli/issues/755))
- **seed:** fail on per-file write errors instead of exiting 0 ([#707](https://github.com/cooklang/cookcli/issues/707)) ([#725](https://github.com/cooklang/cookcli/issues/725))
- **seed:** report create_dir_all failure instead of panicking ([#706](https://github.com/cooklang/cookcli/issues/706)) ([#724](https://github.com/cooklang/cookcli/issues/724))
- **server:** hold recipe_image to the recipe-extension rule ([#750](https://github.com/cooklang/cookcli/issues/750))
- **server:** keep pantry edits inside /api/pantry ([#666](https://github.com/cooklang/cookcli/issues/666))
- **server:** keep recipe references inside the collection ([#749](https://github.com/cooklang/cookcli/issues/749))
- **server:** keep requests inside the collection once links resolve ([#751](https://github.com/cooklang/cookcli/issues/751))
- **server:** keep the server's paths out of what it sends ([#670](https://github.com/cooklang/cookcli/issues/670))
- **server:** say on the shopping list when the pantry file could not be used ([#691](https://github.com/cooklang/cookcli/issues/691))
- **server:** say why a change was refused after signing out ([#683](https://github.com/cooklang/cookcli/issues/683)), closes [#675](https://github.com/cooklang/cookcli/issues/675)
- **server:** serve only recipes and pictures from the recipe folder ([#668](https://github.com/cooklang/cookcli/issues/668)), closes [#658](https://github.com/cooklang/cookcli/issues/658)
- **shopping-list:** error clearly on a directory without recipes ([#723](https://github.com/cooklang/cookcli/issues/723)) ([#732](https://github.com/cooklang/cookcli/issues/732))
- **shopping-list:** list a reference that cannot be scaled instead of failing ([#684](https://github.com/cooklang/cookcli/issues/684))
- **shopping-list:** merge case variants into one item ([#694](https://github.com/cooklang/cookcli/issues/694)) ([#747](https://github.com/cooklang/cookcli/issues/747))
- **shopping-list:** refuse -o that would overwrite an input recipe ([#731](https://github.com/cooklang/cookcli/issues/731))
- **shopping-list:** refuse scaling a recipe that makes nothing ([#752](https://github.com/cooklang/cookcli/issues/752))
- **shopping-list:** scale a reference to half servings without rounding ([#681](https://github.com/cooklang/cookcli/issues/681)), closes [#680](https://github.com/cooklang/cookcli/issues/680)
- **update:** compare versions semantically, not as strings ([#729](https://github.com/cooklang/cookcli/issues/729))
- **update:** error cleanly on an unlisted arch or OS ([#720](https://github.com/cooklang/cookcli/issues/720)) ([#728](https://github.com/cooklang/cookcli/issues/728))

#### 0.38.1 · 2026-10-09

**Fixed**

- **server:** keep the ticks on aisle names when a recipe is removed ([#655](https://github.com/cooklang/cookcli/issues/655))
- **server:** name recipes relative to the collection in GET /api/recipes ([#639](https://github.com/cooklang/cookcli/issues/639)), closes [#638](https://github.com/cooklang/cookcli/issues/638)
- **server:** remove the shopping list entry that was clicked ([#646](https://github.com/cooklang/cookcli/issues/646)), closes [#645](https://github.com/cooklang/cookcli/issues/645)
- **server:** show the server's paths on Preferences to admins only ([#642](https://github.com/cooklang/cookcli/issues/642)), closes [#637](https://github.com/cooklang/cookcli/issues/637)
- **web:** keep the shopping list ticks when the aisle picker appears ([#648](https://github.com/cooklang/cookcli/issues/648)), closes [#647](https://github.com/cooklang/cookcli/issues/647)

#### 0.38.0 · 2026-10-07

**Added**

- **i18n:** add Italian translation
- **i18n:** add Italian translation
- **i18n:** add Japanese translation
- **i18n:** translate the step picture strings into Japanese
- **packaging:** build .deb packages for Debian and Ubuntu ([#577](https://github.com/cooklang/cookcli/issues/577))
- **pantry:** don't count missing optional ingredients
- **pantry:** don't count missing optional ingredients
- recognise optional ingredients and cookware (cooklang 0.19)
- recognise optional ingredients and cookware (cooklang 0.19)
- **server:** --recipes-only shows guests only the recipes ([#621](https://github.com/cooklang/cookcli/issues/621))
- **server:** opt-in sign-in before anything can be changed ([#534](https://github.com/cooklang/cookcli/issues/534))
- **server:** pages to manage aisles ([#631](https://github.com/cooklang/cookcli/issues/631))
- **server:** read --cors-origin from COOK_CORS_ORIGIN
- **server:** reader / shopper / editor / admin roles for signed-in users ([#563](https://github.com/cooklang/cookcli/issues/563))
- **server:** rename a recipe or menu from the editor ([#623](https://github.com/cooklang/cookcli/issues/623))
- **server:** upload step pictures from the web editor ([#584](https://github.com/cooklang/cookcli/issues/584)), closes [#562](https://github.com/cooklang/cookcli/issues/562)
- **shopping-list:** leave optional ingredients out unless --include-optional
- **shopping-list:** leave optional ingredients out unless --include-optional
- **ui:** change a meal plan from its calendar ([#610](https://github.com/cooklang/cookcli/issues/610))
- **ui:** Cooklang toolbar above the recipe editor ([#540](https://github.com/cooklang/cookcli/issues/540))
- **ui:** create and edit menus with a recipe picker ([#558](https://github.com/cooklang/cookcli/issues/558))
- **ui:** meal plans laid out as a calendar ([#596](https://github.com/cooklang/cookcli/issues/596))
- **ui:** open a menu's recipes at the scale the menu asks for ([#561](https://github.com/cooklang/cookcli/issues/561))
- **ui:** random recipe button scoped to the current folder ([#554](https://github.com/cooklang/cookcli/issues/554)), closes [#544](https://github.com/cooklang/cookcli/issues/544)
- **ui:** scale a recipe by servings when it declares them ([#565](https://github.com/cooklang/cookcli/issues/565))
- **web:** shrink title pictures in the browser, always re-encode on the server

**Fixed**

- **build:** leave the output dir out of the listing pages ([#634](https://github.com/cooklang/cookcli/issues/634)), closes [#632](https://github.com/cooklang/cookcli/issues/632)
- **ci:** stop CI and releases from failing silently ([#569](https://github.com/cooklang/cookcli/issues/569))
- **deps:** bump rustls to 0.23.45 (GHSA-2mjx-qc3c-rqvc) ([#641](https://github.com/cooklang/cookcli/issues/641)), closes [#640](https://github.com/cooklang/cookcli/issues/640)
- **i18n:** drop the error page strings defined twice ([#579](https://github.com/cooklang/cookcli/issues/579))
- **i18n:** translate the messages that only existed in English ([#567](https://github.com/cooklang/cookcli/issues/567))
- **pantry:** don't wrap "optional" in a second pair of parentheses ([#627](https://github.com/cooklang/cookcli/issues/627)), closes [#626](https://github.com/cooklang/cookcli/issues/626)
- report non-numeric timer values in doctor ([#614](https://github.com/cooklang/cookcli/issues/614))
- **server:** keep search and menu on one line on mobile
- **server:** limit the recipe file endpoints to .cook and .menu files ([#550](https://github.com/cooklang/cookcli/issues/550)), closes [#545](https://github.com/cooklang/cookcli/issues/545)
- **server:** name shopping list entries by their recipe title ([#625](https://github.com/cooklang/cookcli/issues/625))
- **server:** never delete a folder when refusing a new recipe path ([#582](https://github.com/cooklang/cookcli/issues/582)), closes [#549](https://github.com/cooklang/cookcli/issues/549)
- **server:** refuse cross-site WebSocket connections to the language server ([#524](https://github.com/cooklang/cookcli/issues/524))
- **server:** same-origin by default, and refuse unknown Host names ([#583](https://github.com/cooklang/cookcli/issues/583)), closes [#546](https://github.com/cooklang/cookcli/issues/546)
- **server:** trust only localhost and IP addresses as the server's own origin
- stop listing macOS ._ files as recipes ([#557](https://github.com/cooklang/cookcli/issues/557)), closes [#555](https://github.com/cooklang/cookcli/issues/555)
- trim spaces around names typed for new files, pantry items and checks ([#616](https://github.com/cooklang/cookcli/issues/616))
- **ui:** make Done the main action once a title picture is set ([#588](https://github.com/cooklang/cookcli/issues/588)), closes [#587](https://github.com/cooklang/cookcli/issues/587)
- **web:** stop step picture paths escaping cooking mode's img src
- **web:** stop step picture paths escaping cooking mode's img src, closes [#548](https://github.com/cooklang/cookcli/issues/548)

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.57 · 2026-10-17

**Changed**

- **native:** prefetch nutrition categories in one batch before report renders ([#238](https://github.com/cook-md/editor/issues/238))

**Fixed**

- **preview:** reserve badge space with loading pills; keep header actions steady ([#237](https://github.com/cook-md/editor/issues/237))

#### 0.1.0-alpha.56 · 2026-10-15

**Fixed**

- **chat:** caret in chat input, tab/file drops attach context, CookBot sees active tab and attachments ([#232](https://github.com/cook-md/editor/issues/232))

#### 0.1.0-alpha.55 · 2026-10-15

**Added**

- **ai:** write AI file edits directly with undo from the chat ([#231](https://github.com/cook-md/editor/issues/231))

**Fixed**

- **account:** Manage subscription carries from=editor_account
- editor crashes reported in Sentry ([#225](https://github.com/cook-md/editor/issues/225))

#### 0.1.0-alpha.54 · 2026-10-11

**Fixed**

- **reports:** menu renders expand staged recipes; renderTemplate documents plan context ([#215](https://github.com/cook-md/editor/issues/215))

#### 0.1.0-alpha.53 · 2026-10-11

**Added**

- **plugin-api:** exportPdf and recipeImages for the Cookbook plugin ([#213](https://github.com/cook-md/editor/issues/213))

#### 0.1.0-alpha.52 · 2026-10-09

**Added**

- **cooklang:** Favourites plugin, cooklangPreviewPath context key and bundled cooklang.favourites ([#208](https://github.com/cook-md/editor/issues/208))
- **cooklang:** menu preview badges and cooklang.api.openReport for the Core Vitals plugin ([#204](https://github.com/cook-md/editor/issues/204))

**Fixed**

- **cooklang:** menus always use the cooklang language; report tabs stop persisting the nutrition token ([#206](https://github.com/cook-md/editor/issues/206))
- remove claude
- Sentry issues seen on alpha.42–alpha.50 ([#211](https://github.com/cook-md/editor/issues/211))

#### 0.1.0-alpha.51 · 2026-10-06

**Added**

- **welcome:** replace CookBot checklist step with a dismissible trial banner ([#180](https://github.com/cook-md/editor/issues/180))

**Fixed**

- **build:** set Linux executableName so electron-builder 26.15 can build the AppImage ([#185](https://github.com/cook-md/editor/issues/185))
- **native:** link the MSVC CRT statically on Windows ([#186](https://github.com/cook-md/editor/issues/186))
- **plugin-ext:** asRelativePath returned '.' for every file on Windows ([#192](https://github.com/cook-md/editor/issues/192))

## September 2026

### [Cook for iOS](https://github.com/cook-md/ios-app/blob/HEAD/CHANGELOG.md)

#### 0.11.0 · 2026-09-23

**Added**

- Quick Look preview for `.cook` files.
- One `cook://` URL scheme: `https://cook.md` recipe links open in the app, and
  `.cook` files open from anywhere (Files, Mail, Messages).
- The onboarding paywall is shown once, on a later day, instead of right after
  the recipe pack.

**Fixed**

- Freezes while recipes were being read, and a crash when swiping between
  recipes.
- The shopping list follows recipe references all the way down.

#### 0.10.4 · 2026-09-17

**Fixed**

- The directory watcher no longer overflows the stack on large libraries.
- A launch crash on iOS 16 caused by Sentry's network swizzling.
- The sync banner's editor links stay on one line.
- The recipe title sits in the same place with and without an image, and the
  recipe page scrolls from anywhere in the header.

#### 0.10.3 · 2026-09-14

**Fixed**

- A folder's recipe count includes the recipes in its subfolders.

#### 0.10.2 · 2026-09-07

**Added**

- Cook Cloud paywalls: Cook Pro purchasable in the app, "On this device" and
  "On desktop" cards, two import meters; descriptive bullets with the rationale
  on top.
- Meal plans: display menus and list upcoming meals.
- Shopping list update.
- Persistent log collection with an export in Settings.

**Fixed**

- A sync 402 goes to the paywall, not to sign-out.
- Kickstart install failures are shown instead of an empty recipe list.
- Subscription state refreshes when Settings opens, and the cached snapshot
  stays on screen while the refresh is in flight.
- A plan upgrade is re-linked instead of being skipped as a renewal, and the
  receipt-minted session is linked rather than trusted.

### [Cook for Android](https://github.com/cook-md/android-app/blob/HEAD/CHANGELOG.md)

#### 0.12.1 · 2026-09-30

**Added**

- Signed-out users now see a "Sign in / See plans" prompt at feature gates
  (photo and social-link imports, meal plans, the paywall) instead of a paywall
  they cannot buy from, matching iOS.

**Fixed**

- Shopping list: removing a recipe no longer fails when another recipe on the
  list has been deleted, and deleted recipes no longer appear on the aisle tab.
- Sharing: protocol-relative image URLs now resolve, and images missing from
  disk are skipped instead of breaking the share.
- Timers: the background timer service now stops reliably.
- Clipping: cancelling the sign-in alert closes the import instead of leaving an
  empty screen, and a signed-out link import asks about social imports rather
  than photo imports.
- A device without a cook.md account counts as signed out even when an anonymous
  purchase session exists.
- Sign-in alert buttons use the accent label colour.

#### 0.12.0 · 2026-09-29

**Added**

- Menus (meal plans): a menu screen opened from the recipe browser or a
  `cook://` link, with day cards, scaling, and "add the whole menu to the
  shopping list".
- Menu files opened from other apps are previewed and saved to Plans.
- The Basic plan card in the paywall now lists meal plans.
- Shopping list redesign: the recipe tab shows linked recipes and menu dishes as
  badged sub-sections; restyled aisle tab, tabs, empty state, clear dialog and
  options sheet.

**Fixed**

- Shopping list: linked recipes that cannot be found are skipped with a warning
  instead of dropping the entry; repeated linked recipes are grouped as on iOS;
  amounts are right-aligned; long scale factors fit at large font sizes.
- Importing: only the file's actual extension is dropped, file names are trimmed
  before detecting menus, and draft and menu titles are sanitised before
  numbering.
- Local folders: saving a copy never overwrites an existing file, and the mirror
  writes over a name the folder picker already claimed.
- Menus: deep links open in the menu screen, recipe references stay inside the
  recipe root, double taps are ignored while a preview save runs, and the scale
  button and controls are labelled for TalkBack.

#### 0.11.0 · 2026-09-23

**Added**

- Open `.cook` files from anywhere (file managers, mail, messaging apps) into
  the shared-recipe preview.
- Deep links: `cook://my/<path>` and `https://cook.md/my/<path>` open the recipe
  or folder; long-press a recipe or folder to copy its link.
- The onboarding paywall is offered on a later day's launch instead of right
  away.

**Fixed**

- Shopping list warns about recipe reference cycles, and unportioned
  sub-recipes scale correctly.
- Import review: fixed misleading details and blank refusal screens.
- Cook is offered for `.cook` files whose URI carries no file name.

#### 0.10.2 · 2026-09-16

**Added**

- Cook Cloud paywalls: new copy, Cook Pro purchasable in the app, import
  meters and account states; a plan badge that says where the plan is managed;
  "Manage subscription" for buyers who never signed in; a warning when an
  account merge left two subscriptions billed.

**Fixed**

- The real sync error is shown, and sync starts right after buying a plan.
- Transient Play Billing failures are retried instead of reported.
- Lost access to a custom recipe folder is recovered.
- Just-saved recipes are kept, and the first folder sync is faster.
- The expired-session flag is cleared when the user signs back in.

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.37.0 · 2026-09-24

**Added**

- **build:** generate Atom and RSS feeds with --feed, closes [#503](https://github.com/cooklang/cookcli/issues/503)
- **build:** let --feed reuse the --sitemap URL
- **cooking-mode:** add interactive countdown timers
- **server:** render URL metadata values as clickable links
- **server:** render URL metadata values as clickable links
- **server:** serve Atom and RSS feeds at /atom.xml and /rss.xml

**Fixed**

- **core:** honour COOK_CONFIG_DIR so tests cannot reach a real session
- **core:** honour COOK_CONFIG_DIR so tests cannot reach a real session
- **docker:** embed the lsp feature so the web editor works
- **docker:** embed the lsp feature so the web editor works
- **server:** cap concurrent LSP sessions
- **server:** cap concurrent LSP sessions
- **server:** don't announce reads of the shopping list as changes
- **server:** keep /recipe and /directory inside the recipe directory
- **server:** keep request-supplied paths inside the recipe directory
- **server:** keep the shopping list inside the recipe directory
- **server:** tell a lagging SSE subscriber the whole list changed
- **web:** leave re-reading the ticks to the tick's own announcement
- **web:** make the editor diagnostic popup readable in dark mode
- **web:** make the editor diagnostic popup readable in dark mode
- **web:** only re-render the shopping list where it changed

#### 0.36.0 · 2026-09-18

**Added**

- **cli:** add `cook completions <shell>` for shell completion scripts
- **cli:** add `cook completions <shell>` for shell completion scripts, closes [#467](https://github.com/cooklang/cookcli/issues/467)
- **doctor:** show which recipes use each reported ingredient
- **doctor:** show which recipes use each reported ingredient, closes [#485](https://github.com/cooklang/cookcli/issues/485)
- **packaging:** add Fedora RPM packaging
- **server:** add --cors-origin and --cors-allow-credentials, closes [#465](https://github.com/cooklang/cookcli/issues/465)
- **server:** build the CORS layer from the validated config
- **server:** make CORS configuration configurable
- **server:** refuse cross-origin writes under the wildcard default
- **server:** validate CORS origin and credential flags
- **ui:** add token layer and component vocabulary
- **ui:** token foundation and Cooklang palette, existing layout kept

**Fixed**

- **build:** emit search index as a script so file:// search works
- **build:** emit search index as a script so file:// search works, closes [#471](https://github.com/cooklang/cookcli/issues/471)
- **build:** harden search index load and scope the file:// claim
- **build:** ship only compiled stylesheets and scripts in the static site, closes [#493](https://github.com/cooklang/cookcli/issues/493)
- **build:** wire resolved --lang to &lt;html lang&gt; attribute, closes [#470](https://github.com/cooklang/cookcli/issues/470)
- **doctor:** compare reported recipe paths without assuming a separator
- **editor:** do not show Saved before any save, closes [#491](https://github.com/cooklang/cookcli/issues/491)
- **editor:** syntax colours from tokens instead of hex, closes [#490](https://github.com/cooklang/cookcli/issues/490)
- **format:** stop hard wrapping markdown output
- **format:** stop hard wrapping markdown output, closes [#497](https://github.com/cooklang/cookcli/issues/497)
- **i18n:** translate icon-button labels, closes [#488](https://github.com/cooklang/cookcli/issues/488)
- **packaging:** attach the built RPMs to the release
- **packaging:** give the build root the toolchain the spec asks for
- **packaging:** keep the packaged binary stripped
- **packaging:** make the RPM workflow build again
- **search:** decode recipe files lossily instead of failing on invalid UTF-8
- **search:** decode recipe files lossily instead of failing on invalid UTF-8
- **search:** pick up cooklang-find 0.7.1 for invalid UTF-8 in front matter, closes [#498](https://github.com/cooklang/cookcli/issues/498)
- **server:** accept bracketed IPv6 CORS origins
- **server:** read the write guard's host from the Host header only
- **server:** reject CORS origins that could never match
- **server:** reject CORS origins with an empty host
- **server:** report `tags` as an array whatever the frontmatter spelled
- **server:** report `tags` as an array whatever the frontmatter spelled
- **server:** stop deriving the new-recipe host from a forgeable header
- **server:** take the API docs host from Host, not X-Forwarded-Host
- **server:** take the API docs host from Host, not X-Forwarded-Host
- **shopping-list:** cap reference depth, and cover the yield branch
- **shopping-list:** follow recipe references all the way down
- **shopping-list:** follow recipe references all the way down, closes [#509](https://github.com/cooklang/cookcli/issues/509)
- **ui:** build the scale URL safely and guard bad scale values
- **ui:** keep icon-only actions below lg, tidy print rules and docs
- **ui:** keep overflow menu highlight and brand mark legible
- **ui:** pantry stock colour, compact inline buttons, smaller row icons
- **ui:** recipes index review fixes
- **ui:** safe scale navigation on menus, aria-pressed on preference toggles
- **ui:** show the new-recipe error border, ring its input, compact API chips
- **ui:** tighten token foundation after review
- **ui:** white text on filled buttons via a darker accent fill
- **web:** align the pantry page with the header width
- **web:** close the UI follow-ups from [#456](https://github.com/cooklang/cookcli/issues/456)
- **web:** escape recipe names in server-mode search results, closes [#487](https://github.com/cooklang/cookcli/issues/487)
- **web:** keep the served order on the default sort, closes [#486](https://github.com/cooklang/cookcli/issues/486)
- **web:** no skipped heading levels on API docs and sectioned recipes, closes [#492](https://github.com/cooklang/cookcli/issues/492)
- **web:** show the shopping list empty state after clearing, closes [#489](https://github.com/cooklang/cookcli/issues/489)
- **web:** sort the recipes index naturally on the server, closes [#486](https://github.com/cooklang/cookcli/issues/486)

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.50 · 2026-09-30

**Added**

- first run — welcome checklist, CookBot trial gate, usage events ([#159](https://github.com/cook-md/editor/issues/159))

**Fixed**

- **cookbot:** friendly session-expired message; dev builds use the local CookBot ([#161](https://github.com/cook-md/editor/issues/161))
- Sentry issues seen on alpha.43–alpha.47 ([#162](https://github.com/cook-md/editor/issues/162))

#### 0.1.0-alpha.49 · 2026-09-27

**Added**

- **app:** recommend first-party plugins in the Extensions view ([#156](https://github.com/cook-md/editor/issues/156))

**Fixed**

- **cooklang-native:** cooklang-reports-nutrition 0.1.3 (½ cup and fraction ranges read correctly) ([#158](https://github.com/cook-md/editor/issues/158))

#### 0.1.0-alpha.48 · 2026-09-27

**Added**

- **cooklang:** cooklang.api.refreshBadges ([#155](https://github.com/cook-md/editor/issues/155))
- **cooklang:** pantry editing API for plugins ([#152](https://github.com/cook-md/editor/issues/152))
- **cooklang:** plugin badges and report rendering API (Nutri-Score) ([#154](https://github.com/cook-md/editor/issues/154))

#### 0.1.0-alpha.47 · 2026-09-25

**Added**

- **cooklang:** editor API for the Recipe Hub plugin ([#149](https://github.com/cook-md/editor/issues/149))
- **cooklang:** plugin outlets, Cooklang plugin API, shopping list as a default plugin ([#148](https://github.com/cook-md/editor/issues/148))
- ship the recipe-hub plugin by default; shopping-list 0.1.2 ([#150](https://github.com/cook-md/editor/issues/150))

**Fixed**

- **shopping-list:** expand recipe references at every depth ([#145](https://github.com/cook-md/editor/issues/145))

#### 0.1.0-alpha.46 · 2026-09-24

**Added**

- **cookbot:** renderTemplate renders staged files; searchRecipes digest gains steps, cookware, menu recipes/dates, kind ([#144](https://github.com/cook-md/editor/issues/144))
- **deeplink:** handle cook:// links, unify the .cook UTI, offer Save to Drafts ([#139](https://github.com/cook-md/editor/issues/139))

**Changed**

- **cookbot:** shrink searchRecipes results — drop name, omit empty fields ([#125](https://github.com/cook-md/editor/issues/125)) ([#142](https://github.com/cook-md/editor/issues/142))

**Fixed**

- **cookbot:** live COOK.md, honest truncation, turns that always end, keep the question across folder open ([#141](https://github.com/cook-md/editor/issues/141))
- **preview:** show the recipe's title: metadata instead of the filename ([#131](https://github.com/cook-md/editor/issues/131)) ([#143](https://github.com/cook-md/editor/issues/143))

#### 0.1.0-alpha.45 · 2026-09-20

**Added**

- **cooklang-ai,cooklang:** bulk recipe metadata tools so CookBot stops reading files to tag them ([#134](https://github.com/cook-md/editor/issues/134))

#### 0.1.0-alpha.44 · 2026-09-16

**Added**

- **cooklang:** open recipes the way a recipe editor should ([#126](https://github.com/cook-md/editor/issues/126))
- **cooklang:** recognize Obsidian-style .md recipes with recipe: true ([#129](https://github.com/cook-md/editor/issues/129))

**Fixed**

- six Sentry issues still firing on alpha.43 ([#130](https://github.com/cook-md/editor/issues/130))

#### 0.1.0-alpha.43 · 2026-09-03

**Added**

- clickable URLs and working timers in the recipe preview ([#115](https://github.com/cook-md/editor/issues/115))
- **cooklang,cooklang-ai:** batch arguments for the read tools ([#124](https://github.com/cook-md/editor/issues/124))

**Fixed**

- six Sentry issues from alpha.38-.42 ([#118](https://github.com/cook-md/editor/issues/118))

## August 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.35.0 · 2026-08-30

**Added**

- add the --no-cors argument to bypass cors verification
- add the --no-cors argument to bypass cors verification

**Fixed**

- formating

#### 0.34.0 · 2026-08-23

**Added**

- **core:** extract command logic into a cookcli-core library crate
- **core:** let a shopping list be built from in-memory recipe text
- **format:** publish the recipe converters as cooklang-format
- **release:** publish a source tarball with the compiled assets ([#454](https://github.com/cooklang/cookcli/issues/454))
- **search:** require every term to match, closes [#425](https://github.com/cooklang/cookcli/issues/425)
- **shopping-list:** add --extra for items no recipe calls for ([#457](https://github.com/cooklang/cookcli/issues/457)), closes [#175](https://github.com/cooklang/cookcli/issues/175)

**Fixed**

- build recipe reference paths with '/' on every platform, closes [#442](https://github.com/cooklang/cookcli/issues/442)
- **ci:** skip the Claude review when its token is unavailable ([#455](https://github.com/cooklang/cookcli/issues/455))
- **ci:** tolerate CRLF checkouts in the api docs freshness test ([#439](https://github.com/cooklang/cookcli/issues/439))
- clear the help-wanted backlog
- disable bundled_units so quantities keep their authored units ([#433](https://github.com/cooklang/cookcli/issues/433))
- **doctor:** attribute a broken reference to the recipe that wrote it, closes [#437](https://github.com/cooklang/cookcli/issues/437)
- **pantry:** edit pantry.conf in place instead of rewriting it, closes [#429](https://github.com/cooklang/cookcli/issues/429)
- **recipe:** keep the cooklang formatter idempotent, closes [#414](https://github.com/cooklang/cookcli/issues/414)
- **recipe:** order cookware amounts deterministically too
- **report:** resolve the recipe argument like every other command, closes [#430](https://github.com/cooklang/cookcli/issues/430)
- **server:** order shopping list quantity components deterministically, closes [#441](https://github.com/cooklang/cookcli/issues/441)
- **server:** saturate the pantry expiring threshold instead of panicking, closes [#428](https://github.com/cooklang/cookcli/issues/428)
- **shopping-list:** honour --plain in the YAML writer, closes [#419](https://github.com/cooklang/cookcli/issues/419)
- **shopping-list:** order quantity components deterministically
- **shopping-list:** stop expanding a reference that leads back on itself, closes [#424](https://github.com/cooklang/cookcli/issues/424)

#### 0.33.1 · 2026-08-12

**Fixed**

- **ci:** build Linux glibc binary against an older glibc ([#426](https://github.com/cooklang/cookcli/issues/426)), closes [#420](https://github.com/cooklang/cookcli/issues/420)
- **docker:** add server feature for docker image ([#422](https://github.com/cooklang/cookcli/issues/422))

#### 0.33.0 · 2026-08-10

**Added**

- **build:** add --compress flag to write gzip copies of generated assets ([#389](https://github.com/cooklang/cookcli/issues/389)), closes [#345](https://github.com/cooklang/cookcli/issues/345)
- **build:** add --repo-url flag to link the source repo from the site footer ([#383](https://github.com/cooklang/cookcli/issues/383)), closes [#376](https://github.com/cooklang/cookcli/issues/376)
- **build:** default site language to the system locale and document --lang ([#387](https://github.com/cooklang/cookcli/issues/387))
- **i18n:** allow pluralization ([#377](https://github.com/cooklang/cookcli/issues/377))
- put server, import and lsp behind cargo features ([#369](https://github.com/cooklang/cookcli/issues/369)), closes [#366](https://github.com/cooklang/cookcli/issues/366)
- **recipe:** add --paper-size and --margin flags for LaTeX/Typst output ([#382](https://github.com/cooklang/cookcli/issues/382)), closes [#379](https://github.com/cooklang/cookcli/issues/379)
- **server:** add a button to copy the shopping list as plain text ([#411](https://github.com/cooklang/cookcli/issues/411)), closes [#380](https://github.com/cooklang/cookcli/issues/380)
- **server:** add API documentation page at /api-docs ([#412](https://github.com/cooklang/cookcli/issues/412))
- **server:** add copy options to the shopping list copy button ([#413](https://github.com/cooklang/cookcli/issues/413))
- **server:** respect prefers-color-scheme for selecting theme ([#364](https://github.com/cooklang/cookcli/issues/364))

**Fixed**

- **deps:** declare cooklang's bundled_units feature explicitly ([#371](https://github.com/cooklang/cookcli/issues/371)), closes [#366](https://github.com/cooklang/cookcli/issues/366)
- fail the build with instructions when compiled front-end assets are missing ([#404](https://github.com/cooklang/cookcli/issues/404)), closes [#233](https://github.com/cooklang/cookcli/issues/233)
- **i18n:** remove hardcoded english meta titles ([#378](https://github.com/cooklang/cookcli/issues/378))
- satisfy clippy::useless_borrows_in_formatting ([#370](https://github.com/cooklang/cookcli/issues/370))
- **server:** resolve section-style step image names (Recipe.S.N.ext) ([#388](https://github.com/cooklang/cookcli/issues/388)), closes [#374](https://github.com/cooklang/cookcli/issues/374)
- **server:** wrap long ingredient notes instead of clipping them ([#386](https://github.com/cooklang/cookcli/issues/386))

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.42 · 2026-08-30

**Added**

- **sync:** restart sync task on session-token renewal
- **sync:** restart sync task on session-token renewal

#### 0.1.0-alpha.41 · 2026-08-29

**Added**

- recipe images in the recipe preview ([#110](https://github.com/cook-md/editor/issues/110))

#### 0.1.0-alpha.40 · 2026-08-28

**Added**

- **sync:** gate CookCloud sync on the plan entitlement — locked and needs-plan states with in-app upgrade

#### 0.1.0-alpha.39 · 2026-08-20

**Fixed**

- harden startup and keybinding paths against errors seen in alpha.38 ([#104](https://github.com/cook-md/editor/issues/104))

#### 0.1.0-alpha.38 · 2026-08-18

**Added**

- **chat:** warn before the AI quota runs out instead of stopping dead at 100% ([#101](https://github.com/cook-md/editor/issues/101))
- **cooklang:** renderTemplate templateUri + listReportTemplates tool ([#102](https://github.com/cook-md/editor/issues/102))
- Sentry error reporting across all three processes ([#90](https://github.com/cook-md/editor/issues/90))
- **telemetry:** add commands to send a test error to Sentry ([#92](https://github.com/cook-md/editor/issues/92))

**Fixed**

- do not tell developers to run nvm when the repo has no nvm ([#100](https://github.com/cook-md/editor/issues/100))

#### 0.1.0-alpha.37 · 2026-08-11

**Fixed**

- make `npm run test` runnable and enforce it in CI ([#85](https://github.com/cook-md/editor/issues/85)), closes [#84](https://github.com/cook-md/editor/issues/84)
- report Cookbot quota errors accurately instead of "busy, try again" ([#86](https://github.com/cook-md/editor/issues/86))

#### 0.1.0-alpha.36 · 2026-08-10

**Fixed**

- re-initialize and retry Cookbot request on expired session ([#78](https://github.com/cook-md/editor/issues/78))
- surface Cookbot chat errors and auto-retry dropped connections ([#83](https://github.com/cook-md/editor/issues/83)), closes [#80](https://github.com/cook-md/editor/issues/80) [#81](https://github.com/cook-md/editor/issues/81)

## July 2026

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.35 · 2026-07-27

**Added**

- recipe import (URL, text, images, clipping browser) ([#74](https://github.com/cook-md/editor/issues/74))

#### 0.1.0-alpha.34 · 2026-07-19

**Added**

- nutrition deps from crates.io (public cooklang-reports-nutrition) ([#72](https://github.com/cook-md/editor/issues/72))

#### 0.1.0-alpha.33 · 2026-07-15

**Added**

- **nutrition:** allergen support — bump nutrition crates to db 8af0735 ([#70](https://github.com/cook-md/editor/issues/70))

#### 0.1.0-alpha.32 · 2026-07-13

**Added**

- **reports:** expose expanded plan context when rendering .menu reports ([#68](https://github.com/cook-md/editor/issues/68))

#### 0.1.0-alpha.31 · 2026-07-04

**Fixed**

- **electron:** actually ship + resolve bundled plugins in the release ([#66](https://github.com/cook-md/editor/issues/66))

#### 0.1.0-alpha.30 · 2026-07-04

**Fixed**

- **electron:** load bundled VS Code plugins in packaged app ([#64](https://github.com/cook-md/editor/issues/64))

#### 0.1.0-alpha.29 · 2026-07-02

**Fixed**

- **electron:** point bundled rgPath at app.asar.unpacked ([#62](https://github.com/cook-md/editor/issues/62))

#### 0.1.0-alpha.28 · 2026-07-02

**Fixed**

- **electron:** unpack native executables from asar ([#60](https://github.com/cook-md/editor/issues/60))

#### 0.1.0-alpha.27 · 2026-07-01

**Fixed**

- **macos:** vendor cooklang-rs xcframework via curl to dodge flaky CI download ([#58](https://github.com/cook-md/editor/issues/58))

#### 0.1.0-alpha.26 · 2026-07-01

**Fixed**

- **macos:** stop Quick Look build hanging on SwiftPM artifact download ([#56](https://github.com/cook-md/editor/issues/56))

## June 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.32.0 · 2026-06-12

**Added**

- add recipe sorting by name, modified date, and created date ([#356](https://github.com/cooklang/cookcli/issues/356))
- make shopping list and pantry nav links configurable via settings ([#357](https://github.com/cooklang/cookcli/issues/357))

#### 0.31.0 · 2026-06-09

**Added**

- **build:** generate sitemap.xml with `cook build web --sitemap` ([#351](https://github.com/cooklang/cookcli/issues/351))

**Fixed**

- **server:** avoid renameat2 SIGSYS on aarch64 Android (Termux) ([#353](https://github.com/cooklang/cookcli/issues/353)), closes [#349](https://github.com/cooklang/cookcli/issues/349)

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.25 · 2026-06-30

**Added**

- **cooklang-native:** register nutrition extension when feature + url present
- **cooklang:** add cooklang.nutrition.serviceUrl preference
- **cooklang:** add electron-main report export service
- **cooklang:** add report export RPC protocol
- **cooklang:** add report print/export commands and toolbar
- **cooklang:** add standalone report export document builder
- **cooklang:** bind report export service proxy
- **cooklang:** expose export document from report widget
- **cooklang:** inject nutrition service URL + cook.md token into report config
- **cooklang:** register report export contribution
- **cooklang:** register report export RPC handler
- **cooklang:** render mermaid diagrams in jinja reports ([#55](https://github.com/cook-md/editor/issues/55))
- nutrition reports for Cook Pro users
- **reports:** bundle jinjahtml for jinja report-template syntax highlighting
- **reports:** print, export PDF, and export PNG for rendered reports
- **report:** typographic treatment + page margins for rendered reports

**Fixed**

- **cooklang:** harden report export per review
- **cooklang:** match recipe/menu file extensions case-insensitively ([#50](https://github.com/cook-md/editor/issues/50)) ([#51](https://github.com/cook-md/editor/issues/51))
- **cooklang:** render printer toolbar icon via themed SVG mask
- **cooklang:** treat print dialog cancel as quiet success
- **cooklang:** use distinct nls keys for export toolbar tooltips
- **cooklang:** use valid codicon-print for print toolbar icon

#### 0.1.0-alpha.24 · 2026-06-14

**Added**

- AI-authored template rendering (renderTemplate tool) ([#46](https://github.com/cook-md/editor/issues/46))

**Fixed**

- **ai-chat-ui:** add trailing space after inserted #file mention ([#48](https://github.com/cook-md/editor/issues/48))

#### 0.1.0-alpha.23 · 2026-06-11

**Added**

- **cooklang-native:** add renderReport via cooklang-reports crate
- **cooklang:** add built-in report templates and template-file helpers
- **cooklang:** add Render Report command with template QuickPick
- **cooklang:** add renderReport RPC to CooklangLanguageService
- **cooklang:** add ReportWidget rendering report output as markdown
- **cooklang:** discover report templates in reports/ and templates/ dirs
- **cooklang:** make preview/report widgets focusable, fix stale-parse races, live template re-render
- **cooklang:** Render Report command — Jinja2 reports for recipes
- **cooklang:** render report output as markdown, HTML, or text by template extension
- **cooklang:** render reports for .menu files
- **cooklang:** search whole workspace for report templates via ripgrep
- **cooklang:** wire up report widget factory and contribution

**Fixed**

- **cooklang-native:** surface detailed template errors
- **cooklang:** enable Render Report from preview widgets, not only text editors
- **cooklang:** guard ReportWidget against stale and post-dispose renders
- **cooklang:** resolve report target from current main-area tab
- **cooklang:** reuse report widget by widget id, not factory cache

#### 0.1.0-alpha.22 · 2026-06-10

**Added**

- **branding:** default VSX registry to plugins.cook.md
- **branding:** default VSX registry to plugins.cook.md

#### 0.1.0-alpha.21 · 2026-06-09

**Added**

- **macos:** editor-style Quick Look preview (two-column, pills, badges, menu cards)

**Fixed**

- **macos:** sandbox the Quick Look appex so PluginKit registers it

#### 0.1.0-alpha.20 · 2026-06-09

**Fixed**

- **macos:** add required bundle keys to appex Info.plist so PluginKit registers it

#### 0.1.0-alpha.19 · 2026-06-09

**Fixed**

- **macos:** suppress get-task-allow on the Quick Look appex (notarization)

#### 0.1.0-alpha.18 · 2026-06-09

**Fixed**

- **macos:** pre-sign the Quick Look appex in CI so electron-builder can seal the app

#### 0.1.0-alpha.17 · 2026-06-09

**Fixed**

- **macos:** embed Quick Look appex before the resources/app cleanup guard

#### 0.1.0-alpha.16 · 2026-06-09

**Added**

- **cooklang-ai:** add includeHidden parameter to directory structure tool
- **cooklang-ai:** indented-tree directory structure output, hide dotfiles
- **linux:** enable GNOME spacebar text preview for .cook/.menu via MIME subclass
- **macos:** SwiftUI recipe preview view for Quick Look
- **macos:** declare .cook/.menu UTIs for Quick Look + file association
- **macos:** map CooklangRecipe to a testable preview view-model
- **macos:** open .cook/.menu files on Finder double-click (open-file event)
- **macos:** preview controller with parse + text fallback
- **macos:** recipe formatting helpers for Quick Look preview
- **macos:** scaffold Quick Look appex (XcodeGen + CooklangParser)
- **win,linux:** register .cook/.menu file associations

**Fixed**

- **linux:** make deb maintainer scripts superset electron-builder defaults

#### 0.1.0-alpha.15 · 2026-06-06

**Fixed**

- **cookbot:** externalize gRPC packages and add bundle structural check
- **lint:** make lint pass across all packages

## May 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.30.0 · 2026-05-18

**Added**

- add cook build static-site generator ([#344](https://github.com/cooklang/cookcli/issues/344))
- **shopping-list:** add --pantry and --ignore-pantry flags ([#340](https://github.com/cooklang/cookcli/issues/340))
- **sync:** OAuth 2.0 device-code login for CLI and Docker users ([#347](https://github.com/cooklang/cookcli/issues/347))

**Fixed**

- default new recipe path to current folder ([#332](https://github.com/cooklang/cookcli/issues/332)) ([#341](https://github.com/cooklang/cookcli/issues/341))
- don't treat Windows drive-letter colons as scaling delimiter ([#338](https://github.com/cooklang/cookcli/issues/338)), closes [#335](https://github.com/cooklang/cookcli/issues/335)
- **server:** recognize `duration` and `time required` as `time` aliases ([#342](https://github.com/cooklang/cookcli/issues/342)), closes [#320](https://github.com/cooklang/cookcli/issues/320)

## April 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.29.1 · 2026-04-24

**Fixed**

- resolve menu recipe references from collection root in CLI ([#330](https://github.com/cooklang/cookcli/issues/330))
- scale menu recipe references by servings/yield ([#329](https://github.com/cooklang/cookcli/issues/329))
- shop list other ordering

#### 0.29.0 · 2026-04-14

**Added**

- live updates for shopping list page ([#325](https://github.com/cooklang/cookcli/issues/325))
- migrate shopping list to new format with checked state ([#318](https://github.com/cooklang/cookcli/issues/318))

**Fixed**

- escape single quotes in JS string literals to prevent XSS ([#326](https://github.com/cooklang/cookcli/issues/326))
- include menu freehand ingredients in web shopping list ([#324](https://github.com/cooklang/cookcli/issues/324))
- ingredient and cookware names invisible when printing in dark mode ([#322](https://github.com/cooklang/cookcli/issues/322)), closes [#319](https://github.com/cooklang/cookcli/issues/319)
- unreadable plan card on shopping list in dark mode ([#323](https://github.com/cooklang/cookcli/issues/323))

#### 0.28.1 · 2026-04-09

**Fixed**

- remove openssl dependency to fix Linux release builds ([#317](https://github.com/cooklang/cookcli/issues/317))
- resolve npm dependency security vulnerabilities

#### 0.28.0 · 2026-04-08

**Added**

- add --url-prefix flag for reverse proxy subpath support ([#309](https://github.com/cooklang/cookcli/issues/309))
- add Swedish to language switcher
- Added swedish translation ([#310](https://github.com/cooklang/cookcli/issues/310))
- update cooklang-import to 0.9.3

**Fixed**

- handle non-ASCII characters in pantry TOML keys ([#311](https://github.com/cooklang/cookcli/issues/311)) ([#313](https://github.com/cooklang/cookcli/issues/313))
- improve cooking mode responsiveness on smartphones ([#306](https://github.com/cooklang/cookcli/issues/306))
- prevent print layout from truncating recipe content ([#307](https://github.com/cooklang/cookcli/issues/307)), closes [#304](https://github.com/cooklang/cookcli/issues/304)

#### 0.27.2 · 2026-04-02

**Fixed**

- add "m" unit abbreviation, text-only timer test
- address review feedback on Docker permission fix
- address review feedback on JSON-LD schema output
- address second round of review feedback
- improve JSON-LD schema.org output for HowToStep
- quote pantry section names containing spaces in TOML output
- quote pantry section names containing spaces in TOML output, closes [#292](https://github.com/cooklang/cookcli/issues/292)
- quote section name with space in seed pantry.conf
- remove unused import, add zero-duration timer guard test
- resolve Docker volume permission issues when creating recipes
- resolve Docker volume permission issues when creating recipes, closes [#287](https://github.com/cooklang/cookcli/issues/287)
- use existing sections in pantry Add Item form
- use existing sections in pantry Add Item form, closes [#293](https://github.com/cooklang/cookcli/issues/293)

### [Cook Editor](https://github.com/cook-md/editor/blob/HEAD/CHANGELOG.md)

#### 0.1.0-alpha.9 · 2026-04-23

**Added**

- Added EPL attribution, written-source offer, and an About dialog disclosing
  the Eclipse Theia upstream and the project's EPL-2.0 license.

#### 0.1.0-alpha.8 · 2026-04-22

**Fixed**

- Including a recipe in another recipe now pulls in any sub-recipe references
  with their resolved scales applied.
- Resolved servings and yield units correctly when adding a menu to the
  shopping list.

#### 0.1.0-alpha.7 · 2026-04-21

**Fixed**

- Restored frontend features (autocomplete, ingredient/cookware lookups) in
  the Electron build that had regressed after the upstream merge.

#### 0.1.0-alpha.6 · 2026-04-20

**Added**

- Manual `Check for Updates` command in the menu, plus auto-updater fixes so
  users on shipped builds receive new alpha releases.

#### 0.1.0-alpha.5 · 2026-04-20

**Fixed**

- `cookbot.proto` is now packaged into `app.asar`, fixing AI features in the
  shipped binary.

#### 0.1.0-alpha.4 · 2026-04-20

**Added**

- Restored the full release build matrix (macOS x64 + arm64, Windows, Linux)
  after stabilizing CI.

**Fixed**

- Cooklang LSP autocomplete now stays responsive after workspace changes
  (folder open/close, recipe rename, etc.).
- Aligned `@theia/monaco-editor-core` versions across packages to prevent the
  silent dual-Monaco registration bug.

#### 0.1.0-alpha.2 · 2026-04-17

**Added**

- macOS code signing and notarization in the release workflow.

**Fixed**

- macOS zip artifact filenames now include the architecture suffix to avoid
  collisions between x64 and arm64 builds.

#### 0.1.0-alpha.1 · 2026-04-17

**Added**

- Subscription account widget shows the AI token balance and reset date.
- Pro plan fallback when `planName` is absent on active subscriptions.
- Refresh subscription state when the account widget activates.
- Desktop-return callback for the upgrade flow so users land back in the
  editor after subscribing.

**Changed**

- Renamed CookEd → **Cook Editor** and refreshed the splash screen.
- Dropped the sync-feature paywall: workspace sync is available to every
  logged-in user.
- AI credits and plan label now read directly from the cook.md API
  (`ai_credits_remaining`, `plan_slug`, `plan_name`).

**Fixed**

- Stopped shipping the Rust `target/` cache inside macOS bundles, cutting
  installer size significantly.
- Honor `WEB_BASE_URL` for `Get AI Addon` and other external links from the
  account widget (lets staging builds point at staging cook.md).
- Re-seed the frontend subscription cache on token refresh so stale state
  doesn't survive a re-login.
- Use Theia's shared-dependencies import for `@lumino/messaging` to avoid
  duplicate copies in the Electron build.

## March 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.27.1 · 2026-03-24

**Fixed**

- filter artifact download in release pipeline
- filter artifact download to skip docker build cache in release pipeline

#### 0.27.0 · 2026-03-23

**Added**

- add fuzzy file reference autocomplete in editor

**Fixed**

- simplify regex patterns in editor completion

#### 0.26.0 · 2026-03-10

**Added**

- add CRUD subcommands to pantry CLI
- make Docker setup reusable and add automated image publishing

**Fixed**

- improve cook mode scroll, dark mode logo contrast, and print styles ([#264](https://github.com/cooklang/cookcli/issues/264), [#267](https://github.com/cooklang/cookcli/issues/267), [#268](https://github.com/cooklang/cookcli/issues/268))
- resolve two failing UI tests in CI

#### 0.25.1 · 2026-03-09

**Added**

- consolidate aisle.conf ingredients with synonyms
- group related ingredients in seed aisle.conf
- redesign seed folder to showcase Cooklang spec features

#### 0.25.0 · 2026-03-08

**Added**

- add GET /api/menus endpoint for listing menu files
- add GET /api/menus/*path endpoint for parsed menu data
- add GET /api/stats endpoint for recipe and menu counts
- add pantry expiring and depleted API endpoints
- show today's menu banner on recipes page
- show today's menu banner on recipes page

**Fixed**

- compile regexes once with LazyLock in menus handler
- make menu print view compact while keeping comfortable screen layout
- show ingredient quantities in shopping list print view
- simplify today's menu banner, remove meal pills and fix button padding

#### 0.24.0 · 2026-03-03

**Added**

- add cookcloud sync dependencies
- add CookCloud Sync section to Preferences page
- add CookCloud sync to CLI server
- add cooking_mode_ingredients field to RecipeSection
- add Docker build/push workflow with versioned images on ghcr.io
- add root docker-compose.yml, remove outdated docker/ directory
- add sync API endpoints (status, login, logout)
- add sync session and endpoint modules
- allow --host to take an optional IP argument
- make sync a default feature, exclude from Docker demo image
- make sync an optional feature flag
- populate cooking mode with uncombined aisle-sorted ingredients
- replace Dockerfile with multi-stage build for demo deployment
- start sync on server boot with graceful shutdown

**Fixed**

- add warning log on aisle file read failure in recipe handler
- address PR review feedback for sync implementation
- address review feedback for sync security, correctness, and UX
- align dev-dependency reqwest version with main dependency
- correct ENTRYPOINT arg order and add Docker build caching
- detect finished sync task and reflect accurate status in UI
- pin Docker builder stage to rust:bookworm for GLIBC compatibility
- sync bugs and code quality improvements
- updated sync
- use plain styling for CookCloud Sync section on preferences page
- use published cooklang 0.18.2 and async aisle file read
- use try_lock for sync handle to avoid blocking_lock panic

## February 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.23.0 · 2026-02-16

**Added**

- add print support for shopping list page
- **cooking-mode:** add 'c' keyboard shortcut for cooking mode
- **cooking-mode:** add Close button to done card
- **cooking-mode:** add cooking mode JS with carousel, swipe, and wake lock
- **cooking-mode:** add cooking mode stylesheet
- **cooking-mode:** add scroll wheel navigation between cards
- **cooking-mode:** add Start Cooking button to recipe page
- **cooking-mode:** add tap-to-crossout for mise en place ingredients
- **cooking-mode:** click prev/next cards to navigate
- **cooking-mode:** embed recipe JSON data in template
- **cooking-mode:** include cooking mode CSS and JS in recipe template
- **cooking-mode:** smart swipe — scroll within card, navigate at boundaries
- propagate server error messages to UI
- remove print buttons from recipe and shopping list views

**Fixed**

- **cooking-mode:** address PR feedback for code quality and accessibility
- **cooking-mode:** escape &lt;/script&gt; sequences in embedded JSON
- **cooking-mode:** remove recipe name from done card
- improve pantry page layout on small screens
- preserve all pantry item attributes when quantity is present, closes [#249](https://github.com/cooklang/cookcli/issues/249)
- render fractional quantities with units in shopping list, closes [#258](https://github.com/cooklang/cookcli/issues/258)
- reset step numbers per section in recipe and cooking mode

#### 0.22.0 · 2026-02-10

**Added**

- add keyboard shortcuts for web UI, closes [#248](https://github.com/cooklang/cookcli/issues/248)
- support backslash line breaks for formatting in steps and notes

**Fixed**

- allow dirty working directory for cargo publish and format code
- issues with line break
- optimize web UI layout for tablet-sized screens
- resolve clippy warnings for unnecessary_unwrap
- update dependencies to resolve security vulnerabilities
- use if-let instead of is_some + unwrap for ingredient references

## January 2026

### [CookCLI](https://github.com/cooklang/cookcli/blob/HEAD/CHANGELOG.md)

#### 0.21.0 · 2026-01-21

**Added**

- **api:** add GET /api/recipes/raw/{path} endpoint
- **api:** add PUT /api/recipes/{path} endpoint
- **editor:** add autosave, remove preview, rename Cancel to Back
- **editor:** add CodeMirror editor entry point
- **editor:** add Cooklang syntax mode for CodeMirror 6
- **editor:** add delete recipe, improve editor UX
- **editor:** add LSP connection status indicator
- **editor:** add LSP document synchronization
- **editor:** add LSP-powered autocomplete
- **editor:** add new recipe creation page
- **editor:** add preview toggle
- **editor:** display LSP diagnostics in editor
- **editor:** integrate CodeMirror with syntax highlighting
- **editor:** Phase 4 - LSP client & full features
- **i18n:** add editor translation keys
- **i18n:** add LSP status translation keys
- improve PWA [#239](https://github.com/cooklang/cookcli/issues/239)
- **lsp:** add WebSocket to LSP subprocess bridge
- **lsp:** register WebSocket LSP endpoint at /api/ws/lsp
- **ui:** add /edit/{path} route for recipe editor
- **ui:** add Edit button to menu page
- **ui:** add Edit button to recipe detail page
- **ui:** add editor template with textarea
- **ui:** add New Recipe button to recipes list

**Fixed**

- add 1MB request body size limit
- address TOCTOU race condition in create_recipe
- clippy
- display errors to user via toast notifications
- **editor:** address code review feedback for recipe creation
- **editor:** pass base_path to LSP for aisle.conf loading
- **editor:** prevent HTML escaping of JSON in template
- **editor:** reset line-scoped states and fix Makefile clean target
- **editor:** use HighlightStyle for proper syntax highlighting
- fmt
- fmt
- improve LSP bridge task cleanup and document buffer size
- lsp version
- use published language srver
- use spawn_blocking for synchronous canonicalize calls
- use tokio::fs for async file deletion in recipe_delete
- use tokio::fs for async file operations in recipe_save
- use tokio::fs for async file reading in edit_page
- use tokio::fs for async file reading in pantry_page
- use tokio::fs for async file reading in recipe_raw
- validate filename before sanitization in create_recipe

#### 0.20.0 · 2026-01-16

**Added**

- add cook lsp subcommand for language server support
- also publish in crate
- combine duplicate ingredients in recipe display
- combine duplicate ingredients in web UI recipe display
- log context paths in LSP for debugging

**Fixed**

- display more context for errors
- extra space removed [#226](https://github.com/cooklang/cookcli/issues/226)

#### 0.19.3 · 2026-01-04

**Fixed**

- respect explicit low thresholds in pantry depleted command, closes [#228](https://github.com/cooklang/cookcli/issues/228)
- update macOS runners from deprecated macOS-13
