# TravelTogether — Project notes

Working notes for the team: how the site is put together, the rules every page follows, and where things live. The page-by-page guide and the deployment steps are in [README.md](README.md); the project proposal is at [proposal/](https://muso081.github.io/Travel/proposal/).

## Team and ownership

| Member | Student ID | GitHub | Built |
| --- | --- | --- | --- |
| Muhammadmuso | 202637351 | [muso081](https://github.com/muso081) | Explore and destination details, plans, admin page, accounts and database (Supabase), redesign, languages, GitHub Pages setup |
| Bisyorbek | 202537259 | [bisyorbek2006](https://github.com/bisyorbek2006) | First Itinerary and Packing pages, first home page |
| Nazarbek | 202637334 | [rajabbaevnazarbek21-glitch](https://github.com/rajabbaevnazarbek21-glitch) | First Budget page, logo |

Each page has its own HTML, CSS and JS file, so one person can change a page without touching the others.

## Pages

| Page | Files |
| --- | --- |
| Explore (home) | `index.html`, `destinations.css`, `destinations.js` |
| Itinerary | `itinerary.html`, `itinerary.css`, `itinerary.js` |
| Budget | `budget.html`, `budget.css`, `budget.js` |
| Packing | `packing.html`, `packing.css`, `packing.js` |
| Log in | `login.html`, `login.css`, `login.js` |
| Admin | `admin.html`, `admin.css`, `admin.js` |
| Privacy and Terms | `privacy.html`, `terms.html`, `legal.css`, `legal.js` |

## Look and feel

- **Style:** Liquid Glass — see-through, blurred glass panels over a photo, a floating glass header, pill-shaped buttons, and a glass bubble that slides to the tapped tab before the page loads.
- **Themes:** light and dark. The site follows the device setting; the header button switches it and the choice is saved as `tp:theme`.
- **Typeface:** Overpass, stored in `fonts/` (Latin and Cyrillic files, licence in `fonts/OFL-Overpass.txt`).
- **Accent colour:** electric blue `#4040F2` on a near-black ink `#0C0C1D`.
- **Accessibility:** labelled form fields, visible focus, keyboard support for menus and search suggestions, colour contrast checked in both themes, reduced motion respected.

## Languages

- English is written in the pages themselves. Russian, Korean and Uzbek live in `i18n/ru.js`, `i18n/ko.js` and `i18n/uz.js`, one dictionary per language.
- Only the chosen language's file is loaded. The translator swaps text as it appears, including text added later by the page scripts (a `MutationObserver` watches for it).
- Plurals use `Intl.PluralRules`; dates, numbers and money use the language's own formats.
- The choice is saved as `tp:lang`.

## Data

**In the browser (`localStorage`).** Every page works without an account.

| Key | Holds |
| --- | --- |
| `tp:trip` | The active trip (only the Explore page writes it) |
| `tp:trips` | All saved trips |
| `tp:itinerary:<trip id>` | That trip's activities |
| `tp:budget:<trip id>` | That trip's budget and expenses |
| `tp:packing:<trip id>` | That trip's travelers and packing items |
| `tp:favorites` | Saved destinations |
| `tp:theme`, `tp:lang` | The visitor's theme and language |

**In the cloud (Supabase).** Set up by [`database.sql`](database.sql).

| Table | Holds | Who can use it |
| --- | --- | --- |
| `profiles` | Display name and `is_admin` flag, one row per account | Each user reads only their own row |
| `user_data` | Each user's trips, schedules, budgets and packing lists, one row per key | Each user reads and writes only their own rows |
| `destinations` | Destinations added by admins | Everyone reads; only admins add, edit or delete |

These rules are row-level security policies inside the database, so they hold even if someone changes the JavaScript. The site only contains the public "publishable" key.

**Sync.** When a user logs in, trips made before logging in are added to the account. After that, changes are saved to `user_data`, and opening the site on another device loads them back.

## Photos

The 18 built-in destinations use photos stored in `photos/`. On the admin page, a photo for a new destination can be found through the Wikipedia API, dragged in, or linked.

## Rules for working on the code

1. Keep to your own page's files.
2. Only the Explore page writes `tp:trip` and `tp:trips`; other pages read them.
3. Dates are `YYYY-MM-DD`; money is stored in whole minor units (cents); a trip's currency never changes after it is created.
4. Before pushing, try the page with no trip, with a normal trip, signed out and signed in, on a phone-sized window, and with the keyboard only.
5. Every push to `main` updates the live site, so check the page locally first (`python3 -m http.server 8000`).
