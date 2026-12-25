# Audience Insights

Use Audience Insights to check who matches an audience, explore their properties and compare them with other audiences before preparing a campaign.

## Load and refresh insights

1. Open the audience builder. For a SQL audience, select **Run Query** and check the **Primary key** before opening Insights. If you see **You haven't run this query yet**, run the query first, including after reopening a saved draft.
2. Select **Insights**, then **Load Insights** to calculate the results for the current audience definition.
3. After changing audience filters, select **Refresh Now** when prompted. You can also use the refresh control at the top of the panel.

To refresh one breakdown chart, open its three-dot menu and select **Reload chart**. This reloads that chart; use the panel refresh when you want to refresh the audience count, reachability and selected insight blocks together.

Reloading insights requests results for your current definition. It does not refresh your upstream warehouse data or run a destination sync. See [Managing Audiences](managing-audiences.md) for the saved audience and [Sync Schedule](sync-schedule.md) for source-data and destination-sync checks.

## Understand breakdown charts

A breakdown groups audience members by a selected property. **Top N** shows its most frequent values; **Last N** shows its least frequent values. N controls how many values appear, rather than limiting the audience to N people. Choose a value from 5 to 10.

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

## Why do my audience counts differ?

First identify which number you are comparing. These views answer different questions:

| Number | What it represents |
| --- | --- |
| Audience builder **Count** | The result for the definition currently open in the builder, including edits you have not saved. |
| Saved audience count | A stored result from an earlier calculation or audience run. Check the saved definition and run status. |
| Campaign **Estimated reach** | The selected send audiences after the campaign's audience exclusions, including applicable workspace suppression and holdout audiences. |
| **Channel Reachability** | An audience-level channel estimate, as explained above. It is separate from a particular campaign's recipient selection. |
| Sent or delivered count | Results from a campaign run, after further eligibility checks and provider processing. |

For warehouse audiences, work through these checks:

1. **Compare the same definition.** Check the filters or SQL and the user identifier mapping. Use **Count** or **Count again** in the builder after an edit. A preview of unsaved changes need not match the saved audience.
2. **Check when the data was calculated.** Inspect the saved audience's run status. A pending or failed run does not establish that its saved result is current. Refreshing Insights or calculating a campaign estimate does not refresh your upstream warehouse data.
3. **Recalculate after changing campaign targeting.** Changing the send or suppress selection clears the old estimate. **Save** commits the selection without running a new count. Select **Calculate estimate** when offered, or **Refresh** beside an existing estimate. Estimates can use saved audience data, so check those audiences' successful runs too.
4. **Account for overlap and exclusions.** Adding two audience totals together can count the same people twice. A suppress list, workspace suppression or holdout can reduce the combined campaign audience. Use **Overlap** to investigate shared membership.
5. **Check recipient eligibility separately.** The campaign's subscription group, contact field and delivery controls can reduce who is sent a message. When contact-identifier deduplication is enabled, multiple profiles sharing an email address or phone number can produce fewer recipients than profiles. This is separate from the workspace's [unsubscribe identifier policy](../../settings/hybrid-unsubscribe-policy.md), which determines how preferences apply.

In **Audience → Edit**, each saved audience can be selected for **Send** or **Suppress**, not both. Selecting **Suppress** for an audience already in **Send** moves it to the suppress list. Keep at least one send audience selected to calculate an estimate.

Use **Save** to commit the targeting you intend. After calculating an estimate, check **Send list** and **Suppress list** on the campaign's **Setup** view. Do not use **Cancel** as an undo for an estimate or selection that has already been saved. If the Setup view shows a selection you do not want, reopen **Audience → Edit**, correct the lists and select **Save**, then reopen the campaign to confirm.

<figure><img src="../../.gitbook/assets/campaign-suppression-estimate-staging.jpg" alt="Selected audiences panel showing a send list, a suppress list and a reduced estimated reach"><figcaption><p>Example from the documentation staging workspace. A send audience of approximately 150,000 and a suppress audience of approximately 39,800 produce an estimated reach of approximately 110,300 in this example. Displayed counts are rounded; this is an audience estimate, not a delivery result.</p></figcaption></figure>

If the difference remains unexplained, record the workspace, audience or campaign, the two counts, their calculation times and timezone, and whether you were viewing saved settings or unsaved edits. These details help support compare the same state.

## Do SQL and visual audiences use different counts?

Visual audiences use the current filter definition. SQL audiences use the query and the column selected as the user identifier. Insights then relate those identifiers to your configured user data.

If two audiences are meant to represent the same people but differ, check their filters, SQL conditions, user identifier mapping and source-data timing. Query rows and unique people are not interchangeable when a query returns the same identifier more than once. See [Creating Audience Using SQL Builder](creating-audience-using-sql-builder.md).

After changing the definition or switching builder modes, check the selected overlap audiences and reload the insights before comparing results.


## Why does my SQL run but Preview Data fail or show no profiles?

**Run Query** checks the SQL result. **Preview Data** uses the selected user identifier to find matching profiles in your configured user data. A query can return rows without identifying any of those profiles.

Check the column selected as **Primary key**. Its values and data type must match the user identifier in your user schema. For example, a text ID and an integer ID are different types. In BigQuery, a mismatch can produce an error containing `uncomparable types INT64 and STRING`.

Return the identifier in the correct type, run the query again and reopen **Preview Data**. Use your warehouse's casting rules only when the values are valid for that type; do not change identifier formatting that carries meaning, such as leading zeros.

If the preview opens but is empty, check that the returned identifiers exist in the configured user data. A synthetic ID that has no matching profile can produce an empty preview even when the SQL is valid. Do not interpret a successful SQL run alone as proof that the audience is ready to use.




