# Audience Insights

Use Audience Insights to check who matches an audience, explore their properties and compare them with other audiences before preparing a campaign.

## Load and refresh insights

1. Open the audience builder and select **Insights**.
2. Select **Load Insights** to calculate the results for the current audience definition.
3. After changing audience filters, select **Refresh Now** when prompted. You can also use the refresh control at the top of the panel.

To refresh one breakdown chart, open its three-dot menu and select **Reload chart**. This reloads that chart; use the panel refresh when you want to refresh the audience count, reachability and selected insight blocks together.

Reloading insights requests results for your current definition. It does not change the audience's saved run schedule or guarantee that upstream source data has just refreshed. See [Managing Audiences](managing-audiences.md) for run status and [Sync Schedule](sync-schedule.md) for scheduled audience updates.

## Understand breakdown charts

A breakdown groups audience members by a selected property. **Top N** shows its most frequent values; **Last N** shows its least frequent values. N controls how many values appear, rather than limiting the audience to N people. The input accepts values from 5 to 10.

For example, **Top 5** for country shows five country values and their user counts. Other countries can still be part of the audience. A chart is a view of the audience, not a change to its filters.

Counts use distinct user identifiers within each value. If a user has several values in a related table, they can appear in more than one group, so adding the bars is not always the same as counting unique audience members.

## Compare audience overlap

Open **Overlap**, select **Add audience** and choose a saved audience. You can compare up to five saved audiences.

Each comparison shows the count of users in both audiences. The percentage uses the audience you are currently inspecting as its denominator:

`overlap percentage = users in both audiences ÷ users in the current audience × 100`

For example, if the current audience has 1,000 users and 200 also belong to the comparison audience, the overlap is 20%. Opening the other audience and reversing the comparison can show a different percentage because its total may differ.

The comparison card also displays the saved audience's total. That total and the calculated overlap serve different purposes; check the audience's run status and refresh the insights if the numbers are unexpected.

An overlap comparison does not add or remove people. To include or exclude an audience in your targeting, change the [audience filters](audience-filters.md).

## Why is channel reachability lower than audience membership?

Membership means a person matches the audience definition. **Channel Reachability** estimates which members can be reached through a configured channel. A missing contact value, a channel opt-out or a recorded email bounce can reduce this figure.

If the panel says **No contact fields setup for this workspace**, review [Contact Fields](../../settings/subscription-groups-and-contact-fields.md).

Reachability is not a delivery guarantee or the final recipient count for a specific campaign. That campaign's subscription group, delivery controls and provider behavior still matter. Review [Building a Campaign](../campaigns/building-a-campaign.md) before sending.

## Do SQL and visual audiences use different counts?

Visual audiences use the current filter definition. SQL audiences use the query and the column selected as the user identifier. Insights then relate those identifiers to your configured user data.

If two audiences are meant to represent the same people but differ, check their filters, SQL conditions, user identifier mapping and source-data timing. Query rows and unique people are not interchangeable when a query returns the same identifier more than once. See [Creating Audience Using SQL Builder](creating-audience-using-sql-builder.md).

After changing the definition or switching builder modes, check the selected overlap audiences and reload the insights before comparing results.
