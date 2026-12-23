# Get started with PostHog

Want to find people who signed up this week but haven't created a project? Start with the people and events you already track in PostHog. Sortment sets up BigQuery and file storage for your workspace. You can skip Google Cloud setup, service account keys and manual table creation.

This guide uses a fictional PostHog project called **Acme Cloud**. Substitute the event names and person properties from your own project.

## Before you start

* Use a Sortment workspace where managed data and PostHog are available. Ask a workspace admin to connect the source if you can't edit data connections.
* Open the PostHog Cloud project you want to use. Check its name and whether the address starts with **us.posthog.com** or **eu.posthog.com**.
* Find the person property that holds email and check how your team records opt-outs. Identify one signup event and one action that means someone has reached their first milestone.

Already have a Sortment-managed data store? Open **Settings → Data Connection → PostHog data** and go straight to the connection steps below. If you run your own warehouse, see [which setup to use](sync-faq.md).

## 1. Let Sortment set up your data store

1. Sign up or sign in to Sortment. Complete the prompts about your business or workspace and what you want to do. If you choose messaging, you'll also see channel setup.
2. On **Connect your data**, under **Do you have your own data warehouse?**, select **No, look after my data for me**.
3. Choose **United States** or **European Union** for storage. Check your team's requirements first. **You can't change this location later.**
4. Review any managed data charges shown, then select **Set up my data store**. Wait for the customer list question. If you return to a ready store, select **Continue**.

<figure><img src="../../.gitbook/assets/posthog-store.png" alt="The managed warehouse option expanded to show United States and European Union"><figcaption><p>This choice determines where Sortment keeps the copy. You'll select your PostHog region separately.</p></figcaption></figure>

## 2. Connect your PostHog project

1. Under **Where does your main customer list live?**, choose **PostHog** in **Product analytics**. If you see **Book a call** instead of connection controls, [check availability](sync-faq.md).
2. Set **Your PostHog region** to **US Cloud** or **EU Cloud** to match your PostHog address. If you see a location warning, check the destination before continuing. Changing this selector won't move your data store.
3. Select **Continue with PostHog** if offered. Sign in to PostHog, review the requested access and approve it for the intended project. Return to Sortment using the same Sortment account. If you see a key field, follow the key instructions below.

<figure><img src="../../.gitbook/assets/posthog-connect.png" alt="PostHog region selector with Continue with PostHog and Use an API key instead"><figcaption><p>Sign-in options depend on the region and workspace.</p></figcaption></figure>

### If Sortment asks for a key

In PostHog account settings, open [Personal API keys](https://posthog.com/docs/api/personal-api-keys). Create a key in the same region and restrict project access to the intended project. Keep keys out of chat, email and screenshots.

1. In Sortment, choose **Use an API key instead** if the key field isn't already visible.
2. For the copy key, allow read access to project details, queries, people, event and property definitions, and cohorts. Set **Batch export** and **Integration** to write access; write includes read. The managed copy uses these to configure its scheduled export and destination.
3. Paste the key into **PostHog personal API key** and select **Connect PostHog**. A project token used to capture events won't work here.

Review [PostHog's permission descriptions](https://posthog.com/docs/api/scopes) with your admin if you're unsure which access to grant.

## 3. Confirm the project and choose data

1. If **Which PostHog project?** appears, check the name and select **Use this project**. Choose **Use a different PostHog account** if the right project is missing. When only one project is available, you may skip this screen.
2. If prompted, select **Choose your tables**. Check the project name and region in the notice. The People and Events tables can exist while both are still empty.
3. [Choose your tables and events](choose-tables.md), review the email and opt-out properties, then check the estimated PostHog export volume before selecting **Start copying**.

<figure><img src="../../.gitbook/assets/posthog-project.png" alt="Acme Cloud selected under Which PostHog project, with Use this project available"><figcaption><p>Connect one project per workspace. Check that you're using the right environment.</p></figcaption></figure>

## 4. Finish onboarding

Select **Continue** to move on to your tools, team and key numbers. Review the plan summary, including managed data, and complete any checkout shown for your workspace. You can return to **Settings → Data Connection** to check the copy.

[Check the first sync and preview your audience](first-audience.md) before using the data in a campaign.

