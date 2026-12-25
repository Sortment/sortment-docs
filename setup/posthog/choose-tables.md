# Choose PostHog tables and events

Start with the question you want your first audience to answer. For example, **who signed up in the last seven days but hasn't created a project in that period?** You need People and two events. You can leave Sessions and Cohorts off.

After you [connect your project](README.md), select **Choose your tables** if the picker hasn't opened. The counts on this screen come from PostHog. They show what you can choose before any rows arrive in BigQuery.

## 1. Pick the right tables

| Option | What it represents | When to select it |
| --- | --- | --- |
| **People** · `posthog_people` | One row per person. Always on. | Use this as your customer list in a new workspace. Check the email and opt-out properties below. |
| **Events** · `posthog_events` | One row per occurrence of a selected event. A person can have many. | Select specific actions such as `Signed up` and `Project created` to filter by behavior and time. |
| **Sessions** · `posthog_sessions` | Visits linked to people. | Add this for questions about visits, such as who returned multiple times. Leave it off for a simple signup audience. |
| **Cohorts** · `posthog_cohort_members` | Membership in the cohorts you select. Each appears as a filter on people. | Choose a named group such as **Trial ends this week** if PostHog already defines it. |

If you already have a primary customer table, it stays in place. Sortment adds PostHog People beside it. Check that your primary email field is on your customer table and matches the chosen PostHog email. Missing or shared addresses can affect matches. Review the [schema](../../schema/overview.md) before using these people.

## 2. Check the contact properties

1. Under **People**, look at the proposed email property and coverage. In the example, 82% of people have an `email` value. Select **Change** if your customer email is stored elsewhere. Someone without an email can still count toward an audience.
2. Next to the unsubscribe explanation, select **Pick a property**. Open the dropdown and select the person property your team uses to mark opt-outs, such as `unsubscribed`. Check the meaning of the values with your team. A field that marks opt-ins has the opposite meaning.

{% hint style="warning" %}
Without an unsubscribe property, the picker counts everyone with an email as subscribed. An address alone doesn't establish permission to send marketing. Verify your consent source and suppression rules before sending. If opt-outs live elsewhere, resolve that first.
{% endhint %}

## 3. Review every event

1. Under **Events**, select **Show all** if the list is collapsed. The number selected includes events outside the preview. Sortment suggests your own events and `$pageview`. Other built-in events such as `$autocapture` start unchecked.
2. For this example, keep **Signed up** and **Project created**. Clear the other events, including page views. Use the exact event names your app sends. You need the second event to exclude people who completed it.
3. Check the selected count. Acme Cloud now shows **2 of 8**. Leave **Sessions** off and no cohorts selected.

<figure><img src="../../.gitbook/assets/posthog-two-events.png" alt="Acme Cloud with the unsubscribed property mapped and only Signed up and Project created selected"><figcaption><p>Both sides of the audience rule are selected. The figures are examples from a demo project.</p></figcaption></figure>

## 4. Review volume and start

The estimate uses the people count, the last 30 days of selected event occurrences and the session count if selected and available. The picker doesn't add cohort memberships to this estimate.

For Acme Cloud, **48,210 people + 12,480 signups + 9,112 project creations = 69,802 estimated rows**. Page views alone would add 4,122,956 rows. This estimate helps you compare selections. Your actual PostHog bill depends on usage across your account.

Select **Start copying** once you've reviewed the data and cost. You can continue onboarding while you [check for rows and a successful refresh](first-audience.md). For changes after setup, see the [sync FAQ](sync-faq.md).
