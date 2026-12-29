# Showing Up: product spec

Status: approved by the owner on 29 December 2026. "Showing Up" is a working name.

## What it is

**A training programme that adapts to your life, so you never have to start over.**

A calm, beautiful iPhone app that always knows today's session, fits it to the time and energy you have, and helps you come back after a gap.

**The test for every feature:** does this make someone more likely to show up next week? If not, it stays out.

**The loop:** see today's session → fit it to your day → train and log → the app sets the next weights → your week fills up.

## The problem

Many people start very motivated, train consistently for a week or two, then miss days because of soreness or tiredness, and stop. Most trackers reward streaks, so a missed day feels like failure. This app plans for that day instead.

## Who it's for

The first two users, each on their own iPhone with their own account and programme. The main case is someone who wants to lose fat and gain muscle, training 3 days a week for about an hour.

## The three releases

| | 0.1: use it at the gym | 0.2: make it personal | 0.3: make it premium |
|---|---|---|---|
| **Account and data** | Apple, Google or guest, sync, restore, export and import, deletion | | |
| **Programmes** | Four, with a recommendation | Two more, and make your own | |
| **Training** | Logging, rest timer, progression, first-session weights, weight steps, swaps, reorder, undo, notes, warm-up sets, finish time, haptics | Full gym profile, plate calculator | Live Activities |
| **Exercises** | Every one the programmes and swaps need, with demonstrations, all inside the app | A searchable library of 500 or more, with downloads | |
| **Adapting** | Time available, fresh/sore/tired, easy start, missed days, simple comeback | Sore muscles, full comeback, planned breaks, adaptive schedule | Patterns in your routine, sleep and runs from Garmin |
| **Consistency** | Minimum, target and stretch | Weekly reflection | Monthly review, widget |
| **Partner** | | Private partner mode | |
| **Routine** | Evening reminder | | Morning alarm |
| **Progress** | History, records and session recap | Strength and body in detail | Nutrition |
| **Food** | | | Calories, protein, saved meals |

The first two users start training with 0.1 as soon as it is ready. What they learn can change 0.2 and 0.3.

## Release 0.1

### Setup

1. **Continue with Apple, Continue with Google, or Continue as guest.** Nothing else, and no passwords. Guest needs no connection.
2. If the account already has training in it, the app restores it and skips the rest.
3. Your first name, main goal, experience, days you can realistically train, time, equipment, and what has stopped you before.
4. The app recommends one programme and says why. You can browse the others.

Apple Health and other permissions are asked for only when a feature needs them.

### Today

- The greeting and date, this week's sessions as dots, and today's session: name, number of exercises, minutes, week 3 of 8, and the first exercises.
- One main button, **Start workout**. Below it, **Short on time?** and **Adjust today**.
- On a rest day, it says when the next session is.

### Programmes

Each one says where it comes from:

- **Known method:** a published coach's method, credited by name, in our own words. It follows its author's rules.
- **Evidence-based:** written by us from the American College of Sports Medicine's 2026 guidelines, and labelled as ours. It never claims that a professional wrote or approved it unless one has.
- **Yours:** made by you, from 0.2.

**What the review found.** The second draft's three programmes all had 3 days and suited beginners, and two of them were nearly the same. So Full Body Foundations becomes the later weeks of Build the Habit, and 0.1 now covers 2, 3 and 4 days, beginner and intermediate, and both muscle and strength.

| Programme | For | Level | Days | Minutes | Release |
|---|---|---|---:|---:|---|
| First Steps | Starting, with little time | Beginner | 2 | 30-45 | 0.1 |
| **Build the Habit** (the main case) | Muscle while losing fat | Beginner to early intermediate | 3 | 60 | 0.1 |
| GZCLP, by Cody Lefever | Strength, mostly barbell | Beginner to early intermediate | 3 | 60 | 0.1 |
| Upper / Lower | Muscle, with more volume | Intermediate | 4 | 60 | 0.1 |
| Strength & Muscle | Both | Intermediate | 3 | 60 | 0.2 |
| Advanced Hypertrophy | Muscle | Advanced | 4-5 | 60-75 | 0.2 |

