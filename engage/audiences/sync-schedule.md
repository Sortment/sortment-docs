---
hidden: true
---

# Audience freshness and destination syncs

Use the refresh workflow for the result you want to update. Source data, journey properties and a destination segment can update at different times.

| What needs updating? | Where to check |
| --- | --- |
| Data used by your audience query | Confirm that the source data has finished loading into your warehouse, then review the [audience](managing-audiences.md). |
| Cached user properties used in journeys | Open **Workspace Settings → Syncs** and check **User Properties Sync**. See [Sync Schedules](../../settings/sync-schedules.md). |
| Audience membership in Customer.io | Open **Workspace Settings → Syncs**, then find the destination under **Destinations**. Follow the checks below. |

## Why can't I find Change Run Schedule?

Older instructions referred to **Change Run Schedule** in the audience row menu. For destination updates, use **Workspace Settings → Syncs** and the destination's schedule. For journey property refreshes, use **User Properties Sync**. These are separate schedules.

If neither workflow matches what you need to refresh, contact [Sortment support](mailto:support@sortment.com) with the audience name, the result you expected to change, and the source data update time and timezone.

## Does a warehouse refresh update my Customer.io segment?

Updating source data in your warehouse and syncing a Customer.io audience are separate operations. A destination sync runs the audience query against the warehouse and uses the mapped identifier to update the Customer.io segment. A successful warehouse data load alone does not mean the destination segment was updated.

Open **Workspace Settings → Syncs** and find the Customer.io destination under **Destinations**. Find your item, then read **Frequency** and **Next Sync**. If the row shows **Not set** and **Manual**, it has no recurring schedule.

<figure><img src="../../.gitbook/assets/customer-io-sync-list.jpg" alt="Customer.io sync list with two test items showing Not set under Frequency and Manual under Next Sync"><figcaption><p>In this example, both items are set to run manually.</p></figcaption></figure>

If the segment looks stale, check when the source tables finished loading, then check the destination sync’s most recent run. Schedule the destination run after the source data is available. If the run failed, inspect the reported error and check that the identifier field is mapped. Rows without an identifier cannot contribute members to the segment.

Use **Sync now** only when you intend to update Customer.io. On an existing segment, a successful sync can add newly matching members **and remove members who no longer match**. A synced row count is not necessarily the segment’s member count: several rows can refer to the same identifier.

