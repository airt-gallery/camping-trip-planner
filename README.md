# Camping trip planner

A free, offline camping trip planner for a family or group, on your phone. Pick your dates, add who's coming, tick off the gear, plan the meals for each day, and watch the who-brings-what list fill itself in.

Built by MSTR BLDR on **AiRT Official**, to teach how apps link lists together with IDs, so one change shows up everywhere.

**General guide only.** Before lighting any fire, check your state or territory fire service for fire bans and the fire danger rating (for example, the CFS in South Australia). Fire bans can change from day to day, and campgrounds have their own rules.

## What it does

- **The trip:** a name, a place, and a first and last day (up to 14 days). The top card shows the days and nights. A last day before the first day gets a plain message.
- **Who's coming:** add up to 20 people (the same name twice is refused). **Remove** needs two taps, and that person's jobs go back to "Still to sort".
- **Gear checklist:** **Add starter list** puts in 22 common camping things (tent, pegs, sleeping bags, camp stove, cooler and ice, first aid kit, sunscreen and more). Add your own items, tick each one when it's packed, and pick who brings it. Remove an item with two taps.
- **Meal plan:** breakfast, lunch and dinner for every day of the trip, each with a cook.
- **Who brings what:** a list for each person, worked out from the gear and the meals, plus **Still to sort** for anything without someone.
- **Top card:** days, nights, people, a packed bar, meals planned and jobs still to sort.
- **Fire safety first:** a reminder to check your state or territory fire service before lighting any fire.
- **Start a new trip** clears everything and needs two taps. Two-tap buttons disarm after 5 seconds.
- Saved in this browser only (key `camping-trip-planner-data`). Works offline. One file, plain HTML, CSS and JavaScript; the tent-under-the-stars picture is drawn in code (inline SVG). No libraries, web fonts, pictures, logos, trackers, accounts or Ai features. Anything you type is shown as plain text.

The names and the place in the video (Pip, Jarrah, Aunty Wren, Banjo, and Kookaburra Bend) are made up. No real people or places appear.

## IDs link the lists together (today's skill)

- **Everyone coming gets an ID number,** like a name tag.
- **Gear and meals don't copy anyone's name.** Each one just holds the ID of the person bringing it or cooking it (0 means not sorted yet).
- **Who brings what:** make an empty list for each person, walk through the gear and the meals, and drop each job into the list with the matching ID. No match goes into Still to sort. That's why one change (like removing someone) shows up everywhere.
- **The trip days:** start at the first day and add one day at a time until the last day. Each day is a key like `2027-01-09`, made at midday so daylight saving can't push it onto the wrong day.

## How it was tested

Checked in headless Chrome with the internet blocked and the clock fixed (67 automated checks, all pass). 400 random trips: every list of days, packed count and per cent, meal count and who-brings-what list matched a separate Python count. Dates across New Year, a leap day (29 February 2028) and month ends; a one-day trip; a last day before the first day and a trip over 14 days refused with a plain message. Through the buttons: trip name and place, dates, a name needed, the same name twice refused (any capitals), the Enter key, the starter list, your own items, the same item twice refused, ticking and unticking, who brings it, meals and cooks, saved after a reload, the two-tap remove with its 5-second disarm, jobs moving to Still to sort, removing an item, shortening the trip, all packed, and the two-tap new trip. Odd names (like `<img ...>`, quotes and emoji) shown as plain text, long names cut, odd or broken saved data cleaned up safely, the fire-ban and general-guide wording, every visible button and field at least 44 px, no sideways scroll at 320 px, 390 px and 1280 px, no console errors and no network requests.

## How to run

**Use it free:** https://airt-gallery.github.io/camping-trip-planner/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

Your trip stays in that browser on that device. Clearing your browser data clears it.

## The ASTARR prompt used

PROBLEM: Every summer we go camping with family and friends, and the planning lives in a messy group chat. Someone forgets the tent pegs, two people bring a cooler and nobody brings the ice, nobody knows who's cooking dinner on Saturday, and we always arrive without something. I want one simple planner on the phone for the whole trip.

ASTARR PROMPT

ACT AS: A friendly Australian app builder and keen camper who explains in plain words how apps link lists together with IDs, so one change shows up everywhere.

SPECIFIC TOPIC: A camping trip planner for a family or group. Trip dates, who's coming, a gear checklist, a meal plan for each day, and a who-brings-what list worked out from it all.

ACTIONS: Let me name the trip, pick the start and end dates and see the days and nights. Add who's coming, and remove someone with two taps. Give me a starter gear list I can add to, tick off as packed, and give each item to someone. Make a breakfast, lunch and dinner plan for each day of the trip, with a cook for each meal. Show a who-brings-what list for each person and a list of jobs still to sort. Add a fire-ban reminder to check the state fire service, like the CFS in South Australia, before lighting any fire. Then test it: random trips checked against a separate count, dates across months and years, odd names and a reload.

RESULT&RULES: I want one mobile web page with big buttons that's easy to use outdoors, saved on this phone only. No connections to the internet or Ai tools, no accounts, and no outside fonts, pictures or logos; draw any art in code. Show anything typed as plain text. Say it's a general guide only. Made-up names in any example. Australian English, family-friendly, no personal details.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code and wording: MIT. See [LICENSE](LICENSE).

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
