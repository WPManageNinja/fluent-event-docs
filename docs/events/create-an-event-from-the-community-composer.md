---
title: Create an Event from the Community Portal
description: Post an event from the FluentCommunity portal by choosing a space, adding a feed post and filling in the event details.
---

# Create an Event from the Community Portal

Administrators can create events without leaving the FluentCommunity portal. An event created this way is posted in the community, so members see it in the feed and on the Events page. The **Create Event** page needs FluentEvent to be [enabled in FluentCommunity](/enable-fluent-event-in-fluentcommunity).

::: tip
Only administrators see **Create Event**. Members can RSVP but cannot create events. Events can be posted only in discussion spaces, not in course spaces.
:::

## Opening the Event Form in the Portal

1. In the portal, open **Events**. If you do not see it, [turn on the Events menu item](/turn-on-events-in-your-community) first.
2. Click **Create Event** at the top right.

You can also choose **Create Event** from the three-dot menu at the top of the feed or a space. From a space, the form opens with that space already chosen.

![The community portal Events page with an arrow pointing to Create Event](/images/events/portal-composer/1.-Create-New-Event-Button.webp)

## Filling In the Portal Event Form

The **Create Event** page has sections from top to bottom.

1. **Where do you want to post this event?** Choose where members will see the event.
    - **In a space**: Who can see it follows the space's privacy. Choose the **Space** (required) from the list of discussion spaces you can post in.
    - **Community-wide**: The event is posted on your profile, outside any space, and everyone in the community can see it. This needs global posts turned on in FluentCommunity's general settings. Otherwise the option is turned off.
2. **Feed Post**: Write the text members see in the feed, above the event. It is optional, and you can add a title. If you leave it empty, the event's title is used.
3. **Cover Image**: Add a banner for the event page and event cards.
4. **Basics**: Enter the **Event Name** (required), for example `Friday Q&A`.
5. **Description** (optional): Add details with the editor. Type `/` to add headings, lists, quotes, images or dividers.
6. **Date and Time**: Set the **Start**, the **End** and the **Timezone**.
7. **Start Time Display**: Choose **Time Left** or **Countdown**.
8. **Venue Type**: Choose **In Person**, **Online** or **Hybrid**. Pick a **Saved Venue**, enter a **New Venue**, paste an **Online URL**, or both for a hybrid event.
9. **Entry Type**: Choose **Open**, **RSVP** or **None**.
10. **Guest control**: Set a capacity and choose what guests see.

Click **Create Event** to post it.

![The Create Event page in the community portal with the space, feed post, cover image and event fields](/images/events/portal-composer/2.-Create-Event-Page.webp)

The portal form has no **Calendar** or **Visibility** field. FluentEvent puts the event in the calendar of the space you chose, and creates that calendar if the space does not have one yet. A community-wide event goes into the **Community** calendar. See [Event details and settings](/event-details-and-settings) for every field.

## Checking What the Portal Form Validates

Before the event is posted, the form checks that:

- You chose a space, or Community-wide.
- The event has a title.
- The end is after the start.
- An in-person or hybrid event has a venue name.
- An online or hybrid event has an online URL.

If a check fails, the form shows a message. Fix the field and click **Create Event** again.

## Finding the Event After You Post It

The event shows [in the community feed](/events-in-the-community-feed) and on the [portal Events page](/events-page-in-the-community-portal). To change or remove it later, see [Edit or delete an event](/edit-or-delete-an-event).
