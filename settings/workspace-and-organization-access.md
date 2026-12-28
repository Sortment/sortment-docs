# Understand workspace and organization access

A person's access can come from both their organization role and a role in a particular workspace. Check both when someone cannot open a workspace, sees unexpected controls, or appears in the members list without a workspace invitation.

## Organization access and workspace access

| Level | What it applies to | Example |
| --- | --- | --- |
| **Organization access** | The organization and the access that role grants across its workspaces. | An organization **Admin** can administer the organization's workspaces and members. |
| **Workspace access** | A specific workspace. | A workspace **Admin** manages that workspace; this does not make them an organization Admin. |

An organization **Member** needs access to at least one workspace to use it. An organization **Manager** can create workspaces. These are different roles from a workspace **Viewer** or **Marketer**.

Do not treat a workspace role as a way to cancel broader organization access. For example, changing an organization Admin's workspace role does not remove their organization Admin privileges. Review organization access separately when reducing access.

## Check someone's access

You need permission to view the relevant members page. Ask an administrator to perform these checks if it is unavailable.

1. Confirm the workspace name in the top navigation.
2. Open the workspace menu and use the settings icon beside the current workspace.
3. Under **Workspace Settings**, select **Members**.
4. Find the person and check **Workspace Role**. When organization Admins are listed, **Organization admins** and **Workspace members** appear in separate sections.
5. To review organization access, open the workspace menu, choose **Manage** followed by the organization name, then select **Members** in **Organization settings**.

Keep the two levels separate when requesting a change. For example: “Keep Alex as an organization Member and grant access to the reporting workspace” identifies the scope more clearly than “Make Alex a member.”

## Why does an Admin appear without a workspace invitation?

Organization Admins can appear in a workspace's members list because of their organization access, even if they have no separate membership or invitation for that workspace.

In that case, workspace member actions may be unavailable. There is no separate workspace invitation to revoke. An organization administrator must review the person's organization access.

If a person has both organization access and a direct workspace membership, removing only the workspace membership does not necessarily remove all access.

## Does an organization Admin use a workspace seat?

An organization Admin has administrative access across the organization. They use a seat in a workspace only when they also have a direct membership in that workspace.

On **Workspace Settings → Members**, an organization Admin with that membership has the label **Joined · uses a seat**. Their displayed role is **Admin**, even if their separate workspace membership has another role.

If you can manage workspace members, their menu offers **Free up their seat**. This removes the direct workspace membership and frees its seat. The person keeps administrative access through the organization. To reduce that access, ask an organization administrator to review their organization role separately.

An organization Admin without a direct workspace membership does not use a seat there. Their workspace member menu is unavailable because there is no workspace membership to remove.

Workspace members use seats on that workspace's plan. Check the workspace's current plan when adding someone; available seats depend on its entitlement.

## Choose the correct access field when inviting someone

The workspace invitation uses **Workspace access**. The organization invitation uses **Organization access**. Check which form you opened before selecting a role.

For workspace work, the common role choices serve different purposes:

- **Viewer** provides access to view existing work, such as campaigns and journeys.
- **Marketer** supports creating and editing marketing work, such as audiences, campaigns and journeys.
- **Admin** adds workspace administration, including member management.
- **Support** is intended for profile and subscription-preference work.

These summaries do not replace checking the person's organization role and the specific action they need. Access to a chat or page does not establish permission to publish a campaign, change an integration or administer members.

See [Invite team members](../how-to-guides/invite-team-members.md) for the invitation entry point.

## Troubleshoot missing or unexpected access

- **The person joined the organization but cannot open a workspace:** check that they have a workspace assignment; organization Member status alone is not a workspace grant.
- **The workspace role looks limited, but administrative access remains:** check the organization role as well.
- **Workspace member actions are unavailable:** check your own administrative permissions and whether the person's access comes from an organization Admin role.
- **A role name or control differs from another workspace:** provide support with the affected workspace, the role at each level and the exact action you need. Do not infer access from the role name alone.

For help, [contact Sortment](../getting-started/contact-us.md). Never include passwords, sign-in codes or provider credentials in an access question.
