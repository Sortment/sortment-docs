# Edit an older email template

Older email templates can open in Sortment's current email editor using their saved HTML. Check the design before saving: saving uses the current editor format and does not bring back the BeeFree editor.

## Why does the old design appear as one block?

An older template without MJML content can load its saved HTML as one imported block. Its text, images and buttons may not appear as separate visual editing controls.

This does not mean the template is empty. Review the preview before replacing any content. For changes that require rebuilding the design into editable sections, you can ask [Sortment AI](../how-to-guides/email-templates-with-sortment-ai.md) to work from the existing template.

## What should I check before saving?

1. Open the saved template you intend to edit and select **Design**.
2. Check the existing layout before making changes. If the design is missing or unexpectedly blank, stop without saving.
3. Review the subject, preheader, images, button destinations, personalization variables, and unsubscribe or preference links.
4. Check the desktop and mobile previews, then save only when you are satisfied with the result.
5. Reopen the same template to confirm the saved content.

Saving the imported design does not automatically turn every part of its original HTML into a separate visual block. Do not assume the old editor will be available after saving.

## What happens when I ask AI to edit an older template?

AI can rebuild a template that has saved HTML into the current editor format, then apply the requested change to the same saved template. For example:

> Update the heading in “Monthly update.” Keep the other copy, links, images, personalization variables and unsubscribe section unchanged.

An AI edit can save the converted version directly. Do not assume that the response is only a preview waiting for you to apply it. Reopen the template and review the result before using it in a campaign.

Pay particular attention to personalization variable names: changing a name can break its existing mapping. Compare links and the unsubscribe section with the original design as well.

## What if the old template opens blank or AI cannot read it?

Some older drafts may have legacy editor data without usable saved HTML or MJML. Do not save a blank replacement over the original.

Give Sortment support the template name, workspace and any error message. Avoid including recipient data or private content in shared screenshots. Support can help establish whether usable content is available before you rebuild it.

## Will restoring an older version restore the BeeFree editor?

Do not use version restoration as a way to return to the old editor. An older design is still opened through the current editor. Inspect the version before restoring it, then check the resulting content and links again.

When using the template in a campaign, also check that campaign's selected content and personalization. See [Building a campaign](../engage/campaigns/building-a-campaign.md#step-5-testing-your-campaign) for previews and testing.