GZCLP is a known method and the rest are evidence-based. An advanced lifter has no programme of their own until 0.2, and the app says so.

**Lifecycle.** Every programme states how many weeks it lasts, when its lighter weeks are, what happens when a lift stalls, what to do at the end (repeat it, or move to a named next programme) and how your weights carry over.

### First session: finding your weights

- For each exercise: how to do it, a light first set, then "How did that feel?". The next sets adjust, and the result is remembered.
- No one-rep maximum and no gym jargon.

### Weight steps

- In setup you confirm your gym's smallest plates, and the dumbbell and machine steps. Common ones are already filled in.
- You can correct a single machine during a session. The app never suggests a weight you can't load.

### Progression

- The app shows the reason for every weight, and you can change it: "Next time 42.5 kg. You did all three sets at 40 kg and could have done more."
- After an exercise's last set you can answer **How did that feel?** Very easy, comfortable, challenging or too difficult.
- No AI. The same history always gives the same answer.
- Rules have versions, so a programme update never rewrites past workouts.

**Only an exercise done as planned can move your weight down.** Sets removed for time, soreness or tiredness, or never reached, are not misses.

These are the rules for our own programmes. A known method uses its author's rules for the first four rows, and ours for the rest.

| What happened | What the app does |
|---|---|
| Every set reached the top of its rep range | Weight goes up one step. If it felt too difficult, it stays once more. |
| Some reps missed | Weight stays, and you aim for one more rep. |
| Below the bottom of the range in three sessions in a row | Weight drops about 10%, to one you can load. |
| Rebuilding after a drop | It goes up one step at a time, by the usual rule. |
| Under 2 weeks away | No change. |
| 2 to 4 weeks away | About 10% lighter, with fewer sets for the first week. |
| More than 4 weeks away | About 20% lighter, with fewer sets for the first week. After 3 months, you find your weights again. |
| Lighter session | Saved, but it doesn't move your weights. |
| Shorter session | An exercise with all its sets done counts as usual. One with sets removed keeps its weight. |
| Swapped exercise | The new one has its own weight and history. The original keeps its own. |
| Equipment changed | The nearest lighter weight you can load. |
| Next step is too big a jump | More reps first, then the heavier weight at the bottom of the range. |
| Bodyweight exercise | More reps, then a harder version or added weight. An easier version if it's too hard. |
| Weight isn't practical, such as a plank | More reps or seconds, then one more set. |

The percentages and limits are starting points. They are settled when the programmes are written, and tested against made-up histories.

### The session

