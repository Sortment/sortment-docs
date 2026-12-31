# PostHog

If your customers and their activity live in PostHog, you can bring them into Sortment without a data warehouse of your own. PostHog sends your people, the events you choose and your sessions into your Sortment data store, then sends anything new every hour.

PostHog Cloud (US and EU) is supported.

***

### What you need

Two personal API keys from PostHog, both for the same PostHog project.

**1. The PostHog personal API key** (used to set up and run the copy)

1. In PostHog, open **Personal API keys** in your account settings (`us.posthog.com/settings/user-api-keys`, or `eu.posthog.com/...` for EU) and create a new key. The **Create the API key in PostHog** link in Sortment opens this page for you.
2. Choose the **Read-only access** preset.
3. Under project access, choose only the project you want in Sortment.
4. Set **Batch export** to **Write** and **Integration** to **Write**. Sortment needs both to set up the copy.
5. Create the key and copy it.

**2. The PostHog MCP key** (used by Sortment AI and your key numbers)

1. Create a second personal API key with the **Read-only access** preset (the **Create the MCP key in PostHog** link in Sortment opens it).
2. Choose the same project.
3. Create the key and copy it.

{% hint style="info" %}
Both keys are stored encrypted and are never shown again in Sortment. You can replace either one later from Settings.
{% endhint %}

***

### Connect PostHog

You can connect PostHog during onboarding or later from Settings.

**During onboarding**

1. On the step that asks where your customers live, choose **PostHog**.
2. Choose **your PostHog region**: it's the start of your PostHog address, `us` or `eu`.
3. Paste the **PostHog personal API key** and the **PostHog MCP key**.
4. Click **Connect PostHog**. If your key can see more than one project, choose the project.

**From Settings**

1. Open **Settings → Data connection**.
2. If you see **External sources**, choose **Manage** beside PostHog. To connect it for the first time, choose **Connect a source**, then select **PostHog** under **Where does the data live?**
3. Continue with the PostHog connection or copy controls shown in the window.

If your settings page shows a **PostHog data** block directly, use that block instead. The same setup and copy checks below apply.

***

### Choose what to bring in

Once PostHog is connected, your PostHog tables are created straight away, empty. Then you choose what goes in them:

* **People**: always included. They become your customer list in Sortment, one row per person, however many logins a person has. Each person property (plan, city, signup source and so on) gets its own column, up to the 300 most used, so audiences can filter on it.
* **Events**: your own events and page views start ticked. PostHog's high-volume built-in events start unticked. The properties these events carry (up to 50) become fields you can use in audience event filters, for example "did **Signed up** in the last 30 days where **plan** is **pro**".
* **Sessions**: optional.
* **Contact properties**: pick which PostHog person property holds the email, the phone number and the name. You can also pick a property that marks someone as unsubscribed. Without one, everyone with an email counts as subscribed.

Click **Start copying** when you're ready. Nothing is sent until you do.

{% hint style="info" %}
**Choose carefully:** what is copied is fixed once copying starts, so every table and event arrives with its full history. To choose again later, disconnect PostHog in **Settings → Data Connection** and connect it again. Rows already copied stay.
{% endhint %}

{% hint style="warning" %}
**PostHog bills your PostHog account for the rows it sends.** The first 1 million rows each month are free. Sortment shows an estimate of the monthly rows and cost before you start.
{% endhint %}

***

### How the copy works

* **First copy:** every person, then events and sessions for the last 30 days, then the rest of the last 12 months in the background. The tables can be used as soon as the first part is in.
* **After that:** PostHog sends new data every hour. Sortment checks every send, shows row counts and the last refresh for each table, and tells you if a send fails.
* **In PostHog** you'll see what Sortment set up: one Google Cloud integration and one hourly BigQuery export per table, named **Sortment: people for …**, **Sortment: events for …** and **Sortment: sessions for …**. Leave them in place. If one is deleted, Sortment sets it up again.
* **Disconnecting** removes those exports and the integration from PostHog. The tables and the data already copied stay in Sortment, and you choose what to copy again when you next connect.

Your data is copied into a dataset that only PostHog's exports can write to, separate from the rest of your Sortment data.

***

### Troubleshooting

| What you see | What to do |
| --- | --- |
| "PostHog accepted the connection but it lacks a permission Sortment needs" | The key is missing **Batch export: Write** or **Integration: Write**. Create a new key as described above and reconnect in **Settings → Data Connection**. Keys made before December 2026 usually need this. |
| "PostHog no longer accepts Sortment's access" | The key was deleted or has expired. Reconnect with a new key. Data already copied stays usable. |
| "PostHog stopped sending because your PostHog organization reached its billing limit" | Raise the data export limit in PostHog's billing settings. The copy carries on by itself. |
| "PostHog copy is behind" | One hourly send failed. PostHog tries again on its next run; the reason is shown next to the table. |
| PostHog is not offered, or says the workspace uses its own warehouse | PostHog data is copied only into the data store Sortment runs for you. A workspace connected to its own warehouse can't use it. |

[Check your PostHog data before building an audience](posthog/first-audience.md).

