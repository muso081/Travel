# TravelTogether — Use cases

Who uses the site and what they do with it, step by step.

## Users

| User | Who they are |
| --- | --- |
| **Visitor** | Anyone who opens the site. Can plan a whole trip without an account; it is saved in their browser. |
| **Member** | A visitor who made an account. Their trips are saved online and follow them to any device. |
| **Admin** | A member with admin rights. Can also manage the list of destinations. |

## UC1 — Find a destination

**User:** Visitor
1. Opens the Explore page.
2. Types a city, country or activity in the search box, or picks a region or activity filter.
3. Sees matching places with their daily cost while typing.
4. Opens a destination to see its highlights, best time to go, ideal length of stay and sample daily costs.

**Result:** the visitor knows enough about a place to decide.

## UC2 — Create a trip from a plan

**User:** Visitor
1. In a destination, opens its plans (Saver, Classic, Comfort or Luxury), sorted cheapest first.
2. Chooses a plan.
3. Sets the start date and the number of travelers, then creates the trip.

**Result:** the trip becomes the active trip, and its itinerary and budget are already filled in from the plan.

**Other path:** "Plan it myself" creates an empty trip with only the destination, dates and travelers.

## UC3 — Plan the days

**User:** Visitor
1. Opens Itinerary; the active trip is shown at the top.
2. Picks a day and adds an activity with a title, start time, duration, location and notes.
3. Sorts the day by start time, moves or edits activities, and checks the free time between them.
4. Prints the schedule if needed.

**Result:** a day-by-day plan the group can follow.

## UC4 — Track the money

**User:** Visitor
1. Opens Budget and sets a spending limit for the trip (or leaves it empty).
2. Adds expenses with a description, amount, category, date, and paid or planned status.
3. Reads what is left, what is paid, what is planned and the cost per traveler, and filters the list.

**Result:** the group sees where the money goes and what each person's share is.

## UC5 — Pack together

**User:** Visitor
1. Opens Packing and renames the travelers.
2. Adds items one by one, or adds a template (for example City, Beach or Winter).
3. Ticks items as they are packed.

**Result:** each person sees their own progress and nothing is forgotten.

## UC6 — Keep trips on every device

**User:** Visitor → Member
1. Opens Log in and creates an account with an email and a password of at least 6 characters.
2. Trips made before logging in are added to the account.
3. Later, logs in on another device.

**Result:** the same trips, schedules, budgets and packing lists appear on both devices.

## UC7 — Manage destinations

**User:** Admin
1. Opens the Admin page (normal users never see it).
2. Adds a destination with its name, country, region, currency, description, highlights, best time to go, sample daily costs and a photo (found on Wikipedia, dragged in or linked), or edits an existing one.
3. Exports or imports the whole list as a JSON file as a backup.

**Result:** the new or changed destination appears on Explore for everyone.

## UC8 — Change language or theme

**User:** Visitor
1. Uses the globe button in the header to choose English, Russian, Korean or Uzbek.
2. Uses the sun or moon button to switch between the light and dark theme.

**Result:** the whole site changes at once, and the choice is remembered next time.
