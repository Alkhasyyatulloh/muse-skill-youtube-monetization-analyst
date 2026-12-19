# Muse Skill: YouTube Monetization Analyst

**Tier: High** — an honest-arithmetic skill for channels working toward the YouTube Partner Program. It separates eligible watch hours from vanity views, reads retention instead of guessing, doubles down on proven series, and states plainly whether the current pace reaches monetization or not.

## When to use it

- You run one or more channels (Shorts, long-form, or both) and want a monetization plan grounded in your actual numbers.
- Views look fine but eligible watch hours barely move, and you want to know why.
- A few videos outperform the rest and you need a series strategy, not random topics.
- Upload volume is high and you suspect effort is spread across formats that cannot pay.

## What it does

1. Computes the real gap: subscribers, eligible public watch hours (long-form) and/or eligible Shorts views, against current Partner Program thresholds, with the rolling window explained.
2. Projects pace honestly: at the last 28/90 days' rate, when (if ever) each threshold is reached.
3. Diagnoses retention: hook drop-off, mid-video sag, and end-screen behavior, per format.
4. Identifies proven series from your own data and recommends a schedule that feeds them.
5. Flags policy risks: reused content, made-for-kids mislabelling, and inauthentic engagement — before they cost eligibility.

## Install as a Muse skill

Copy this folder into your Muse skills directory, keeping the folder name:

```text
~/workspace/custom-skills/muse-skill-youtube-monetization-analyst/
  SKILL.md
  README.md
  examples.md
  LICENSE
```

Muse reads `SKILL.md` frontmatter (`name` + `description`) to decide when the skill activates. Text only — no scripts, no API keys, no account access. You bring the analytics numbers; the skill brings the analysis.

## Use

Share your channel numbers (subscribers, eligible watch hours, Shorts views, top videos with retention), then ask:

> Analyse my channel's path to monetization. Honest math, which series to push, and what to stop doing.

See `examples.md` for worked prompts and outputs.

## Guardrails

- No view bots, sub-for-sub, watch-time schemes, or any inauthentic engagement — ever, including "just to reach the threshold".
- Thresholds and policies are stated with a verify-on-YouTube-Help note, because they change.
- Projections are arithmetic on stated pace, not promises of monetization, views, or revenue.
- Content aimed at children is labelled made-for-kids correctly; CPM is never a reason to mislabel.

## License

MIT, copyright 2026 Alkhasyyatulloh. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
