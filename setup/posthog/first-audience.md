# Check PostHog data before building an audience

Check that the events you need have arrived before using PostHog data to include or exclude people. If a follow-up event is missing, someone who completed it can still appear in an audience for people who have not.

## Before you start

[Connect PostHog and choose what to bring in](../posthog.md). For the example below, include both **Signed up** and **Project created** before starting the copy. Replace these fictional names with the exact event names in your project.

Selections are fixed once copying starts. If an event was left out, follow the [PostHog setup guide](../posthog.md#choose-what-to-bring-in) to choose again. Changing an audience filter does not fetch an event that was never copied.

## Check the copy

1. Open PostHog from **Settings → Data connection**. If you see **External sources**, choose **Manage** beside PostHog; otherwise use the **PostHog data** block. Confirm the project and region. If it is not connected yet, follow [Connect PostHog](../posthog.md#connect-posthog) first.
2. Check **Rows** and **Last refresh** for **People** and **Events**. **Not copied yet** means there is no confirmed copy shown for that table. **Not copied** is expected for an optional table you did not select.
3. Check that the available history covers the dates you will use in the audience. The [first copy and background history](../posthog.md#how-the-copy-works) arrive in stages.
4. Compare a known person's recent activity with the events available in Sortment. Include an example of someone who completed the follow-up action, so you can check the exclusion.

A connected status or a selected checkbox does not confirm that every expected event is available. The row count describes the table; it is not an audience size. One person can generate many event rows.

## Preview signups who have not created a project

This example finds people who signed up in the last seven days and did not create a project in those same seven days.

1. Start [creating an audience](../../engage/audiences/creating-audience.md) in the visual builder.
2. Add an [event filter](../../engage/audiences/audience-filters.md#events) for people who **performed** **Signed up** in the last seven days.
3. Add an **AND** event filter for **Project created**, using the **not performed** operator and the same seven-day window.
4. Select **Preview data** and compare known examples using the same time window and time zone.

| Recent activity | Expected in this audience |
| --- | --- |
| Signed up yesterday and has not created a project | Yes |
| Signed up yesterday and created a project today | No |
| Signed up ten days ago and did nothing this week | No |

The second rule checks only the chosen seven-day window. It does not mean the person has never created a project.

If the preview matches your intended definition, name the audience **New signups without a project · 7 days**. Review [audience scheduling](../../engage/audiences/sync-schedule.md) separately. Refreshing an audience recalculates membership from available data; it does not start a missing PostHog copy.

## If results look wrong

* **Too many people appear:** Check that the follow-up event was selected, has arrived and uses the same date window as the signup event.
* **An event is missing:** Check the exact event name and selected PostHog project, then inspect the latest copy status. Use the [PostHog troubleshooting table](../posthog.md#troubleshooting) for connection or copy errors.
* **Counts differ:** Compare people with people, rather than comparing audience members with event occurrences. Check filters, time zone and refresh time.
* **A person appears but cannot receive email:** Audience membership and email reachability are separate checks. Review the contact-property mapping and opt-outs before using the audience in a campaign.

