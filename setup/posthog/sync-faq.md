# Managed BigQuery and PostHog sync FAQ

## Do I need a Google Cloud account or a BigQuery key?

No. With **No, look after my data for me**, Sortment sets up and runs a BigQuery dataset, file storage and a service account for this workspace. You choose the storage location, authorize a PostHog project and select the data you want. Start with [Connect your PostHog project](README.md).

## Can I use my existing BigQuery dataset?

The managed PostHog connection writes to the dataset Sortment provisions. If your team already exports PostHog into its own BigQuery project and wants to keep using it, [connect your own BigQuery warehouse](../data-warehouses/bigquery.md) and [configure your schema](../../schema/overview.md). Don't replace a working warehouse connection just to enable the managed flow.

## Where is my data stored?

The **United States** or **European Union** choice during setup fixes the managed destination. **US Cloud** and **EU Cloud** identify the PostHog source. Choosing a different source region doesn't change the destination. Stop at a mismatch warning and check with your team if the copy would cross regions. If you already chose the wrong destination, [contact support](../../getting-started/contact-us.md) before connecting.

## Why don't I see PostHog or Continue with PostHog?

* **Book a call** or no **PostHog data** section — Check that the workspace uses managed data, setup is finished and you have permission to edit connections. Availability varies by workspace. Use **Book a call** or contact support if the option is still missing.
* **Getting your dataset ready** — Wait for setup to finish. If setup reports a failure, select **Try again**.
* **Only a key field** — Sign-in isn't available for every region. Follow the [personal key instructions](README.md).

## What if sign-in fails or I can't see the right project?

Check the PostHog account, region and project access first. A personal key works only in the region where it was created. Check [key permissions](https://posthog.com/docs/api/scopes), including write access to **Batch export** and **Integration** for the copy key. If sign-in expires, restart it from Sortment using the same Sortment user. If the picker can't read the project, select **Try again**. Reconnect if the error persists.

## How does syncing to BigQuery work?

Connecting prepares the People and Events tables and reads information for the picker. **Start copying** submits your selections. The managed destination is BigQuery. PostHog's [batch exports](https://posthog.com/docs/data-pipelines/batch-exports/bigquery) are designed for scheduled delivery. Check with support before creating a separate export for the same data. A connection alone doesn't confirm that any rows arrived.

## How often does data refresh? How much history is available?

The setup screen describes an hourly schedule. Treat that as a target. Check **Rows** and **Last refresh** under **Settings → Data Connection → PostHog data** for actual progress. Scheduled delivery can lag behind activity in PostHog. Use [real-time events](../real-time-events/) for actions that need an immediate trigger.

**Last 30 days** in the picker is a volume estimate window. It doesn't tell you the oldest event available. Check **Older events** progress if shown and verify the dates you need before using a historical audience. An [audience sync](../../engage/audiences/sync-schedule.md) recalculates membership from available data. It doesn't fetch missing rows from PostHog.

## What does it cost?

Review **Managed data** in your Sortment plan. Separately, PostHog bills your PostHog account for applicable batch export usage. The picker estimates monthly volume from current selections. Other exports can use the same allowance. Check [PostHog Data Pipelines pricing](https://posthog.com/data-pipelines) and your account's billing page before relying on the estimate. Clear high-volume events you don't need, then compare the new estimate.

## Why is an event missing or a count different?

* Expand **Show all**. The picker looks at the 1,000 most frequent event names seen in the last 30 days. Check spelling, case, recent traffic and the selected project.
* Compare the same measure. PostHog event occurrences, people, people with email and audience members are different counts. Multiple actions can belong to one person.
* Check the [email mapping and customer table](choose-tables.md), date range, filters and refresh times. Verify a known person's actions before using a negative condition such as “didn't create a project.”

## How do I change selections?

Open **Settings → Data Connection → PostHog data**. Use **Choose events** or **Choose cohorts**, update the selection and select **Done**. Review Sessions, the properties and the new estimate. Choose **Save changes** if the copy has started, or **Start copying** for the first request. Check the affected rows and refresh afterward. Verify any audiences that depend on a removed selection. Don't assume that removing a selection deletes historical data.

## What if the copy stalls or my access expires?

If you see **Reconnect needed**, select **Reconnect**, use the same project and region and confirm that the new credentials have the required access. For **Copy failed**, read the error before retrying. If **Copying** persists with no rows despite known activity, don't start duplicate exports or rely on empty results.

[Contact Sortment support](../../getting-started/contact-us.md) with the workspace name, region, affected table, when you started, the last refresh including time zone and the error message. Omit personal data, keys and credentials.

## Does disconnecting delete my data?

No. **Disconnect** removes the saved connection from Sortment. Previously copied tables and saved choices can remain. Check for active exports in PostHog and review any personal keys you created. If you need to stop billing or remove stored data, confirm the export status and contact support about removal separately.

