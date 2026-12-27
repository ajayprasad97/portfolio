---
title: "Scattergories: A Party Game My Friends Would Actually Use"
preview: "Scoping a multiplayer game around one goal, getting a group playing with no friction, and what a single playtest taught me that weeks of solo testing didn't."
cover: /assets/img/scattergories.png
featured: true
tags:
  - Product
  - Playtesting
  - MVP
  - Game Design
links:
  - label: "Play the Game"
    url: "https://scattergories.ajayprasad.com"
  - label: "GitHub"
    url: "https://github.com/ajayprasad97"
---

I wanted to play Scattergories with friends over a group call. We tried a shared Google Doc, a free online version covered in ads, and passing a phone around. None of it felt right, so I built one.

## The Problem

The game itself is simple. Getting a group into it isn't. Every extra step, like an account, an install, or a page of ads, is a chance for someone to drop off while everyone else waits.

So the goal wasn't "build Scattergories." It was **get a group of friends from a link to a first round with as little friction as possible.**

## What Made the Cut

| In the first version | Left for later |
|---|---|
| Join with a code, no account | All-time leaderboard |
| Same letter and categories for everyone, with a timer | Custom categories |
| Answers save as you type | Sound effects |
| Duplicates flagged, players vote on the rest | AI judge for borderline answers |
| Scores across rounds | |

Everything on the left is needed to play a full game together. Everything on the right makes a good game better, but nobody needs it to play.

## Decisions Worth Explaining

**No submit button.** Answers save as you type, and the timer locks everything. A submit button gives people a way to lose their answers in the last second.

**Players judge the answers.** The app flags exact duplicates, but people vote on everything else. Arguing over whether an answer counts is half the fun, so I didn't want to automate it away.

**Dropping out isn't leaving.** At first, losing your connection removed you from the game. On phones that happens all the time. Now the game holds your place, and you come back with your answers and score.

**Rules have to work for the smallest group.** My first voting rule needed a majority of all players. With two players that's two votes, but you can't vote on your own answer, so nothing could ever be rejected. Counting only the people allowed to vote fixed it for every group size.

## What the Playtest Showed

After a few weeks of building, I got a group together for three rounds. We found two bugs in the first round that I had never hit alone:

- Fast typing could lose answers, because autosave was waiting too long.
- The review screen showed the wrong round number.

I fixed both that night. The playtest also confirmed the parts I was unsure about: the two-minute timer created real pressure, and voting held up. Watching two people both write "Avocado" and both get wiped out never stops being funny.

## What I Learned

**Put it in front of people sooner.** One session with friends found more than weeks of testing by myself. I should have done it as soon as a single round worked.

**Cut anything that doesn't serve the goal.** "Link to first round" made it easy to say no to good ideas.

**Edge cases are product decisions.** What happens when someone disconnects, or when only two people show up, isn't a technical detail. It decides whether the game is fun.

## What I'd Try Next

Custom categories and sound effects are the easiest additions. I'm most curious about the AI judge, and also most careful with it: if it ends the arguments, it might take the fun with it. I'd test it as a tiebreaker first.

## Under the Hood

It runs on Node.js, Socket.io, and Supabase, all on free hosting. I built it with Claude as a coding partner, which let me spend more of my time on the rules and the player experience. The hardest bug was two updates arriving in an unpredictable order, and the fix was to send them as one.
