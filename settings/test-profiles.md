# Test Profiles

Test profiles are a saved list of contact details you can choose when sending test messages from Sortment. Use addresses, phone numbers and device identifiers controlled by your team.

{% hint style="warning" %}
A test send can deliver a real message through the configured provider. Test profiles do not make sending a simulation. Check the selected recipients and channel before sending.
{% endhint %}

## Set up test profiles

1. Open **Workspace Settings**. Under **Engagement Setup**, select **Test Profiles**.
2. Select **Download sample CSV**. If a list already exists, select **Download current list** and keep a backup before editing it.
3. Keep the CSV's column headers and fill in the contacts your team controls. The sample includes `name`, `email`, `sms` and `whatsapp`. Provide the contact value for each channel you intend to test. A `push` column is also supported for push destinations.
4. Save the CSV. For the first list, select **Upload test profiles**. To replace an existing list, select **Update list** and choose the updated file.
5. Wait for **Test profiles updated successfully**, then download the current list to check what was saved.

<figure><img src="../.gitbook/assets/test-profiles-empty.jpg" alt="Test Profiles setup with Download sample CSV and Upload test profiles buttons"><figcaption><p>Download the sample CSV before adding your team's test contacts.</p></figcaption></figure>

{% hint style="info" %}
Uploading replaces the workspace's existing test-profile list. Include every contact you want to keep, not only the new rows. Keep a local backup before each update.
{% endhint %}

## Use the list in a test

Open the test-send controls for the campaign or template you are checking, then choose the intended test contacts. Confirm that each selected contact has a value for the message's channel. An email address does not supply an SMS number or a push destination.

Before sending, review the message content, personalization values, sending identity and recipients. After an authorized test, check the receiving inbox or device as well as any result shown in Sortment. A successful submission alone does not establish that every recipient received the message.

See [Building a Campaign](../engage/campaigns/building-a-campaign.md) for the campaign setup and testing workflow.

## What does a test establish?

A received test helps you inspect the delivered message on that inbox or device. It does not establish that the entire campaign or journey is configured correctly. Separately review the audience, entry conditions, timing, branching and other launch settings before going live.

If a test contact is missing or uses the wrong destination, download and correct the list, then upload the complete replacement. Do not use a blank CSV as a reset procedure.
