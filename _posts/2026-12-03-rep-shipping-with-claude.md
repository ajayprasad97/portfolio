---
title: "Six Months of Rep: Real Users, Constant Shipping, and Building With Claude"
preview: "What 90+ people taught me about my own workout app, how a solo developer ships 1,600+ commits in eight months, and how I set up a codebase so Claude can do its best work."
cover: /assets/img/rep_cover.jpg
featured: false
tags:
  - React Native
  - Claude Code
  - AI-Assisted Development
  - Product
  - iOS
  - Android
links:
  - label: "Download on the App Store"
    url: "https://apps.apple.com/us/app/rep-the-workout-app/id6765540272"
  - label: "Get it on Google Play"
    url: "https://play.google.com/store/apps/details?id=com.reptheworkout.app"
---

When I wrote about [building Rep](/projects/rep-workout-app/), the app was fresh out of App Store review and I ended with "two months is enough time to build something real. It's not enough to build something finished." That turned out to be the most accurate sentence in the post.

Rep has now been live for about six months. It's on iOS and Android, more than 90 people use it, and it has gone from version 1.0 to 1.3. I'm still the only developer. Since the first commit in April the repo has picked up more than 1,600 commits, 75 merged pull requests, and almost 300 logged working sessions. The test suite grew from 555 tests in August to nearly 1,700 in November.

That pace comes from three things: real users telling me what's broken, a setup that keeps the app current without much ceremony, and a way of working with Claude that I've refined a lot over those months.

## 90 Users Is a Small Number That Teaches You a Lot

90+ users is not a growth story. It is enough people that the app stopped being a thing I used and became a thing other people depend on. That changes how you build.

**The bugs that matter are the ones you never hit yourself.** Some real reports from the last few months:

- "I worked out but it's not counting towards the challenge." The cause was a missing Firestore index, so challenge workouts were silently never counted.
- Logging one exercise, moving on to the next, and coming back removed the unlogged sets from the first one.
- Removing an exercise from a superset, deleting one, or reordering inside it just didn't work.
- A friend invited to a challenge showed up as "?" right after the invite.
- View History rounded weights to the nearest whole pound, so 42.5 showed as 43.
- Android Google sign-in failed for some people. That one is a lesson in itself: the gap had been noted in my session log back in August, and it sat there until a user ran into it.

None of these showed up in my own training. I train the way I built the app to be used, so I walk the happy path every day.

**People train differently than you do.** Rep originally assumed a fairly standard split. Real training histories didn't look like that. Some people run push/pull upper days, some keep squats and deadlifts together, some want leg press on its own day. The workout builder now keeps the shape of the days you actually train, holds your main lifts in place, rotates accessories, and offers a variation when a main lift stalls instead of quietly swapping it. Custom splits, templates, and A/B day labels went through many rounds of fixes because every user's week looks a little different.

<div class="post-shots">
  <img src="/assets/img/rep-workout-screen.webp" alt="Rep's workout screen showing a Pull day with Push, Pull, Legs and Upper day pills, a recovery card, and the day's exercises" loading="lazy" />
  <img src="/assets/img/rep-log-set.webp" alt="Rep's set logging screen for Bench Press, suggesting 10 reps at 135 lbs after 10 reps at 130 lbs last session" loading="lazy" />
</div>
<p class="post-shots-caption">The day's plan follows your split, and the logger tells you when it's time to add weight.</p>

**People bring their history with them.** Rep launched with Fitbod import. Hevy and Strong import followed within a few weeks of launch, along with a pile of exercise aliases found by testing a real Hevy export. Nobody wants a progression engine that starts from zero.

