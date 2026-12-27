---
title: "Rep: Finding the Gap Between a Workout Log and a Personal Trainer"
preview: "A personal project to learn product management by doing it: choosing a problem, making tradeoffs, and shipping a workout app to iOS and Android."
cover: /assets/img/rep_cover.jpg
featured: true
tags:
  - Product
  - Strategy
  - Prioritization
  - Mobile
links:
  - label: "Download on the App Store"
    url: "https://apps.apple.com/us/app/rep-the-workout-app/id6765540272"
  - label: "Get it on Google Play"
    url: "https://play.google.com/store/apps/details?id=com.reptheworkout.app"
---

Rep is a personal project I build in my own time. I wanted to learn product management by doing the whole job: pick a problem, decide what to build, ship it, and live with the consequences.

**My role:** everything, from product decisions and design to code and support. **Timeline:** two months from first commit to App Store approval, with Google Play after that. **Today:** a free app on iOS and Android.

## The Problem

Most workout apps sit at one of two ends. Simple ones are logs: you enter weight and reps, and they store it. Complex ones are personal trainer platforms that can cost $30 a month and assume you want to be told exactly what to do.

I kept wanting something in the middle: an app that understands how training works, adapts to what I actually did, and doesn't need a subscription to be useful.

## Who It's For

Rep is for people who already lift and want to stop guessing. They come to the gym with three questions:

1. What should I do today?
2. How much should I lift?
3. Am I making progress, or do I need to back off?

A log only answers the third one, and only if you do the analysis yourself. Those questions became my filter for the core product.

## The Core Loop

You tell Rep your goal, how many days you train, your experience, and what equipment you have. It plans the workout, you log your sets, and what you log shapes the next suggestion. When you've consistently hit the top of your rep range, it adds weight. After several hard weeks, it suggests a lighter one.

Everything else in the app is there to support that loop. If the suggestions are bad, no other feature matters.

## Decisions That Shaped the Product

### Equipment belongs to a place, not a person

**The first version** stored one equipment setting per user. That broke down quickly: a home gym, a hotel room, and a commercial gym have different constraints, and the same person can use all three.

**The decision:** let people create named spaces, each with its own equipment and weights. Workouts only use what's in the room, and suggestions stick to weights you can actually load.

**The tradeoff:** more to set up, and a rebuild of something that already worked. I left syncing spaces across devices and stats per space out of the first version, because neither was needed to test the idea.

### Your training data works offline

**The options** were to keep everything in the cloud or keep training data on the phone.

**The decision:** workout history lives on the device. Logging has to work in a basement gym with no signal, and you shouldn't need a subscription to see your own data. The cloud handles what needs more than one person or device, like the social feed.

**The tradeoff:** every change to how data is stored has to be migrated carefully on every phone.

### Challenges reward showing up, not lifting the most

Most fitness challenges ask who can do the most. That rewards overtraining and junk sets, and it's the opposite of what Rep tells you to do. So I wrote one rule before designing anything: **a challenge that makes someone skip their recovery week is a bug, not a feature.**

That rule made the hard calls easier:

| Idea | Decision | Why |
|---|---|---|
| Consistency, streaks, and pacts with a friend | Built | Fair at any experience level, and planned light weeks still count |
| Exercise duels | Built, with limits | Fun, but only for a few chosen lifts over a short window, adjusted for bodyweight |
| "Most weight lifted" leaderboards | Rejected | Unfair across body sizes, and easy to game with junk sets |
| Public leaderboards | Rejected | Strangers and self-reported data don't mix |
| "Work out every day for 30 days" | Rejected | It punishes rest |

### Fix the exercise library without an app update

Rep started from an open-source exercise list, but the details were often missing. If an exercise is filed under the wrong muscle, the whole plan built on it is wrong.

**The decision:** treat the library of 1,100+ exercises as its own product. It has its own versions and updates separately from the app, so I can correct a mistake without waiting for app review. Exercises people submit go through a review queue first.

**The tradeoff:** it felt like overkill before launch. The first time I had to fix a popular exercise, it wasn't.

## What I Got Wrong

- **I underinvested in the store listing.** It's the first thing a potential user sees, and I rushed it because building features was more fun.
- **I started on screens before the concepts were settled.** Workouts, sets, and progress touch every part of the app. Changing my mind about them later was expensive.
- **I underestimated the cost of a feature.** Drop sets looked like a small addition to one screen. They also had to work in history, records, sharing, backup, and the next suggestion. Now I ask where a feature will show up before I ask how long it takes to build.

## What I Learned About Product

**A clear principle beats a long debate.** "Never punish rest" settled more questions about challenges than any feature list could.

**Saying no needs a reason you can write down.** Listing what I rejected, and why, kept me from arguing with myself about it again a month later.

**Launch is when the learning starts.** Two months was enough to build something real, but not something finished. What happened once other people were using it is in [What Six Months of Users Taught Me](/projects/rep-shipping-with-claude/).

## Under the Hood

For the technically curious: Rep is one React Native and Expo codebase for both platforms, with SQLite on the device and Firebase for accounts and social features. Sleep, heart rate, and activity data come from Apple Health and Health Connect, and that raw data stays on the phone.
