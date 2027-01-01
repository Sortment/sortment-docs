# Create a push template

Write and preview a reusable push notification before adding it to a campaign. Saving a template does not send a notification.

Start with a text-only notification, then optionally add a hosted image and choose where a tap goes.

## Create the message

1. Open **Design → Templates**.
2. Choose **Push templates**, then **Create template → Start from scratch**.
3. Enter the **Message**. This field is required. Add a **Title** if you want a separate headline; the title is optional.
4. Leave **No image** selected.
5. Under **Tap Action**, leave **Open the app** selected.

For example, use **Your next ride starts here** as the title and **Choose your destination and plan your next trip.** as the message.

<figure><img src="../.gitbook/assets/push-template-basics.jpg" alt="Push template editor showing a title, required message, No image, Open the app, and an iOS preview"><figcaption><p>A synthetic example in the staging workspace. The image shows the message editor and its iOS preview.</p></figcaption></figure>

## Add an image from a link (optional)

To use an image that is already hosted online:

1. Under **Image**, choose **Link**.
2. Paste the full HTTPS address of your image into **Image link**. The address must start with `https://`.
3. Save the template, then reopen it to check the saved address.

If you see **The image must be an https link**, correct the address. Saving a correctly formatted address does not confirm that the image exists or will display on every device.

To remove the image, choose **No image** and save again.

## Choose where a tap goes (optional)

Leave **Open the app** selected for a notification without a specific destination. To send the reader to a web page instead:

1. Under **Tap Action**, choose **Open a link or screen in the app**.
2. Enter the full address in **Link or deep link**, for example `https://example.com/docs-check`. Replace this example with your own destination.
3. Save the template, then reopen it to check the saved address.

If the field asks for a full web link or app deep link, correct the address before saving. A bare value such as `docs-destination-example` is not a valid destination. For an app deep link, use the route your app developer provides, such as `yourapp://offers`.

<figure><img src="../.gitbook/assets/push-template-destination.jpg" alt="Push template with Open a link or screen in the app selected and a full HTTPS destination"><figcaption><p>A synthetic example in the staging workspace. The destination was saved and checked after reopening the template.</p></figcaption></figure>

Saving the destination checks the template configuration. It does not confirm that the page exists or that your app opens the intended screen on a device.

## Preview and save

Switch between **iOS**, **Android** and **Web** in the preview panel to inspect the text's general appearance. An editor preview does not confirm delivery or how a notification behaves when an app is in the foreground or background. Actual rendering depends on the device and app setup.

1. Select **Save**.
2. Enter a **Template name** and, optionally, a description.
3. Select **Save** again.
4. Find the named template in **Push templates** and reopen it to check the saved content.

If you edit an existing template, **Save** opens a confirmation for that template. Choose **Save** to update it or **Save as new template** to keep a separate version.

## Why won't the template save?

If **Message** is empty, the editor asks you to enter a message and fix the highlighted fields before saving. Add the notification text and save again. A title alone is not enough.

Saving and previewing the template are separate from sending it. Before using it in a campaign, have your app developer verify push configuration, notification permission and device-token registration for the intended app.
