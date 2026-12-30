# Changelog

What changed in each release of cook.md (the website, recipe import and
sync), newest first. A release with nothing to say to the people who use it is
left out. Internal engineering notes stay in the private repository; this file
is generated from it.

## [0.23.144] - 2026-12-29

### Added

- The iPhone and Android help pages explain how to save a copy of all your
  recipes as one file, what is in it, and how to put recipes back.
- The help for the iPhone and Android apps explains how to add nutrition
  values to a recipe.

### Changed

- The Android app's help explains how to turn off features you don't use, and
  how to change the amounts in a meal plan now that a plan has no scale button.
- The iPhone app's help explains how to turn off features you don't use, and
  how to change the amounts in a meal plan now that a plan has no scale button.
- The apps' help says how nutrition is worked out with Cook Basic, and what is
  sent for it.
- The "Add your recipes" page in the phone apps has a card for batch import:
  bring a whole collection from another recipe app, or a list of recipe links.

### Fixed

- Importing a recipe from an empty photo, for example one that is still
  downloading to your phone, now tells you which photo it is instead of
  reporting a problem on our side.

## [0.23.143] - 2026-12-28

### Fixed

- Imports: steps like "place all the ingredients in a blender" now more often
  name the ingredients with their amounts, so they reach your shopping list.
