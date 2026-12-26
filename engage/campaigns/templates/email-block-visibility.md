# Show or hide an email block with visibility conditions

Use visibility conditions to show different content to different recipients in the same email. For example, show a setup reminder only to people whose account status is **Trial**.

These instructions apply to the current visual email editor. You need an editable email and the recipient properties, events or saved audiences you want to use in the rule. Use test profiles with known values to check both matching and non-matching results.

## Set a block's visibility

1. Open your email for editing and select the block on the canvas.
2. Choose **Set visibility** in the selected block's toolbar, or open the **Conditions** tab.
3. Under **Visibility**, select **Only when…**.
4. Choose an **Action**:

   | Action | When the recipient matches the filter |
   | --- | --- |
   | **Show this block** | The block appears. It is hidden for recipients who do not match. |
   | **Hide this block** | The block is hidden. It appears for recipients who do not match. |

5. Build the recipient filter using the available properties, events or audience membership. Use **AND** when every condition must match, or **OR** when any condition can match.
6. Review the filter summary and resolve any incomplete rules. If a **Name** field is shown, use a descriptive name that you can recognize in previews.
7. **Save** the template and complete any naming or update/save-as-new dialog to keep your changes. Valid rule edits update the block while you work; **Discard** returns the design to its saved state. Reselect the block to review the restored rule.

For the setup reminder example, choose **Show this block** and filter for account status equal to **Trial**. Check the result with one trial profile and one paid profile.

<figure><img src="../../../.gitbook/assets/email-visibility-rule-staging.jpg" alt="Conditions tab with a named Show this block rule using the User ID property"><figcaption><p>A synthetic rule in the staging editor. The Conditions tab shows the action, recipient filter and name together.</p></figcaption></figure>

Changing a block's visibility does not change the campaign's audience or its recipients' subscription preferences.

## Preview the result

Open the email preview and select a **Test user** using the available contact-field search. Choose a profile whose property values and audience membership you know.

When the preview offers a logic switch, select **Show rendered email** to evaluate the conditions. **Show template logic** displays the template expressions instead.

Check one matching profile and one non-matching profile. Review the surrounding layout as well as the block: hiding a section can hide everything inside it. Wait for the recipient lookup to finish before interpreting the result. A loading or error state is not evidence that a recipient failed the condition.

### Screenshot sequence: compare both outcomes

In this staging example, the same test user is checked against two opposite rules. With **User ID is 999999999**, the condition is **false** and the heading is hidden. After changing the rule to **User ID is not 999999999** and saving, the condition is **true** and the heading appears. The body text has no condition and stays visible.

<figure><img src="../../../.gitbook/assets/email-visibility-false-staging.jpg" alt="Condition evaluates to false and the conditional email heading is absent"><figcaption><p>1. Non-matching rule: the heading is hidden.</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/email-visibility-true-staging.jpg" alt="Condition evaluates to true and the conditional email heading appears"><figcaption><p>2. Matching rule: the heading appears.</p></figcaption></figure>

Previewing the email does not send it. A **Send Test** action sends a real message; it is a separate check. See [Testing your campaign](../building-a-campaign.md#step-5-testing-your-campaign) for the existing testing workflow.

## Remove a condition

Select the block and change **Visibility** to **Everyone**, then **Save**. This removes that block's own visibility rule.

If the block is inside a column, section or wrapper with its own condition, the surrounding condition still applies. Use the **Go to…** link in the inherited-condition note to select that surrounding block and review its rule.

## Troubleshoot unexpected visibility

**The visibility control is unavailable.** Select a supported block. Conditions are available for sections, wrappers, heroes, columns, text, images, buttons, dividers, spacers and raw blocks. An older imported email may appear as one block rather than separate editable elements.

**A block is hidden even though its rule matches.** Check the surrounding section's condition, the selected test profile and any rules carried over from an older template. The editor identifies inherited conditions and older template-variable rules separately.

**An audience is missing.** Review the audience referenced by the filter. If it was deleted, replace or remove that audience rule before using the template in a campaign.

**I changed a rule, but the result did not change.** Finish every required filter value, resolve the displayed validation messages and save the template. Preview again using a profile that should produce a different result.

**The editor shows older template-variable rules.** Read the displayed **AND** or **OR** relationship before changing them. Remove those rules only if the recipient filter should replace them; removing them changes who sees the block.

The **Code** view shows the generated template tags. Use the visual filters to change the rule. For separately authored template expressions, see the [Handlebars reference](handlebars.md).

