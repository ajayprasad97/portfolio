---
title: "What Six Months of Users Taught Me About Rep"
preview: "How feedback from real people changed what I built: triaging requests, finding the need behind them, and deciding what to do next."
cover: /assets/img/rep_cover.jpg
featured: false
tags:
  - Product
  - User Feedback
  - Prioritization
  - AI-Assisted Development
links:
  - label: "Download on the App Store"
    url: "https://apps.apple.com/us/app/rep-the-workout-app/id6765540272"
  - label: "Get it on Google Play"
    url: "https://play.google.com/store/apps/details?id=com.reptheworkout.app"
---

When I wrote about [the decisions behind Rep](/projects/rep-workout-app/), the app was new. It has now been live for about six months, about 90 people have signed up, and it has gone from version 1.0 to 1.3.

That's not a growth story. It's enough people that Rep stopped being a thing I used and became a thing other people depend on. This is what they taught me.

## I Was My Own Worst Tester

I train the way I built the app to be used, so I walk the happy path every day. Other people don't. Some things I only learned from them:

- "I worked out but it's not counting towards the challenge." Those workouts were silently never counted.
- Logging one exercise, moving to the next, and coming back removed the sets you hadn't logged yet.
- Weights in history were rounded, so 42.5 showed as 43.
- Google sign-in failed for some people on Android.

The last one stung. I had noted that gap back in August, and it sat in a log until someone hit it. **Now any follow-up that's real work becomes a tracked issue.** A known problem nobody is tracking is the same as an unknown one.

## The Request Isn't Always the Need

One Reddit thread gave me five pieces of feedback. Reading each one closely changed what I did about it:

| What they said | What was going on | What I did |
|---|---|---|
| There's no way to reorder exercises | There was. It was hidden behind a long press | Added a visible drag handle |
| I want a private account | They wanted to stay out of search | Asked first, then added one "hide from search" setting |
| Replacing an exercise only shows the same muscle group | The workaround lost its place in the workout | Showed everything, with the same muscle group first |
| Pull days are too focused on the upper back | Likely a problem in how exercises are chosen | Still open |
| Demo videos should look consistent | A content project across 1,100+ exercises | Still open |

The private account is my favorite. Built literally, it would have been a whole new permission system. One question turned it into a single switch.

## People Train Differently Than I Do

Rep assumed a fairly standard weekly split. Real histories didn't look like that: some people keep squats and deadlifts together, and some want leg press on its own day.

So instead of asking people to fit the plan, Rep now keeps the shape of the days you actually train. It holds your main lifts in place, rotates the smaller ones, and offers a variation when a main lift stalls rather than quietly swapping it.

<div class="post-shots">
  <img src="/assets/img/rep-workout-screen.webp" alt="Rep's workout screen showing a Pull day with Push, Pull, Legs and Upper day pills, a recovery card, and the day's exercises" loading="lazy" />
  <img src="/assets/img/rep-log-set.webp" alt="Rep's set logging screen for Bench Press, suggesting 10 reps at 135 lbs after 10 reps at 130 lbs last session" loading="lazy" />
</div>
<p class="post-shots-caption">The day's plan follows your split, and the logger tells you when it's time to add weight.</p>

## Switching Has to Be Easy

Nobody wants to start from zero, so importing history from other apps matters. Fitbod came first, and Hevy and Strong followed.

The Hevy import looked finished: it read all 323 workouts in a real export without dropping any. Then I checked the exercise names. Only 25 of 103 matched Rep's library, so roughly three quarters of the exercises would have landed as duplicates. After a fix for how Hevy writes names, 67 matched, and the rest go to review.

**"It works" and "it's useful" were two different tests.** I only found the second problem because I used real data.

## What I Chose to Build

<div class="post-shots trio">
  <img src="/assets/img/rep-drop-set.webp" alt="Rep's set logger with a drop set: set 1 at 135 lbs followed by drops 1a at 110 lbs and 1b at 90 lbs" loading="lazy" />
  <img src="/assets/img/rep-superset.webp" alt="Rep's workout screen with Face Pull and Hammer Curl grouped into Superset A" loading="lazy" />
  <img src="/assets/img/rep-social-feed.webp" alt="Rep's social feed showing friends' workouts with volume, duration, a PR badge, likes, and an inline comment preview" loading="lazy" />
