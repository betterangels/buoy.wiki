> [[Wiki|Home]] ▸ [[Documentation]] ▸ [[User Documentation]] ▸ **Crisis Response Teams**

* Released in version: 0.1
* Also called: "Teams"

**Crisis Response Teams** (or just **Teams**, for short) are where [[Alerts]] get sent and define the basic unit of organizing incident response actions. A Team is essentially a list or grouping of other users whom an individual can contact en-masse when they need to. It is a good idea to create different Teams for different purposes, and organize your Teams in a way that makes sense for you.

# Overview

1. [Accessing your Crisis Response Teams](#accessing-your-crisis-response-teams)
1. [My Teams](#my-teams)
1. [Adding a new Crisis Response Team](#adding-a-new-crisis-response-team)
1. [Editing a Crisis Response Team](#editing-a-crisis-response-team)
1. [Team membership](#team-membership)
1. [Advanced Team features](#advanced-team-features)

# Accessing your Crisis Response Teams

To access your Teams page, first login to your account if you are not already logged in. (This process may differ slightly from one Buoy-enabled website to another.) Then, do this:

1. Tap on or click the "My Teams" link in the left-hand Dashboard menu.

![Annotated screenshot showing the WordPress Dashboard after initial account registration.](https://i.imgur.com/ARlZMck.png)

From this link you can access all your Buoy Team settings, including both Teams you own and others' Teams you have joined.

# My Teams

The "My Teams" page shows all Teams you own, along with some basic information about each Team. Each Team is its own row, and basic stats for each Team are shown across multiple columns. You can sort your Teams listing by clicking on the column header for the stat you want to sort by. For instance, you can quickly find Teams with the most or fewest members on them by clicking on the "[Members](#members)" column. Clicking on the same column header again will reverse the sort order.

![Screenshot of "My Teams" page after registration.](https://i.imgur.com/ARD7W3K.png)

When you first create your Buoy account, you will have three default Teams created for you, named `Friends`, `Family`, and `Neighbours`. You can use these Teams as-is, edit them to suit your needs, or delete them and create new Teams to replace them with.

## Title

The **Title** column shows the name of your Team. The Team's title is displayed when choosing which Team(s) to send an alert to, so it should be short and briefly describe the purpose of the Team.

## Date

The **Date** column shows you when you last made changes to this Team.

## Members

The **Members** column shows a count of the total number of other users who you have invited to join this Team. This count includes people who have not yet accepted your invitation.

## Confirmed Members

The **Confirmed Members** column shows a count of *confirmed* Team members. These are other users who you have invited *and* who have accepted your invitation to join the Team. Only confirmed members can receive alerts that you send, so this is among the most important pieces of information about a Team.

## Default Team?

The **Default Team?** column shows a `Yes` or `No` depending on whether the given Team is pre-selected to receive alerts you send.

* If a team *is* a default Team (marked with `Yes` in this column), then the confirmed members of that Team will receive alerts unless you explicitly deselect the Team(s) they're on when [[sending an alert|Sending an alert with Buoy]].
* If the Team is *not* a default Team (marked with `No` in this column), then in order for its confirmed members to receive an alert, you must send a [[contextual alert|Alerts#contextual-alerts]] and make sure this Team is selected.

You can change whether a Team is marked as default at any time by editing the Team itself.

# Adding a new Crisis Response Team

Each time you want to make a new Crisis Response Team, you need to access the Add New Team page. The Add New Team page is only accessible after you have already logged in to your account. Once logged in, there are several ways you can access the Add New Team page:

* From New Content menu in the admin bar, tap or click the "Crisis Response Team" menu item: ![Screenshot of accessing "Crisis Response Teams" from the New Content admin bar menu item.](https://i.imgur.com/XoBpcK1.png)
* From the [My Teams](#my-teams) page, press the "Add New" button: ![Closeup screenshot of "Add New" button on the "My Teams" page.](https://i.imgur.com/k8hbK0J.png)
* From the Dashboard menu, tap on or hover over the "My Teams" menu item, then tap on or click the "Add New" menu item: ![Screenshot of accessing the "Add New" menu item from the "My Teams" Dashboard menu.](https://i.imgur.com/SXoJHRa.png)

All three of these options leads you to the **Add New Team** page, where you can create a new Crisis Response Team. The following screenshot shows the initial state of the Add New Team screen. In addition to entering a Title and choosing publication options, different boxed areas of this screen enable you to invite (add) new Team members, view or remove existing members, and toggle whether or not this Team will be included in your default Teams list.

![Screenshot of the Add New Team page.](https://i.imgur.com/2MJq5tP.png)

## Enter team name here

The **Enter team name here** text box allows you to type the name or title of your Team.

## Add new member

The **Add new member** box contains a single text field where you can type the username or email address of a person you want to invite to join this Team. If you don't know the username or email address of the person you want to invite, you can tap on or click inside of the field to reveal a drop-down list of options. The options that appear here are other users who have set their [[Buoy crisis response preference|User profile#crisis-response]] to publish their presence. You can still invite people who don't show up in this list to join your Team.

See [[Assembling a crisis response Team]] for detailed instructions on inviting others to join your Team.

## Current team members

The **Current team members** box shows which users are on this Team, their total number, and their invitation status (either `confirmed` or `pending`). This box also lets you **remove team members** by checking the box next to the usernames you want to remove. Leaving one of these boxes unchecked retains that Team member (making no changes to their status).

## Default Team?

The **Default Team?** box contains a single control you can use to toggle whether this Team is included in your default Teams list on the [My Teams](#my-teams) page. Checking this box will make this Team automatically pre-selected when sending an alert. Unchecking this box means that you will need to explicitly address alerts to this Team when you send new alerts.

## Publish

The **Publish** box is where you confirm the changes changes you've made in your Team. It also displays the Team status (typically `Draft` or `Published`), and visibility (typically `Public` or `Private`). You can only actually send alerts to Teams that have been `Published` (not `Draft` Teams).

Don't forget to press the `Publish`, `Update`, or `Save` button in this Publish box after you make any changes to your Team!

# Editing a Crisis Response Team

To make changes to an existing Team, tap on or click the Team's title from the [My Teams](#my-teams) page. This will take you to the **Edit Team** page, which functions in the same way as the **Add New Team** page described in [Adding a new Crisis Response Team](#adding-a-new-crisis-response-team).

![Closeup screenshot of the "Edit" link for a Team on the "My Teams" page.](https://i.imgur.com/t5d2XKg.png)

# Team Membership

The **Team Membership** page shows you the Teams you have been invited to join as well as the Teams whose invitations you accepted. It does not display Teams you own (use the [My Teams](#my-teams) page to see the Teams you created). On this page you can also accept Team invitations and remove yourself from Teams you previously joined.

To access the Team Membership page, tap on or hover over the "My Teams" menu item of the Dashboard menu, then tap on or click the "Team membership" menu item, as shown here:

![Screenshot showing "Team membership" menu item as a fly-out menu.](https://i.imgur.com/AXakURi.png)

This item links to the Team Membership page, shown below:

![Screenshot showing empty "Team membership" page.](https://i.imgur.com/TW5LNQ2.png)

When you are invited to a join a Team, your invitation will be displayed as a row in a table on this page, as shown here:

![Screenshot showing the "Team membership" page with one Team invitation.](https://i.imgur.com/u2mLOdv.png)

After joining a Team, the "Join Team" link is replaced with a "Leave Team" link. Tapping or clicking on "Leave Team" will remove you from the Team.

## Team Name

The **Team Name** column displays the name of the Team you have been invited to join.

## Alerter

The **Alerter** column displays the name of the person whose Team this is. This is the person from whom you will receive alerts addressed to that Team.

## Confirmed

The **Confirmed** column displays `Pending` if you were invited but have not yet joined the Team, or `Confirmed` if you have accepted the invitation and are a confirmed Team member. You will only receive alerts from Teams marked `Confirmed`.

# Advanced Team features

If you have completed your [[User profile]], you will have access to additional Team features. These advanced, optional features are described elsewhere in this guide:

* [[Team SMS/txt broadcast channel]]