- Full screen, without the tabs.
- Log a planned set in one tap, felt as a small vibration, with undo.
- Last time's numbers, a rest timer that also alerts you with the phone locked, and a finish time that updates as you go.
- Warm-up sets, kept apart from working sets.
- Notes that stay with an exercise, such as the seat position.
- Swap an exercise, or leave it for later when a machine is busy.
- How to do each exercise, one tap away: see [Exercises](#exercises).
- Works with no signal, and an unfinished workout is still there after the app closes.
- A recap at the end: what improved, any records and what comes next.

### Exercises

- **Tap an exercise** to see its demonstration: RepDB's illustrations of the start and end positions. The owner chooses how they are shown after comparing versions on their iPhone: see [Design first](#design-first). Holds, such as the plank, have one picture.
- Open it full screen. If it moves, it's short, silent and looping, and you can pause it, replay it or slow it down.
- Under it: the muscles it trains, short steps, technique cues, common mistakes, alternatives, last time's numbers and your note.
- The rest timer keeps running and stays visible. Closing it takes you back to the same set.
- **Works offline from the first launch.** In 0.1 every exercise, with its text and pictures, is inside the app. They add about 1.8 MB: 1.7 MB of pictures and 0.1 MB of text, measured from the source files. We check it again in the first real build.
- From 0.2, when the library grows, your programme's demonstrations download by themselves and you can download others. If one is missing, the text shows instead.
- **One visual style** throughout, chosen by the owner: RepDB's free illustrations. Settings has the credit that its licence asks for, "Exercise data by RepDB (repdb.co)", with a link. The app never mixes pictures from different sources, and shows no adverts or outside video players.
- **Quality before quantity.** Each demonstration and its text are compared with a trusted source before they go in, and anything made with AI gets extra care.
- 0.1 has every exercise that its programmes and swaps need, about 46 by our first estimate.

**What each exercise holds:** a permanent ID of our own, name and other names, category, movement pattern, main and secondary muscles, equipment, level, type, how it's tracked (weight and reps, reps only, or time), steps, cues, common mistakes, alternatives, demonstration, small picture, a muscle picture where there is one, and its source and licence.

Exercises are separate from programmes. The same exercise in two programmes has one page, one history and one note.

### Fitting it to your day

| Time | What you do |
|---|---|
| 15 minutes | Essential exercises |
| 30 minutes | Main exercises |
| 45 minutes | Fewer accessory exercises |
| 60 minutes | The full session |
| 75 minutes or more | Optional extra work, when the programme allows it |

- **I need to leave early** does the same in the middle of a session: it keeps only the essential exercises you have left.
- **Fresh, sore or tired?** You can skip it. When you're sore or tired, the app suggests a lighter session, another session from your week, a shorter one, or another day. You decide. If you swap two sessions, the other one becomes your next.
- **Pain is not soreness.** If something hurts, the app doesn't offer a way to train through it. It suggests stopping, and seeing a professional if it lasts.

### Easy start, in our beginner programmes only

- Weeks 1 to 3 use fewer sets and lighter weights than you could manage, to limit soreness. If you want more, the app explains why it suggests waiting, and lets you.

### Missed sessions and scheduling

**A programme is a list of sessions in order, not a set of dates.** Your gym days say when you plan to do the next one. So there is always one next session, and never a pile of missed ones.

| What happens | What the app does |
|---|---|
| You miss one session | It stays your next session, and the later ones move back. |
| You miss several | The same: only the next one waits. The app never adds extra days to catch up. |
| It crosses into next week | It becomes next week's first session. That week still has its usual number. |
| You train on another day | You do the next session. If the following one would now fall the day after and works the same muscles, the app suggests moving it. |
| You do only part of a workout | See [What counts](#what-counts). |
| You take a planned break | From 0.2, you set the dates, and the programme waits. In 0.1, just stop: the comeback handles it. |

- Weeks run from Monday to Sunday. "Week 3 of 8" moves on when the programme has moved past that week's sessions, not when the calendar does.
- **Coming back** after two weeks or more, in any programme: "Good to see you again", an easier first week ready to start, and the choice to carry on as before. There are no questions and no guilt. Your history and records are all there.

### What counts

Showing up and moving on in the programme are two separate things.

| Your workout | Counts for your week | The programme |
|---|---|---|
| Full | Yes | Moves on |
| Shortened on purpose, before or during it | Yes | Moves on |
| Lighter | Yes | Moves on |
| Stopped partway, with the essential exercises finished | Yes | Moves on |
| Stopped partway, with essential exercises unfinished | Yes, once one working exercise is finished | You choose: repeat it next time, or carry on |
| Warm-up sets only, or no working exercise finished | No | Stays where it is |

- A working exercise is finished when all its working sets for that day are done. Warm-up sets don't count.
- If you don't choose straight away, the app asks when you open your next session.
- An exercise that was left out keeps its weight, and is never treated as a miss or added to a later session.

### Consistency

- Three weekly goals, such as minimum 2, target 3 and stretch 4.
- Reaching the minimum counts as a week you showed up, and the app celebrates it. Reaching the target is marked as well.
- The stretch goal appears only when the programme allows it and you aren't sore, tired or in an easy week.
- Shorter, lighter and part-done sessions count as set out in [What counts](#what-counts).
- The app counts **weeks you showed up**. A missed week never erases the earlier ones.

### Routine

- Choose your gym days and time, such as 6am. An optional reminder the evening before gives tomorrow's session and when to go to bed.

## Accounts

- **Guests** have every training feature. Their entries stay on the phone until they create an account, and then move into it with nothing lost.
- **One person, one account.** In Settings you can link both Apple and Google to it.
- **No accidental merging.** Accounts are never joined because their emails match. If you use Google and that email already has an account made with Apple, the app says so and asks you to continue with Apple, then link Google. Apple can hide your email, so the app can't always spot this. An account that opens empty asks whether you have used another sign-in before.
- **A guest who signs in to an account that already has training** is asked whether to add this phone's workouts to it. If they say no, both stay as they are.
- **Signing in is never needed to train.** If a sign-in expires, training carries on, and a quiet note asks you to sign in again so that syncing can continue.
- **Signing out** syncs first. If something can't sync, the app says what, and offers to wait or to export it. Anything unsynced, and what is kept only on this phone, stays there, hidden, until the same person signs in.
- **Changing accounts:** each account has its own separate storage on the phone, so one person never sees another's entries.
- **Deleting your account** asks for confirmation, removes everything from the server and disconnects Apple and Google. You choose whether to keep a guest copy on the phone.

## Your data

### Offline and sync

- Every change is saved on the phone first, then sent when there is a connection. Nothing waits for the network.
- Settings shows whether everything is synced, and when it last was.
- **No duplicates:** each workout and set gets its own ID on the phone, so sending it twice changes nothing.
- **Conflicts:** workouts from two phones are all kept. If the same set, note or setting was changed on both, the newest change wins. A deletion counts as a change. Your next weights are worked out from the combined history, so they can't conflict.
- **New phone or reinstall:** sign in, and your programme, history, records and settings come back.
- **Export and import** also work, for guests too. An import never creates duplicates.
- Entries that were never synced or exported can't be recovered if the phone is lost or the app is deleted. The app tells guests this plainly.

### What goes where

| Synced to your account | Only on your phone |
|---|---|
| Name, email and sign-in links | What you answered to "what has stopped you before?" |
| Programme, schedule, goals and settings | Fresh, sore or tired, sore muscles, and pain |
| Workouts: exercises, sets, weights, reps, "how did that feel?" and exercise notes | Body weight and waist |
| Weight steps, and gym profile in 0.2 | Apple Health and Garmin data |
| Dates of planned breaks, without the reason | Progress photos |
| Partner connection and what you chose to share, in 0.2 | Success measures |
| Food entries and targets, in 0.3 | |

- A lighter session is synced as "lighter", without saying why.
- What stays on the phone doesn't come back on a new phone by itself. The export file includes your entries, and photos only if you choose them.

### Privacy and security

- The server takes who you are from your sign-in, never from what the app claims, and every request reads and writes only that person's data. Tests try to read another account's data, and must fail.
- Sign-in credentials are in the iPhone's secure storage. Server keys are never inside the app.
- Server logs hold no training entries, notes or emails.
- No advertising and no tracking by others.

## Release 0.2

- **Private partner mode,** optional, for encouragement and never competition:
  - Invite one partner with a private link or code. It works once and expires. Both have to agree, and both need an account.
  - Each person chooses what to share, and everything starts off: weekly attendance, completed sessions, upcoming gym days, milestones, and workouts planned together.
  - Body weight, food, health information, photos and detailed performance are not shared.
  - Either person can disconnect at any time, and sharing stops at once.
- **The full exercise library:** search and filter 500 or more exercises by muscle, equipment and level, where quality allows.
- **Sore muscles:** tap where you're sore on a drawing of the body: chest, shoulders, back, arms, legs, glutes or core. The app suggests a session or exercises that leave them alone.
- **Full comeback:** its own experience, with an easier week based on how long you were away and what you did before.
- **Full gym profile:** your machines, and exercises you dislike, can't do or prefer. One gym at first, with room for more later.
- **Plate calculator:** which plates go on each side.
- **Weekly reflection,** optional: a short summary, then "How manageable was this week?" Too easy, just right or too much. The answer can suggest a change for next week.
- **Planned breaks:** holidays, busy weeks, illness and work travel pause or lighten the programme, and don't count against you.
- **Adaptive schedule:** when you keep moving a session, the app offers to change the day.
- **Strength & Muscle** and **Advanced Hypertrophy,** and **make your own programme,** or copy one and change it.
- **Progress in detail:** each lift over time, monthly attendance, a smoothed weight trend, waist, and optional photos.

## Release 0.3

- **Garmin, through Apple Health:** sleep, runs and weight, if you allow it. A short night or a hard run can lead to a suggestion, never to a change by itself. Missing or old data is ignored. Everything works without it.
- **Food:** a daily calorie and protein target, quick add, saved and recent meals with portions you can change, repeat a meal, copy a day, and weekly averages. You can hide all of it. Calories burned are never added back. It doesn't suggest very low targets.
- **Live Activities** for the current exercise and rest timer, and a **Home Screen widget.**
- **Morning alarm,** if iOS allows it. Otherwise, a notification.
- **Monthly review:** sessions, lifts, body weight, sessions you did while tired, and the times you came back.
- **Patterns,** found by simple rules on the phone: days you often miss, sessions that run long, a session that often leaves you sore, the time of day that works best, and an exercise you keep replacing. Each one comes with a suggestion you can decline.

## Navigation, settings and look

- **Today,** **Training** (programme, calendar, exercises and history), **Progress** (consistency and records, then strength, body and nutrition as they arrive), and **Food** from 0.3.
- **Settings,** behind the profile picture: account and linked sign-ins, sync status, gym days and reminder, weight steps, units, credits, downloaded demonstrations from 0.2, export and import, sign out, delete account, and your partner from 0.2.
- Calm and premium: beautiful type, subtle movement, little clutter. No aggressive bodybuilding style, and no heavy gamification.

### Design first

The look is designed and approved before we build the real screens. This is step 3 of our work, and it uses throwaway prototypes, not app code.

1. **Research** what makes good fitness and lifestyle apps feel premium: Hevy, Fitbod, Apple Fitness, Gentler Streak, Ladder and similar. We learn from them and copy none.
2. **Three genuinely different directions,** each with its own type, colour, spacing, navigation, icons, dark mode and movement.
3. **Seven screens in each:** onboarding and sign-in, Today, choosing a programme, an active workout, an exercise demonstration, the recap, and Progress.
4. **Interactive, with realistic content,** and opened on the owner's iPhone from a private link.
5. **Exercise demonstrations compared** on the same iPhone: start and end side by side, the two alternating, and a proper looping animation, using RepDB's public previews. Those previews are for judging only and never go into the app. Nothing is bought.
6. **The owner approves one direction.** Then the other screens follow it.

It should feel like a professionally designed iPhone app. No generic dashboards, no wall of cards, no needless gradients.

## How it's built

| Part | Choice |
|---|---|
| App | Expo and React Native, in TypeScript |
| On the phone | Expo SQLite for entries, Expo SecureStore for sign-in credentials |
| Server | One Cloudflare Worker with Hono |
| Database | One Cloudflare D1 database, with Drizzle |
| Sign-in | Better Auth, with Apple and Google |
| Exercises in 0.1 | Our own list, text and pictures, inside the app. The pictures aren't in the public repository: the build fetches a fixed version of them from RepDB. |
| Exercises later | The larger list in D1 and its pictures in Cloudflare R2, when the library grows or a real need appears. Not listed publicly. |
| Checks and deployment | GitHub Actions and Wrangler |

- Development and production each have their own Worker, database and keys.
- No Supabase or Firebase. No microservices, queues or Durable Objects unless a real need appears.
- History points to our own exercise IDs, so pictures, text or their source can change without touching anyone's workouts.
- No outside service is called during a workout.
- Training rules are separate from the screens and the server, and tested on their own.

## Does it work?

Measured on the phone only.

| Measure | Goal |
|---|---:|
| Still training after 8 weeks | Yes |
| Average sessions a week | At least 2 |
| Back after an unplanned missed session | Within 7 days |
| Logging a planned set | Under 2 seconds |
| From opening the app to starting | Under 15 seconds |
| Lost workout data | None |

## Left out

- Email and password sign-in
- Public profiles, social feeds, leaderboards and competition
- An AI coach or chat
- A food database, barcode scanner or recipes
- A direct Garmin connection, and watch apps
- Android, and running plans
- Payments. The app is free for its first users.

## Decisions made for you

Change any of them by number.

1. iPhone only, built with Expo, as TasteDiary was.
2. Accounts are optional. A guest loses only sync, restore and partner mode.
3. Accounts with the same email are never joined automatically.
4. When the same thing was changed on two phones, the newest change wins.
5. Body weight and waist stay on the phone, as health information. They come back on a new phone only from an export file.
6. "How did that feel?" is synced, because the next weights depend on it.
7. Food entries will sync in 0.3, unless you'd rather keep them on the phone.
8. Six programmes in total, four of them in 0.1. Full Body Foundations is now part of Build the Habit.
9. In 0.1, every exercise that its programmes and swaps need. In 0.2, 500 or more if quality allows. There is no upper limit.
10. Reaching the minimum counts as a week you showed up. One finished working exercise counts as showing up, but doesn't always move the programme on.
11. A simple comeback and the evening reminder are in 0.1. The alarm waits for 0.3.
12. Food waits for 0.3, although losing fat is part of the main case. Until then, another app can cover it.
13. Weeks start on Monday. Kilograms by default, with pounds as a choice. English only.
14. For adults of 18 and over.
15. We build it step by step here, without the software factory.
16. In 0.1 the exercises and pictures are inside the app, so R2 and the D1 exercise list wait for the larger library.
17. Exercise text starts from Kinetic's open guides, which we check and shorten. See [what we found](exercise-library/README.md).

## Technical questions

Each question belongs to the release that needs it, and holds up only the work that depends on it. When something doesn't work, we look at the alternatives and take the simplest one that does the job. We look at later ones early where that's useful, but Garmin, Live Activities and morning alarms never delay 0.1.

**Needed for 0.1, from documents and data (step 2):**

- The exact exercise list, once the programmes are written, with a picture for each
- The technique shown in each picture of that list
- GZCLP's rules in its author's own text, and any terms of use. We have read a respected summary, not the original.
- The ACSM guidelines from the paper itself, not only its summary

**Needed for 0.1, on a real iPhone with plain screens (step 5):**

- Signing in with Apple, and with Google
- Better Auth on a Cloudflare Worker with D1
- Moving a guest's entries into an account
- Saving a workout offline, closing the app and finding it again
- Syncing by itself when the connection returns, with no duplicates
- The same set changed on two phones
- One account unable to see another's data
- Restoring after deleting and reinstalling the app
- Deleting an account, including disconnecting Apple
- The real size of the app with the exercises inside
- Keeping sore, tired and pain answers out of iCloud backups. If that's hard, 0.1 doesn't save them.

**Needed for 0.2:**

- Downloading demonstrations from R2 and playing them offline
- Private partner links, and stopping the sharing at once
- What Apple allows for iCloud backups of body weight and photos

**Needed for 0.3:**

- Apple Health with Expo, and what the owner's Garmin really shares with it
- Live Activities and the widget with Expo
- Morning alarms with Expo

**Known so far, from the documentation:**

- Better Auth supports Apple and Google sign-in from Expo, linking them by choice, and turning automatic joining off.
- D1 can't hold a transaction open while the server's code runs. Better Auth recognises D1 and works without such transactions, and TasteDiary's live server already saves related changes as one batch. The proof still checks our own use of it.
- Better Auth doesn't disconnect Apple when an account is deleted. TasteDiary has code for it that we can reuse: the phone asks for a fresh Apple sign-in, and the server uses that code to disconnect the app. It needs an Apple signing key on the server.
- The iPhone can keep sign-in credentials after the app is deleted. On a fresh install, the app clears them and asks you to sign in, so that a reinstall never opens someone's account by surprise.
- Google sign-in, alarms and Live Activities need native code, so testing uses a development build, not Expo Go.

## What it needs from you

- **Apple's paid yearly membership,** for Sign in with Apple, TestFlight and tests on your iPhone. You have released TasteDiary this way, so it should already be in place.
- **A Google Cloud project,** for Google sign-in. I'll guide you through it in step 4.
- **Your Cloudflare account,** for the Worker and database.
- **Your iPhone** for the prototypes in step 3 and the tests in step 5, and a second iPhone for the two-phone tests. Your Garmin only for 0.3.
- **The second tester's Apple email,** later, for TestFlight. Enter it there yourself.