</div>
<p class="post-shots-caption">Drop sets with suggested lighter weights, supersets on the workout screen, and the social feed with inline comments.</p>

Most of what shipped falls into three groups:

- **Log what you really did:** drop sets, supersets, rest times, and custom splits.
- **Train with other people:** profiles, groups, and group challenges.
- **Trust it with your history:** imports, restoring to a new phone, and backup.

Groups came from watching a small annoyance. Every challenge meant picking the same friends again, because the app had no idea who you train with. I made groups their own place instead of mixing them into the friends feed, and capped them at 30 people with one admin. Shared admin can wait until a group needs it.

I also redesigned the layout for the foldable iPhone Duo, so the logger sits next to your workout instead of covering it.

<div class="post-shots wide">
  <img src="/assets/img/rep-duo-docked.webp" alt="Rep on the unfolded iPhone Duo: the set logger docked in one pane, the in-progress workout in the other, and the timer and tabs in a side strip" loading="lazy" />
</div>
<p class="post-shots-caption">On the unfolded iPhone Duo, the logger docks next to the workout instead of covering it.</p>

## Test Small Before Building Big

**Trainer support.** A trainer wants to use Rep with clients. Rather than turn on trainer tools for everyone, I planned a pilot with one trainer and two clients, visible only to accounts I approve. Live tracking, the most expensive idea, only gets built if the pilot asks for it.

**Race training.** For people who lift and also want to run a race. You give Rep the race, date, and goal time, and it fits runs around your lifting days. I started with one distance, the half marathon, and left GPS tracking out because your watch already does that. One rule guided the design: show nothing we can't back up. If there's no running data, Rep asks instead of guessing.

<div class="post-shots trio">
  <img src="/assets/img/rep-race-fitness.webp" alt="Race setup step 'Where you are now': longest run 14 km in 1:22, 25 km per week, an estimated half marathon today of about 2:06, and a 1:55 goal marked as a stretch" loading="lazy" />
  <img src="/assets/img/rep-race-week.webp" alt="Race setup step 'Your week': lifts on Monday, Wednesday and Friday, runs on Tuesday and Thursday, a long run on Saturday, rest on Sunday, with a tip to keep Friday light" loading="lazy" />
  <img src="/assets/img/rep-race-plan.webp" alt="Race plan preview for The Mass Half: 15 weeks, a 19 km longest run, a 1:55 goal, a weekly mileage chart, and week 1's three runs" loading="lazy" />
</div>
<p class="post-shots-caption">Coming soon: setting up a half marathon, fitting runs around lifting days, and the plan it builds.</p>

## Working With AI

I build Rep with Claude Code, and it changed my job more than my speed. When building gets cheaper, deciding what's worth building matters more.

- **Specs come first.** Big features start as a short document with the problem, options, and what's out of scope. It's much easier to argue with a page than with a 2,000-line change.
- **Decisions get written down.** A running log records what was tried, what failed, and what's still open, so the same mistake isn't made twice.
- **Quality is a gate, not a hope.** Checks run automatically before anything ships. Most small fixes can then reach people the same day.
- **The "what" and "why" stay with me.** Which report matters most, whether a feature fits, and whether a suggested weight feels right under a bar are still my call.

## What I'd Do Differently

- **Measure the first workout from day one.** I counted sign-ups and shipped features. The better question is whether someone who signs up ever finishes a workout. I only recently started tracking each step along the way.
- **Talk to people who left.** Almost all my feedback comes from people who stayed. The ones who tried Rep once and stopped know something I don't.
- **Ship fewer things.** A long list of features isn't the same as a better product.

## What's Next

My focus is the path from signing up to finishing a first workout, then the trainer pilot and race training.

If you lift, give Rep a try on the [App Store](https://apps.apple.com/us/app/rep-the-workout-app/id6765540272) or [Google Play](https://play.google.com/store/apps/details?id=com.reptheworkout.app). If something doesn't work the way you train, tell me. That's how most of the app got built.
