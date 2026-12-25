# Subscription Groups And Contact Fields

**Subscription groups** in Sortment allow you to organize your email communications into distinct groups, giving users greater control over the types of emails they receive.

It also empower recipients to manage their email preferences based on interest or intent.

For example, you can create a subscription group specifically for **newsletter emails**. If a user opts out of this group, they’ll stop receiving newsletters but can still receive **order updates**, **promotions**, or other types of emails they're subscribed to.

**Types of Subscription Group**

* **Opt-in**: Users need to manually subscribe to receive messages from the group.
* **Opt-out**: Users are automatically subscribed but have the option to unsubscribe.
* **Required**: Users cannot unsubscribe from the group, often used for essential communications like account updates.

### Can someone receive a bulk email after unsubscribing from the email channel?

Yes, if the campaign uses a **Required** subscription group. A channel-wide email unsubscribe excludes a user from bulk **Opt-in** and **Opt-out** group campaigns. It does not, by itself, exclude that user from a bulk **Required** group campaign.

For example, someone who opted out of all marketing email should be excluded from a newsletter sent with an Opt-out group. The same person can still be eligible for an essential account notice sent with a Required group. Selecting Required does not resubscribe the person to the newsletter or guarantee that the notice is delivered. Workspace [suppression rules](delivery-controls.md#suppression-rules) still apply.

**To investigate an unexpected send:**

1. Check the channel and subscription group on the campaign that sent the message. Open **Workspace Settings → Subscription Groups** and select **Email** to check the group type.
2. Distinguish an unsubscribe from one group from an unsubscribe from the entire email channel. Compare the preference change with the time of the campaign run.
3. If the user has multiple addresses or shares an address with another user, check which [unsubscribe identifier policy](hybrid-unsubscribe-policy.md) your workspace uses.
4. If the result still does not match the group type and preferences, give Sortment support the campaign, run time and timezone, and the group type. Keep recipient details out of shared screenshots.

{% hint style="warning" %}
Choose **Required** only for messages your team has classified as essential. Do not change a marketing campaign to Required to reach someone who opted out.
{% endhint %}

### What happens when an email bounces, is blocked or is reported as spam?

Mailbox providers report three different problems. Sortment treats them differently, because only two of them mean you should stop emailing the person.

| What the provider reports | What it means | What Sortment does |
| --- | --- | --- |
| **Hard bounce** | The address does not exist or can never receive mail. | Unsubscribes the person from all email in the workspace. |
| **Spam report** | The person marked your email as spam. | Unsubscribes the person from all email in the workspace. |
| **Temporary block** | The provider refused this one message for now. Common reasons are sender reputation, a full mailbox, or too much volume. The address still works. | Nothing changes for the person. They stay subscribed and can receive your next email. |

A few things to know:

* A temporary block still counts under **Bounced** in the campaign report, so you can see it. It does not change anyone's subscription.
* If many sends are blocked for **Reputation**, the fix is on the sending side (volume, list quality, warm-up), not in your subscription settings.
* Sortment can tell a block from a hard bounce when your email is sent through **Sortment email** or your own **SendGrid** connection. Other providers do not report the difference, so every bounce from them is treated as a hard bounce.
* The unsubscribe follows your workspace's [unsubscribe identifier policy](hybrid-unsubscribe-policy.md). With a user-based policy, a hard bounce on a second address stops email to the person's other addresses too.
* On the person's profile and preferences page, a hard bounce or spam report looks the same as an unsubscribe from all email.

### Do Required groups reach addresses that bounced or reported spam?

Sortment attempts them, and your email provider stops them.

A hard bounce or spam report is recorded as an unsubscribe from all email. A **Required** group is not blocked by that unsubscribe, so the send is attempted. SendGrid keeps its own list of bounced and spam-reporting addresses and refuses those sends. In the campaign report they appear under **Failed** with the reason **Bounced Address** or **Spam Reporting Address**.

{% hint style="info" %}
If you use a provider that does not keep its own bounce list, clear dead addresses in your warehouse or add them to a [suppression rule](delivery-controls.md#suppression-rules). Suppression rules apply to every send, Required groups included.
{% endhint %}

### The Unsubscribe button that Gmail, Yahoo and Apple Mail show

These apps show an **Unsubscribe** button next to the sender's name when an email carries a one-click unsubscribe header. It is separate from the unsubscribe link in your template's footer.

* **Opt-in and Opt-out groups:** Sortment adds the header to every email. One tap on the button unsubscribes the person from all email in the workspace.
* **Required groups:** Sortment does not add the header, so the button is not shown. A receipt or service notice should not offer a way to opt out of everything.

Google and Yahoo require one-click unsubscribe for marketing email only. This is one more reason to keep marketing email on Opt-in or Opt-out groups.

#### **How Subscription Groups Work in Sortment**

* When sending an **email campaign**, you can assign it to a subscription group.
* **Email templates** include **subscription links**—such as _unsubscribe_ and _manage preferences_—allowing users to update their preferences at any time.
* If a recipient has **unsubscribed** from that group, they will be **automatically excluded** from futures campaigns sent in that subscription group.
* You can view and update user’s subscription preferences from their **customer profile**.&#x20;
* If a user is excluded due to their subscription status, the count for subscription related audience exclusion is updated in campaign reports.

#### **How to Bulk Unsubscribe users**

* You can bulk unsubscribe users by selecting "Import Unsubscribers" at a global channel level (separate lists for Email, SMS, Whatsapp), and uploading a CSV formatted as per the CSV file available on screen.
* You can also unsubscribe users at a subscription group level by selecting the 'Unsubscribe users' option in the drop down menu next to the subscription group, and uploading a CSV formatted as per the CSV file available on screen.

&#x20;

### **Category**

A **category** is a broader organizational structure used to group related **subscription groups** together for better management and user experience. Categories allow for a cleaner and more organized presentation of subscription options on the user's preference or unsubscribe page.

**Example**:

A category named "Product Notifications" might contain subscription groups like "Updates", "Release Announcements", and "Bug Fixes".

* A category named "Product Notifications" might contain subscription groups like "Updates", "Release Announcements", and "Bug Fixes".
* A category named "Promotions" could house groups like "Sales", "Holiday Offers", and "New Arrivals".

### **How to Access and Create Subscription Groups**

#### **Navigating to Subscription Groups**

1. Go to the **Settings** section in your Sortment dashboard.
2. Click on **Subscription Groups**.
3. Select the relevant channel: **Email**, **SMS**, **WhatsApp**, or **Push**. If the page shows **Setup subscription key** instead of your groups, a workspace administrator can configure the [unsubscribe identifier](hybrid-unsubscribe-policy.md) before creating a group. This setting applies across the workspace.

<figure><img src="../.gitbook/assets/subscription-groups-setup-key.jpg" alt="Email tab in Subscription Groups showing the Setup subscription key prompt"><figcaption><p>The manager shows this prompt when the workspace needs an unsubscribe identifier.</p></figcaption></figure>

***

#### **Creating a Subscription Group**

1. Select the channel tab (**Email**, **SMS**, or **WhatsApp**) where you want to create the group.
2. Click **New Group**.
3. Fill in the following details:
   * **Name**: The title shown to users (e.g., “Newsletters”).
   * **Description**: A short explanation of what emails/messages the group includes.
   * **Category**: Choose from an existing category or create a new one to help users navigate their preferences.
   * **Type**: Select one of the following:
     * **Opt-in** – Users subscribe manually.
     * **Opt-out** – Users are subscribed by default but can unsubscribe.
     * **Required** – Users cannot unsubscribe (used for essential messages).
4. Click **Save Group** to finish.

***

**User Representation on Unsubscribe Page**

The order and structure you see on the Subscription Groups Manager page is exactly how it will appear to users when they visit the unsubscribe page. Organizing and categorizing your groups will directly influence the user experience when managing their preferences.

***

### **Contact Fields**

Defines the channels and identifiers used to contact a user against that channel (Email, SMS, WhatsApp). Since Sortment operates on your data warehouse, it allows you to have multiple contact fields against same user for a given channel.

#### How to setup contact fields

* Navigate to respective channel tab under Contact Fields in workspace settings.
* Click "Add" button to add primary contact field.
* You can **add more contact fields** via the “Add another” button.

The primary contact field for each channel is use to calculate reachability, by removing users who do not have a value available in the column (null). This is available under Insights during audience creation.
