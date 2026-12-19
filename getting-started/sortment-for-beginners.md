# Sortment for beginners

Use this checklist to prepare an existing workspace for audiences and messaging. Start with the data connection and schema, then configure the channel you intend to use. You do not need to connect every messaging channel to begin.

If a teammate has already set up the workspace, check the existing configuration with them before making changes.

## Before you start

Have access to the intended workspace and someone who can configure its warehouse, cloud storage and messaging provider. Your workspace role controls which settings you can view or change.

Confirm the workspace name in the top navigation. Open its menu to reach **Workspace Settings**. The [navigation guide](find-your-way-around-sortment.md) lists the main product areas and settings.

## 1. Connect your data

In **Workspace Settings → Data Connection**, follow the guide for your [data warehouse](../setup/data-warehouses/README.md). Use the permissions and connection details required by that provider.

A successful connection is the first check. You still need to tell Sortment which records represent your users and how other tables relate to them.

Configure the corresponding cloud bucket in **Blob Storage**, using the [cloud storage guide](../setup/cloud-bucket-storage/README.md). The bucket supports workflows such as campaign exports and event processing.

{% hint style="info" %}
Sortment queries your warehouse, but workflows can also export or stage data in cloud storage. “Warehouse-native” does not mean that no data is ever copied or stored elsewhere.
{% endhint %}

## 2. Define your users and schema

Follow the [schema overview](../schema/overview.md) to select your primary users table and unique user identifier.

For example, an online store might use a `customers` table with a unique `customer_id`. Orders could be a related table joined through that identifier. Purchase activity could be defined as an event with a user identifier and event time.

Add [related tables](../schema/setting-up-related-table.md) and [event tables](../schema/setting-up-events-table.md) for the conditions you want to use. You do not need to define every possible event before building a property-based audience.

Before using the schema, check that:

- Each user has the expected unique identifier.
- Joins use the correct keys.
- Properties and event timestamps have the expected meaning.
- The source tables contain the data and date range you intend to query.

## 3. Check a small audience

Open **Users → Audiences** and follow [Creating Audience](../engage/audiences/creating-audience.md). Start with a simple condition whose result you can check, such as customers in one country.

Preview the audience and compare the count and sample records with what you expect from the warehouse. For a SQL audience, run the query and check the selected **Primary key**. Its values and data type must match your user identifier. A successful query can still produce an empty profile preview if its identifiers do not match the configured user data. Review the audience's last run and status using [Managing Audiences](../engage/audiences/managing-audiences.md).

A saved audience definition does not guarantee that every displayed count is current. Source updates, audience runs and cached results can have different timings. If a result is unexpected, check the source data, conditions and last successful run before using it.

## 4. Prepare the channel you will send through

In **Workspace Settings**, review these settings for your chosen channel:

| Setting | What to check |
| --- | --- |
| **Sender Profiles** | The messaging provider and sender you intend to use. Follow the applicable [channel setup guide](../setup/communication-channels/README.md). |
| **Contact Fields** | The user fields that contain the destination, such as an email address or phone number. |
| **Subscription Groups** | The group appropriate for the message and its subscription rules. |
| **Delivery Controls** | The quiet hours, frequency limits and other controls that should apply. |

Read [Subscription Groups and Contact Fields](../settings/subscription-groups-and-contact-fields.md) and [Delivery Controls](../settings/delivery-controls.md) before preparing a send. An audience's membership count is not a promise that every member can receive a message.

## 5. Review a draft before sending

Create a [campaign](../engage/campaigns/building-a-campaign.md) and keep it in draft while you review its audience, sender, content, personalization and timing.

If you choose to send a test, use only contacts you control and follow [Test Profiles](../settings/test-profiles.md).

{% hint style="warning" %}
A test send can deliver a real message through the configured provider. Receiving one test does not validate your full audience, campaign schedule, journey triggers or every recipient's personalization.
{% endhint %}

For a multi-step workflow, continue with [Journeys](../journeys/README.md). Set up [real-time events](../setup/real-time-events/README.md) when your workflow needs incoming events; an API-triggered journey and a scheduled audience workflow have different prerequisites.

## Add business context for Sortment AI

Use **Workspace Settings → Intelligence** to provide [business context](../using-sortment-ai/intelligence-blocks.md), such as product terminology and campaign guidelines. For data questions, review the AI's interpretation and query against your configured schema. See [Data analysis](../using-sortment-ai/data-analysis.md).

If a task requires an external app, check the relevant connection under **Connectors**. Review proposed actions before approving them, especially actions that send messages or change records.

## If something is missing

- **A setting is unavailable:** confirm the workspace and ask its administrator to check your role.
- **An audience is empty or unexpected:** check the source data, schema mapping, filters and run status.
- **A test is not received:** check the selected test contact, channel configuration and reported errors. Do not use a live campaign launch as a troubleshooting step.
- **A recent event is absent:** check how that event enters Sortment and when its data becomes available. Do not assume every event or calculated value updates immediately.

