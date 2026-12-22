# Check your PostHog sync and build an audience

Before you use an event to exclude people, check that both the signup and the follow-up action have arrived. If the second event is missing, everyone who signed up can look like they need help.

## Check for data in Sortment

1. During setup, select **See what's copying** if it's available. After onboarding, open **Settings → Data Connection → PostHog data**. Confirm the PostHog project name and region.
2. Look at **Rows** and **Last refresh** for **People** and **Events**. **Not copied yet** means the table has no confirmed copy. **Not copied** can be expected for optional tables you left off.
3. For a project with recent activity, check for rows and a recent refresh on both selected tables. Confirm that the available history covers your whole audience window. If you see **Older events** still in progress, avoid using incomplete periods.
4. Check again after a new known event in PostHog. Look for a later refresh and verify that the event appears for the expected person. [Troubleshoot a stalled copy](sync-faq.md) if it doesn't arrive.

<figure><img src="../../.gitbook/assets/posthog-status.png" alt="People and Events marked Not copied yet under Rows and Last refresh, with Sessions and Cohorts unselected"><figcaption><p>Example before the first copy. Checked boxes tell you what was selected. The two columns on the right tell you what arrived.</p></figcaption></figure>

## Preview recent signups who haven't created a project

Use the [two events selected during setup](choose-tables.md). Replace the example names with the exact names in your PostHog project.

1. Open **Audiences** and start [creating an audience](../../engage/audiences/creating-audience.md). Use the visual builder's [event filters](../../engage/audiences/audience-filters.md).
2. Include people who performed **Signed up** at least once in the last seven days.
3. Add an **AND** condition for people who performed **Project created** zero times in the same seven days. Use the **not performed** condition if your builder lists actions by whether they happened. This rule counts people, even if they signed up twice.
4. Select **Preview data** and compare the results with known examples in PostHog. Use the same date boundaries and time zone in both tools.

| Recent activity | Should this person appear? |
| --- | --- |
| Signed up yesterday and hasn't created a project | Yes |
| Signed up yesterday and created a project today | No |
| Signed up ten days ago and did nothing this week | No |

Prefer to start with [Sortment AI](../../engage/audiences/create-audience-with-ai.md)? Try this prompt and check both filters in the builder.

> Show me people who did “Signed up” at least once in the last seven days AND did “Project created” zero times in those same seven days. Use PostHog events. I only want to preview the audience.

If the preview matches, name the audience **New signups without a project · 7 days**. Review [audience scheduling](../../engage/audiences/sync-schedule.md) separately. Before sending anything, check email reachability, opt-outs, channel permissions and whether the data is current enough for the message.
