# Invite team members

Invite a teammate to a workspace and choose the access they need. Switch to the intended workspace before you start.

You need permission to manage its members. Organization access and workspace access are separate: see [Workspace and organization access](../settings/workspace-and-organization-access.md) before choosing a role.

## Send a workspace invitation

1. Open **Workspace Settings**, then **Members**.
2. Select **Invite member**. The **Invite teammates to workspace** window opens.
3. Under **Invite by email**, enter the teammate's email address. Check it carefully before sending.
4. Choose their role under **Workspace access**. The form starts with **Viewer**; select the access appropriate for their work.
5. Select **Send invite**.

The invitation confirmation shows whether an email was sent or an invitation link is available to share. Send that link only to the intended teammate. Use the expiry shown in the confirmation when checking whether the link is still valid.

<figure><img src="../.gitbook/assets/workspace-invite.jpg" alt="Workspace invitation form with an empty email field and Viewer selected"><figcaption><p>Check the email address and workspace role before selecting Send invite.</p></figcaption></figure>

If the person already belongs to your organization, this flow can add their workspace access without requiring them to create another account.

## Why is someone missing from the invitation suggestions?

The suggestions exclude people who already have workspace membership and organization Admins who already have access through the organization. Check **Workspace Settings → Members** before trying to invite them again.

An organization Admin can appear in the **Organization admins** section without a workspace invitation. If they also joined the workspace, **Joined · uses a seat** identifies the direct membership. See [Workspace and organization access](../settings/workspace-and-organization-access.md#does-an-organization-admin-use-a-workspace-seat) for how access and seat usage differ.

## Accept an invitation

Open the invitation using the invited email address. If the welcome page appears, select **Join your team** and complete the available sign-in or account setup flow. Some email links open account setup directly.

After signing in, check the workspace shown in the navigation. Use [Switch workspaces](switch-workspaces.md) if you have access to more than one.

## Resend or correct an invitation

Return to **Workspace Settings → Members** and open the pending member's menu:

* **Resend invite** is available for an expired, unaccepted invitation. Selecting it sends a replacement invitation.
* **Revoke invite** is available for a pending invitation that has not expired. Review the confirmation before selecting **Yes, revoke invite**.

If the email address was wrong, ask the workspace administrator to remove the unintended workspace access and send a new invitation to the correct address. An organization administrator should also review any organization membership created by the original invitation; removing workspace access does not remove organization membership.

## Troubleshoot access

* **The workspace has no available seats:** ask an administrator to check the workspace plan and current membership. An existing member does not need another invitation.
* **The link has expired:** ask the inviter to resend it, then use the newest link.
* **The workspace is missing after sign-in:** check that you used the invited email address and ask an administrator to confirm your workspace access.
* **You cannot invite or change a member:** check both organization and workspace roles. Some access is inherited from the organization and cannot be removed through a separate workspace invitation.
* **The email address belongs to another organization:** contact your organization administrator or Sortment support to resolve the account's organization before retrying.