**Usage data and reports improve the library for everyone.** In-app "report incorrect exercise info" feeds an admin review queue. The 1,100+ exercise library has had naming passes, merged duplicates, and checks against real gym machine catalogues, and the [Top 10 Most Popular Exercises](https://repworkout.app/top.html) page on the Rep site is refreshed from real usage.

## What Shipped After Launch

The public [changelog](https://repworkout.app/changelog.html) only covers the first couple of releases, so here's a rough tour of what came after:

- **Training:** drop sets (logging, history, sharing, backup), supersets and circuits that survive an app restart, per-exercise rest times, a custom split builder, per-space plate inventories, plate-loaded bar suggestions that snap to weights you can actually load, a 90-day strength projection, and a deload on/off switch.
- **Social:** user profiles and people search, friend-workout notifications, inline comments, a faster feed, Groups with discoverable and official groups, group challenges, and pacts that now take up to four people.
- **Platform:** Siri App Intents and an Android home-screen widget, Google and Apple sign-in, restoring your history from the cloud onto a new phone, a redesigned sign-in flow, and a layout redesign for the foldable iPhone Duo.
- **Coming soon:** race training (a run plan built from your Health data that adapts to missed or short runs), trainer support where a coach can plan and follow a client's sessions, layouts for iPad and the Galaxy Fold, and Apple's Liquid Glass design.

<div class="post-shots trio">
  <img src="/assets/img/rep-drop-set.webp" alt="Rep's set logger with a drop set: set 1 at 135 lbs followed by drops 1a at 110 lbs and 1b at 90 lbs" loading="lazy" />
  <img src="/assets/img/rep-superset.webp" alt="Rep's workout screen with Face Pull and Hammer Curl grouped into Superset A" loading="lazy" />
  <img src="/assets/img/rep-social-feed.webp" alt="Rep's social feed showing friends' workouts with volume, duration, a PR badge, likes, and an inline comment preview" loading="lazy" />
</div>
<p class="post-shots-caption">Drop sets with suggested lighter weights, supersets on the workout screen, and the social feed with inline comments.</p>

The hard part of every one of these was the same as before launch: carrying a new concept through local storage, history, progression, personal records, sharing, sync, backup, and two platforms. Drop sets alone took several sessions across the logger, the history screen, the social feed, the share card, and CSV export.

<div class="post-shots wide">
  <img src="/assets/img/rep-duo-docked.webp" alt="Rep on the unfolded iPhone Duo: the set logger docked in one pane, the in-progress workout in the other, and the timer and tabs in a side strip" loading="lazy" />
</div>
<p class="post-shots-caption">On the unfolded iPhone Duo, the logger docks next to the workout instead of covering it.</p>

### Sneak Peek: Race Training (Coming Soon)

The next big feature is race training, for people who lift and also want to run a race. You tell Rep the race, the date, and a goal time. It reads your recent runs from Health (or you enter your longest run), tells you roughly where you'd finish today and how big a stretch your goal is, then fits runs around your lifting days and builds a week-by-week plan up to race day. As runs sync from your watch, it matches them to the plan and adjusts when you miss one or cut one short.

<div class="post-shots trio">
  <img src="/assets/img/rep-race-fitness.webp" alt="Race setup step 'Where you are now': longest run 14 km in 1:22, 25 km per week, an estimated half marathon today of about 2:06, and a 1:55 goal marked as a stretch" loading="lazy" />
  <img src="/assets/img/rep-race-week.webp" alt="Race setup step 'Your week': lifts on Monday, Wednesday and Friday, runs on Tuesday and Thursday, a long run on Saturday, rest on Sunday, with a tip to keep Friday light" loading="lazy" />
  <img src="/assets/img/rep-race-plan.webp" alt="Race plan preview for The Mass Half: 15 weeks, a 19 km longest run, a 1:55 goal, a weekly mileage chart, and week 1's three runs" loading="lazy" />
</div>
<p class="post-shots-caption">Coming soon: setting up a half marathon, fitting runs around lifting days, and the plan it builds.</p>

## Keeping It Up to Date

Shipping often only works if shipping is cheap and safe. A few things made that true for Rep:

**Over-the-air updates from CI.** Most JavaScript-only fixes go out as Expo OTA updates published by GitHub Actions, so a fix can reach users the same day without waiting for App Store review. The workflow checks the bundle before publishing and won't auto-publish after a dependency change.

**Backend deploys are automatic, and gated.** Cloud Functions and Firestore security rules deploy when they change on `main`, and the rules only deploy after a suite of rules tests passes against the Firebase emulator. That suite exists because a security audit in October found holes in the rules, and I wanted them to stay closed.

**Staying on current platforms.** Over the summer and fall the app moved from Expo SDK 54 to 58 and onto the latest React Native. Upgrades break things (a 1.3.0 iOS build crashed on launch because a native HealthKit dependency didn't install, which hotfix OTAs and 1.3.1 fixed), but falling behind breaks more.

**Regular cleanups.** Not every session adds a feature. Some were an over-engineering audit, a stale-branch audit that salvaged 5 real fixes and deleted 33 dead branches, and a naming pass across the exercise library.

## How I Actually Get the Most Out of Claude

Nearly all of Rep's development happens in Claude Code sessions. I hand it real tasks: "superset reorder is broken, here's what the user said," "add Strong import," "do a security review of the Firestore rules." Early on I even ran phases of work as parallel agents. What I've learned is that the quality of the results depends less on the prompt and more on how the repo is set up. Here's the setup.

**A `CLAUDE.md` that explains how the project works.** The root file covers the architecture, the database migration rules, the design system, navigation gotchas in Expo Router, and a numbered agent workflow. Folders like `app/`, `lib/`, and `data/` have their own scoped `CLAUDE.md` with details that only matter there. Every lesson I'd otherwise have to repeat goes in once.

**A session log as long-term memory.** `CHANGELOG.md` in the app repo isn't a release changelog. It's a lab notebook: every session appends what it did, what it tried that failed, what it couldn't verify, and what's still open. It's now over 10,000 lines, so the instructions tell Claude to grep it for the files and features it's about to touch (plus words like "fail" and "reverted") rather than read it whole. That's how a new session learns that a previous approach was already tried and why it didn't work.

**Hooks turn rules into guarantees.** A rule written in prose is a suggestion. A hook is a guarantee. Rep's `.claude/` hooks:

- install dependencies and git hooks when a cloud session starts,
- run the typecheck, tests, and (when the rules changed) the emulator rules tests before a session can stop,
- block `git push` to `main`, because pushing to `main` deploys to production,
- block hand-edits to the exercise library's version file, which only CI should change,
- block a couple of patterns that have caused bugs before,
- and warn when an edit hardcodes a color instead of using the theme.

**One definition of "passing."** `scripts/verify.mjs` is the single source of truth for checks. CI, the Stop hook, and the pre-push hook all call it. When Claude says a change is done, it has passed the same checks CI will run.

**Let it see the app.** The app runs in a web preview, and a Playwright script screenshots every route, including fake poses for the iPhone Duo's folded and unfolded screens. That lets Claude reproduce a bug before fixing it and check the layout afterwards. Several recent fixes started with "reproduced in the web preview" and a list of what was actually wrong, which was often more than the user report described.

**Be honest about what wasn't verified.** Some things can't be checked in a browser: a real screen reader, a hinge, a push notification tap. Sessions write "not run on a device" in the log and add the device check to a GitHub issue. Follow-ups that are real work always become issues, because the Android sign-in bug taught me that a line buried in a log is a line nobody reads.

**Small branches, real review.** Every change lands through a PR. Big features get split (race training shipped as stage 1, stage 2, then UX passes), and I read every diff. When several PRs pile up, I have Claude merge them into one release branch and write down every conflict and how it was resolved.

**Write specs before code for big things.** Profiles and people search, challenges, groups, and the voice assistant all started as a design doc or brainstorm in `docs/` before any code. Claude is good at writing these, and they're much easier to argue with than a 2,000-line diff.

**Stay the one who decides.** Claude is fast at the "how." The "what" and "why" are still mine: which report matters most, whether a feature fits the app, whether a weight suggestion feels right under a bar. I test anything that touches progression on my own training.

## Putting Claude in Users' Hands Too

One side project that came out of this: a free [AI Training Coach skill](https://repworkout.app/top.html#coach). You export your workout history from Rep as a CSV, add the skill to Claude, and get a coach-style read on plateaus, muscle imbalances, and gaps in your logging before it recommends any changes.

It fits the way Rep is built. Your training data lives on your phone, you can export it any time, and you decide what to do with it.

## What's Next

Race training and trainer support are coming soon, and the roadmap is still mostly driven by what users report. The loop that's worked for six months is simple: listen to users, ship small changes constantly, write down everything you learn where the next session will find it, and let Claude take on the work that would otherwise slow me down.

If you lift, give Rep a try. It's free on the [App Store](https://apps.apple.com/us/app/rep-the-workout-app/id6765540272) and [Google Play](https://play.google.com/store/apps/details?id=com.reptheworkout.app), and if something doesn't work the way you train, tell me. That's how most of the app got built.
