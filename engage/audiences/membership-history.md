# Understand audience membership history

Use **Audience membership** to see how a tracked audience changes over time. It compares saved snapshots of the audience, so you can distinguish its size from the number of people added or dropped between tracking runs.

You need an audience that already has membership tracking configured. This guide explains how to read its history.

## Open the history

1. Open **Analyze → Audience membership**.
2. Select an audience under **Tracked** or **Paused**.
3. Choose **Last 7 Days**, **Last 30 Days**, **All time**, or a **Custom** date range.
4. Use **Granularity** to group the charts by day, week, month, or year.

<figure><img src="../../.gitbook/assets/audience-membership-granularity.jpg" alt="Audience membership granularity menu with Daily, Weekly, Monthly and Yearly options"><figcaption><p>Granularity changes how existing snapshots are grouped in the charts.</p></figcaption></figure>

Changing the date range or granularity changes the view. It does not change the tracking schedule or create a new snapshot.

## Read the counts

| Measure | What it means |
| --- | --- |
| **Audience size / Total members** | The size of the latest tracked snapshot within the selected date range. |
| **Members added** | The sum of additions recorded within that range. |
| **Members dropped** | The sum of removals recorded within that range. |
| **Net change** in the table | Additions minus removals for that snapshot comparison. |

A person is added when their identifier appears in the new snapshot but not in the previous tracked snapshot. They are dropped when their identifier was in the previous snapshot but is absent from the new one.

The first tracked snapshot establishes the audience's size. Its added and dropped counts are zero because there is no earlier tracked snapshot to compare against. Zero additions on that first run do not mean the audience is empty.

Additions and removals are changes between snapshots, not necessarily distinct people across the entire date range. Someone who leaves and later rejoins can contribute to both totals.

## Compare charts with the table

The **Growth** chart averages the snapshot sizes in each granularity period. **Audience in/out** sums the additions and removals in each period.

For example, if a week contains snapshots of 100 and 120 members, its average size is 110. The latest snapshot is 120. Both are valid: the chart describes the period, while the size summary uses the latest snapshot in the selected range.

The table keeps individual snapshot rows, even when you choose weekly or monthly granularity. Several tracking runs on the same day can therefore produce rows with the same displayed date.

## Tracking schedule and chart granularity

The tracking schedule controls when Sortment takes snapshots. Granularity controls how the charts group snapshots that already exist. Choosing daily granularity does not make tracking run daily.

The schedule dialog shows the repeat frequency, time and timezone. Read the timezone beside the time when checking when a snapshot is expected; it may differ from your own timezone.

<figure><img src="../../.gitbook/assets/audience-membership-schedule.jpg" alt="Set tracking schedule dialog showing a daily time and its timezone"><figcaption><p>A daily tracking schedule. The timezone shown beside the time applies to this schedule.</p></figcaption></figure>

## If the history looks empty or unexpected

- **“Tracking starts soon” appears for an audience with older history:** select **All time** first. This message can also appear when the selected date range contains no snapshots. It does not by itself prove that tracking has never run.
- **The audience is listed under Paused:** existing history remains available. Changing the date range or granularity does not resume tracking.
- **The chart and size summary differ:** check the selected period. The chart averages sizes within each period; the summary uses the latest snapshot in the range.
- **The counts differ from another report:** compare the audience definition and time range. Membership changes are not message deliveries, journey completions or conversions.

A person can enter and leave between snapshots without appearing as a change in the next comparison. Use [Audience Insights](audience-insights.md) to examine audience breakdown and overlap, and check the relevant campaign or journey results for delivery and outcome questions.
