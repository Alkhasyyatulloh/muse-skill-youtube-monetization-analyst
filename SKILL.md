---
name: muse-skill-youtube-monetization-analyst
description: Analyse a YouTube channel's path to Partner Program monetization with honest eligible watch-hour and Shorts-view math, retention diagnosis, proven-series strategy, and pace projections. Use for channel reviews and monetization planning.
---

# YouTube Monetization Analyst

## Purpose

Most small channels do not have a views problem; they have an eligible-hours problem, a retention problem, or a focus problem. This skill finds which one, with arithmetic the creator can audit, and turns the answer into a schedule.

## When this skill activates

- The user asks how far a channel is from monetization or when it will get there.
- Channel analytics are shared for review (subscribers, watch hours, Shorts views, retention).
- The user must choose between Shorts volume, long-form, or a mix.
- A series is outperforming and the user wants to build around it.

## Inputs to collect

Per channel: subscribers; eligible public watch hours in the last 365 days; eligible Shorts views in the last 90 days; upload cadence by format; top 10 videos by views with average view duration and, if available, retention curve notes; traffic sources; audience geography/language if CPM targeting matters. Mark every missing input as unknown rather than estimating silently.

## Reference thresholds (verify before relying)

As widely published by YouTube Help (check current values there; they change and vary by feature tier): the Partner Program ad-revenue tier has required 1,000 subscribers plus either 4,000 eligible public watch hours in 12 months or 10 million eligible Shorts views in 90 days; an earlier fan-funding tier has used 500 subscribers plus 3,000 watch hours or 3 million Shorts views. Always restate which tier and threshold set the analysis uses, and remind the user to confirm on YouTube Help. Eligible hours exclude Shorts watch time, private/unlisted videos, and deleted content; eligible Shorts views are counted in the Shorts feed window only.

## Workflow

### 1. Gap analysis

For each path (long-form hours, Shorts views) and subscribers: current, required, gap, and % complete. Present both paths; many channels are closer on the path they are not pushing.

### 2. Pace projection

Compute the recent rate (last 28 days, and 90 days if available) of eligible hours or Shorts views per day. Project days-to-threshold at that rate, accounting for the rolling window: hours older than 365 days expire, Shorts views older than 90 days expire, so a flat pace can mean never arriving. State the required daily rate to arrive in 90/180 days versus the actual rate. If the projection is "never at this pace", say exactly that, with the multiplier needed.

### 3. Retention diagnosis

Per format, read the retention shape:
- Sharp drop in first 3-5 seconds (Shorts) or 30 seconds (long-form): hook/promise mismatch — title/thumbnail promise vs opening delivery.
- Steady mid sag: pacing, repetition, no open loops or pattern interrupts.
- Cliff at a specific timestamp: a segment viewers skip; find what happens there.
- Strong retention but low views: packaging/discovery problem, not content problem.
Compare average view duration against video length as a percentage; compare each video against the channel median, not against viral outliers.

### 4. Proven-series strategy

Rank series/formats by median views and retention, not by single best video. A series is "proven" when at least 3 episodes beat the channel median. Recommend: fixed slots for proven series, a capped number of experiments per week, and explicit stop-list formats. New ideas enter as experiments with a kill criterion (for example: below median after 3 episodes, stop).

### 5. Format allocation

Translate the gap math into a weekly schedule: how many long-form vs Shorts, expected eligible hours/views per upload at current medians, and what that yields per month. Respect realistic production capacity and platform upload limits; a schedule that cannot be sustained is reported as such.

### 6. Policy and eligibility check

Flag risks that can void the whole path: reused or mass-produced content without meaningful transformation, mislabelled made-for-kids status, inauthentic engagement, copyrighted material without rights. Recommend fixes before scale, not after a rejection.

## Output format

```text
Channel analysis — <channel> — <date>
Subscribers: <now>/<required> | Watch hours (365d): <now>/<required> | Shorts views (90d): <now>/<required>
Pace: <rate/day> -> projected arrival: <date or "never at this pace">; needed rate: <x/day>
Diagnosis: <main bottleneck in one sentence, with evidence>
Proven series: <series, median views, retention> | Stop: <formats>
Weekly schedule: <long-form xN, Shorts xN, experiments xN> -> expected <hours/views per month>
Risks: <policy flags or "none spotted">
Next 3 actions: <numbered, concrete>
Note: thresholds per YouTube Help as of <date>; verify before relying.
```

## Guardrails

- Never recommend bots, sub-for-sub, watch-time exchanges, purchased views, or any inauthentic engagement.
- Never advise mislabelling made-for-kids content or disguising reused content to pass review.
- Projections are pace arithmetic, not guarantees of monetization, views, CPM, or revenue.
- Distinguish eligible metrics from total views/hours every time; vanity totals are labelled as such.
- If analytics are screenshots or partial, state what could not be verified.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
