# Examples

## Example 1: Shorts-heavy channel, honest math

**Prompt**

> Channel: 1,890 subscribers, eligible watch hours 0, eligible Shorts
> views 456 in 90 days, posting 6 Shorts a day. When do I monetize?

**Output (abridged)**

```text
Subscribers: 1,890/1,000 done | Watch hours: 0/4,000 | Shorts: 456/10,000,000
Pace: ~5 eligible Shorts views/day -> projected arrival: never at
this pace; the 90-day window expires views as fast as they arrive.
Needed rate for the Shorts path: ~111,000 views/day. For the hours
path: ~11 eligible hours/day over a year.
Diagnosis: distribution, not volume. Six uploads a day at this
retention produce almost no eligible anything; more of the same
cannot close a 20,000x gap.
Next: test one long-form video a day for two weeks to open the
hours path, keep only the two best-retention Shorts series, and
re-measure. Thresholds per YouTube Help; verify current values.
```

## Example 2: Proven series found in the data

**Prompt**

> Top videos are all from two series: "Can We Cook" (median 4.2k
> views, 71% retention) and "Knife Rivals" (median 3.8k, 68%).
> Everything else medians under 300. What schedule?

**Output (abridged)**

> Both series are proven (3+ episodes above channel median, retention strong). Schedule: alternate them daily as fixed slots, two experiments per week maximum with a 3-episode kill rule, stop the sub-300 formats. At current medians this roughly triples monthly eligible views versus spreading uploads evenly — still a projection, recheck after 28 days.

## Example 3: Retention cliff

**Prompt**

> Long-form videos average 38% retention with a cliff at 0:45 every time.

**Output (abridged)**

> A cliff at the same timestamp across videos points at structure, not topic: something at 0:45 (long intro, logo sting, recap) tells viewers the payoff is far away. Move the strongest moment before 0:30, cut the segment at the cliff, and compare retention on the next three uploads against the 38% baseline before changing anything else.
