# Review AI changes and choose autonomy

Sortment AI can create drafts, update existing saved items and carry out approved work. Do not assume that every response is a preview or that every change waits in Draft.

Before asking for a change, identify the workspace and the item you want changed. Afterward, open that item and check its saved content and status.

## Choose how much the AI should decide

Open the reasoning and autonomy controls in the chat composer. Under **Autonomy**, choose:

| Setting | What it changes |
| --- | --- |
| **Ask me** | Asks for your input on meaningful choices and impactful actions. Use it when you want to make those decisions yourself. |
| **Auto** | Lets the AI handle ordinary, reversible details within the work you requested without asking about each one. |

These are interaction preferences. **Auto** does not grant additional workspace permissions or remove the approval requirements of an action. **Ask me** is not a guarantee that every saved edit will appear as a separate draft.

**Standard** and **Deep thinking** control the reasoning approach. They do not replace the autonomy choice or grant permission to publish or send.

Check the selected settings in the conversation you are using instead of assuming every entry point has the same defaults.

<figure><img src="../.gitbook/assets/ai-autonomy-settings.jpg" alt="Chat settings showing Standard and Deep thinking reasoning options and Auto and Ask me autonomy options, with Standard and Ask me selected"><figcaption><p>Reasoning and autonomy are separate choices in the chat composer.</p></figcaption></figure>

## Know whether the change is already saved

Different workflows have different results:

- An audience or campaign can be created as a draft that you review before publishing.
- An edit to an existing saved email template or campaign email can save directly to that item.
- An editor suggestion can require **Apply to Editor** and **Save** before it changes the saved content.

Read the result, then reopen the original item to confirm what happened. Dismissing a suggestion or closing the chat does not undo an edit that was already saved. See [Create and edit email templates with Sortment AI](../how-to-guides/email-templates-with-sortment-ai.md).

For a review-only request, make the scope explicit. For example:

> Review the draft campaign “Monthly update” and suggest improvements. Do not save changes, publish, schedule or send it.

Check the final object state as well as the AI's reply.

## Review approval requests before continuing

When an approval request appears, check:

1. The workspace and exact object or connected account.
2. The audience or records affected.
3. Whether the action saves, publishes, sends or activates something.
4. Any schedule or recurrence that will continue after the conversation.

Publishing a campaign activates its configured delivery schedule. Depending on that schedule, approval can lead to an immediate send, a later send or recurring sends. Review the schedule before approving publication.

## Check background work separately

[Tasks](tasks.md) and Quests can continue work after setup. Inspect their enabled or active state, schedule and pending requests separately from the current chat.

Changing the chat's autonomy preference is not a stop control for previously scheduled work. If you only wanted a proposal, verify that no Task or Quest was enabled and no campaign was published or scheduled.

If the result is unclear, inspect the saved item and its history before repeating the request. Repeating a request can create another change rather than reverse the first.