- Imports: when a recipe uses butter in two parts ("4 tablespoons", then "the
  remaining 10"), your shopping list more often has all of it.
- Imports: "half a lemon" in a list of ingredients is saved as ½ lemon.

## [0.23.142] - 2026-12-28

### Changed

- When a site won't let us read its recipes, the phone app now tells you how
  to import the page anyway: open it with "Browse the web" and tap "Clip
  Recipe". The website says the same, next to the browser extension.

## [0.23.141] - 2026-12-27

### Changed

- Import, Batch import, Kickstart, Download, Contact and the device code page
  look like the rest of the app: the same titles, cards, fields and buttons.
- Signed in, **Pricing** and the other public pages have a "← Your tools" link
  back to the app, and **Download** shows the app's menu.

### Fixed

- A failed or running batch import no longer shows an empty "Recipes" line.
- The fields of the import forms have names a screen reader can read.
- On Pricing, a long button label wraps instead of being cut off.

## [0.23.140] - 2026-12-27

### Fixed

- The help pages no longer show the cook.md logo twice when you are signed in.

## [0.23.139] - 2026-12-27

### Changed

- **Settings** is one place now: Account, Preferences, Subscription and API
  keys are tabs of the same page, and the menu has one Settings item instead
  of Subscription, Profile and Sign out. Signing out is on the Account tab.
- Your import preferences and your diet, allergies and other food answers are
  together under Preferences.
- The Subscription page says what your plan includes in plain words, such as
  "50 photo imports a month".

### Fixed

- The profile form no longer has an email field that looked editable but was
  never saved. To change your address, write to us.
- If your subscription has ended, the Subscription page offers the same plan
  again, not only the other one.

## [0.23.138] - 2026-12-27

### Added

- **Conversions**: every recipe you turned into Cooklang while signed in, on
  the web and in the apps, is now listed in one place. Open it, download the
  `.cook` file again, or retry one that failed.
- **Shares**: see the recipe links you made while signed in, copy them again,
  or stop sharing. A stopped link no longer works for anyone.

### Changed

- The menu on cook.md has names next to its icons, and on a phone it opens
  from the top of the page instead of taking up the left side. It is also
  there when you read a shared recipe while signed in.
- Shared recipes, converted recipes and My recipes now look the same, in the
  font of the rest of the site, with servings buttons and cook mode on all
  three.

### Fixed

- The link to your recent conversions on the Import page no longer sends you
  to the home page.
- A recipe name with an apostrophe shows correctly in the browser tab.

## [0.23.137] - 2026-12-26

### Changed

- When CookBot turns a link or a pasted text into a recipe, or searches the web,
  it now takes a little from your monthly CookBot allowance: about a twentieth
  of what a prompt takes for a recipe, and a fiftieth for a search.

## [0.23.135] - 2026-12-25

### Changed

- When a recipe import fails because of a problem on our side, the page says so in plain words. It showed technical text before.

### Fixed

- Recipe pack answers given without signing in no longer change the allergies and tastes saved in an account with the same email. CookBot uses such answers after the emailed link was opened.
- The refund button on the subscription page works again. A refund that our support makes ends the subscription too.

## [0.23.134] - 2026-12-25

### Changed

- The privacy policy says how long Anthropic, which powers CookBot and checks
  imported recipes, keeps what it receives: normally about 30 days.

### Fixed

- CookBot could fail to answer when your cooking preferences were written
  in a language with non-English letters, or had an emoji or a long dash in
  an unlucky place. It now answers whatever they contain.

## [0.23.133] - 2026-12-25

### Changed

- What you write to CookBot, and its answers, are now deleted from our server
  after 3 days instead of 90. The privacy policy says so, and says what CookBot
  gets when you ask it to sort your shopping list.
- Recipe packs no longer bring a ready-made list of store aisles, so your
  shopping list is not sorted for a store that is not yours. To set up your
  own, see "Sort the aisles your way" in Help. Packs you already have stay as
  they are.

## [0.23.132] - 2026-12-24

### Fixed

- CookBot in Cook Editor no longer asks you to sign in again when cook.md is
  briefly unavailable.

## [0.23.131] - 2026-12-24

### Changed

- After five wrong sign-in codes, the next code we email you has twelve digits
  instead of six. Type or paste it the same way. Once you have signed in, codes
  have six digits again.

### Fixed

- CookBot in Cook Editor can now turn a recipe link or pasted recipe text into a
  Cooklang recipe. Before, every conversion failed.

## [0.23.130] - 2026-12-23

### Changed

- Importing a whole collection now gives every recipe the same checks as a
  single import: missing ingredients and wrong amounts are caught and
  repaired, and a recipe that is only an ingredient list is kept as its list.
- When some recipes of a collection can't be converted, the email says how
  many, and the download has a `failed-recipes.txt` with their names and why.
- CookBot answers a plain nutrition question about a recipe or a meal plan
  with one standard report, where it used to write a new one each time.

## [0.23.128] - 2026-12-17

### Added

- History for your recipes on cook.md: open a recipe under My recipes and
  choose History to see its earlier versions, read any of them, see what
  changed, and restore one. The version you had stays in the history.

### Fixed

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

## [0.23.126] - 2026-12-16

### Changed

- The privacy policy explains what the Android app does when you add your
  shopping list to Google Tasks: what it reads, what stays on your phone, and
  how to take the access back.

## [0.23.125] - 2026-12-14

### Added

- A new guide, Plan Christmas dinner with a menu file: every dish in one
  `.menu` file, scaled for your table, with make-ahead jobs on Christmas Eve,
  one shopping list, and the plan on your iPhone while you cook. Next year
  you start from this year's file.

## [0.23.124] - 2026-12-13

### Changed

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

### Fixed

- Cookify keeps an ingredient list with a sentence or two around it (a
  caption with a storage tip, a cookbook teaser that points to a page) as
  a recipe of its lines, instead of failing with "No recipe found".
- Cookify no longer removes a correct amount while tidying a recipe: butter
  listed for the crust, the filling and the topping keeps all three amounts,
  and an ingredient keeps its amount where the recipe first uses it.

## [0.23.123] - 2026-12-09

### Changed

- The "page not found" and "something went wrong" pages have a new look,
  with drawings in the style of the home page and links back to cook.md,
  the blog and help.

### Fixed

- Imported recipes stay in the language they were written in. Some Dutch
  recipes came back translated into Afrikaans, and many imported in bulk
  (from a list of links or another app's export) came back in English.

## [0.23.122] - 2026-12-08

### Added

- Pictures in blog posts can have a short caption underneath. The meal
  planning mistakes post now explains each of its three pictures.

## [0.23.121] - 2026-12-06

### Changed

- The Cook Editor, CookBot, home and mobile pages show real, readable
  screenshots: a recipe and its source, the shopping list, a week's plan, a
  report checking the plan against targets, and CookBot fixing a plan that
  missed one. The post on saving Instagram recipes shows a caption going
  into Cookify and the recipe that comes back.

## [0.23.120] - 2026-12-05

### Changed

- Every blog post has a hand-drawn header illustration, shown above the post
  and beside it in the blog list. Links to a post, the blog or any other
  cook.md page now show a picture card when shared on social media and in
  chat apps.
- A shared recipe's link preview is redesigned: a dark card with the recipe's
  name, time and servings, and its first photo when the recipe has one.
  Links shared before today get the new card too.

## [0.23.117] - 2026-12-03

### Changed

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
  

## [0.23.116] - 2026-12-03

### Changed

- The `/for/` pages are no longer linked from the home page, `/pricing` or
  the footer. The pages themselves are unchanged and stay in the sitemap.
  

## [0.23.115] - 2026-12-02

### Changed

- The post on five common meal-planning mistakes opens with an illustration.
  

## [0.23.114] - 2026-12-02

### Added

- A second gift discount code: `BROWSER` takes 20% off a gift year of Cook
  Basic or Cook Pro until 31 December 2026, with the code already applied
  at cook.md/gift/thebrowser.
  
- A reader who arrives from an ad that carries a gift discount code is
  shown the offer on blog posts and in the strip above the landing pages,
  with a link to the page where the code is applied.
  

### Changed

- The gift pages for an offer (cook.md/gift/recomendo, cook.md/gift/thebrowser)
  say that the year can be bought for oneself.

## [0.23.113] - 2026-12-02

### Changed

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
  

### Fixed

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

## [0.23.112] - 2026-12-02

### Added

- The gift form takes a discount code. `RECOMENDO` takes 20% off a gift
  year of Cook Basic or Cook Pro until 31 December 2026, and
  cook.md/gift/recomendo says what Cook is before the gift form, with the
  code already applied.
  

## [0.23.110] - 2026-11-30

### Fixed

- Imported recipes keep both parts of an amount like "1 cup plus 2
  tablespoons": each part is tagged, so the shopping list and scaling are
  right, and a part the converter left out is now caught. "1 + 1/4
  cups" and decimal commas ("37,5 g") now scale.
- A link to a PDF now says "This link is a file, not a web page" instead of
  "No recipe found", and a site that blocks our importer is no longer
  reported as a page that does not exist.

## [0.23.107] - 2026-11-26

### Added

- A "Give Cook for the holidays" banner above the landing-page nav, linking
  to the gift page. It comes down by itself after 31 December 2026.

## [0.23.106] - 2026-11-26

### Changed

- Importing from Paprika, Mealie, Crouton, Nextcloud Cookbook, Cookmate,
  Copy Me That, Recipe Keeper and Plan to Eat brings over more of each
  recipe: its photo (Plan to Eat only links photos, so they stay behind),
  description, servings, prep and cook times, and tags or categories, as
  imports from Mela already did. Servings now come over from Mela and
  Tandoor too.
- One recipe your import can't read no longer fails the whole file: it is
  skipped, and the rest come through.

### Fixed

- Mealie backups, Cookmate backups and HTML exports, and a zipped Nextcloud
  Cookbook folder no longer say "no recipes found". A Crouton "Export all" ZIP and a single
  Paprika recipe file can be uploaded too.

## [0.23.105] - 2026-11-26

### Fixed

- Signing in to Cook Sync from your computer no longer sometimes drops you
  on the dashboard instead of the "Sign in to Cook Sync Agent" page, which
  left the app signed out.
- Importing a Tandoor export brings over every recipe with its ingredients,
  steps, tags, times and photo. Before, the full export said "no recipes
  found", and a single recipe came out empty.

## [0.23.104] - 2026-11-24

### Fixed

- Kickstart packs keep to the time you gave for each meal more often: a
  "5–10 minute" breakfast now gets 10-minute recipes instead of 20-minute
  ones, and a vegan pack with a 30-minute limit no longer fills up with
  45-minute dishes.
- A meal you said you have an hour or more for (or batch-cook ahead) is no
  longer filled with the quickest recipes.
- Recipes made with dashi, fish sauce or oyster sauce are now treated as
  containing fish or shellfish, so they stay out of packs for people who
  avoid them, and out of vegetarian packs.

## [0.23.103] - 2026-11-24

### Added

- A gift year now ends with two emails to the recipient: the one a week
  before, and a second on the last day, with the link to subscribe.

## [0.23.102] - 2026-11-24

### Added

- New on the blog: five common meal-planning mistakes, shown on one ordinary
  week of full days (breakfast, lunch, dinner and snacks) scored with Core
  Vitals, with the changes that took it from 8 to 13 of 17 targets.

### Fixed

- Redeeming a gift works. In 0.23.100 and 0.23.101 the "Start my year" button
  answered "The change you wanted was rejected" in every browser.

## [0.23.101] - 2026-11-23

### Fixed

- The gift page's "Continue to payment" button opens the payment page. In
  0.23.100 it answered "The payment page could not be opened" for everyone.

## [0.23.100] - 2026-11-23

### Added

- You can give someone a year of Cook Basic or Cook Pro at cook.md/gift. It is
  one payment that does not renew, sent by email on the day you choose or
  printed, and redeemed at cook.md/redeem without a card.

## [0.23.99] - 2026-11-22

### Fixed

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

## [0.23.93] - 2026-11-20

### Added

- A guide to checking a meal plan against daily nutrient targets, at
  `/help/guides/nutrient-targets`.

## [0.23.92] - 2026-11-18

### Fixed

- A sign-in form sent twice no longer shows "Code has expired". Sign-in codes
  last 10 minutes.

## [0.23.91] - 2026-11-17

### Changed

- Converting a recipe on the web without signing in is limited to 10 a day.
- The pricing page and the sync help now say that sync covers your shopping
  list as well as your recipes.

## [0.23.90] - 2026-11-14

### Added

- The apps page shows a QR code to the store when you open it on a computer.
- The convert page links to the Recipe Clipper browser extension.

### Fixed

- A message sent through the contact form while signed in may contain links.

## [0.23.89] - 2026-11-14

### Fixed

- An import that fails now says why.
- The error page says so when a page or a text holds no recipe.

## [0.23.88] - 2026-11-13

### Added

- Bulk import from a pasted list of recipe links, up to 100 at a time. You get
  an email with a zip of `.cook` files, and a `failed-links.txt` naming the
  links that did not convert.

### Fixed

- An amount written as `6-1/2` is read as a number.
- Converting units keeps a container's count ("2 cans" stays 2 cans).
- A source that is only a list of lines, with no method, keeps its lines
  instead of being refused.

## [0.23.86] - 2026-11-12

### Fixed

- Importing a text that is only a link imports the page behind the link.
- Saving an edited recipe keeps its line breaks.

## [0.23.84] - 2026-11-10

### Added

- cook.md accepts recipes sent by the Recipe Clipper browser extension.

## [0.23.82] - 2026-11-10

### Added

- The home page shows your tools as tiles once you are signed in.
- Bulk import is linked from the home page, the sidebar, the convert help and
  the import form.

## [0.23.81] - 2026-11-09

### Added

- Bulk import takes a zip of your own text and Markdown files.

### Changed

- Bulk import converts up to 2,000 recipes a month.

## [0.23.80] - 2026-11-08

### Fixed

- A site that blocks the importer is reported as that, instead of "No recipe
  found".
