---
title: Enable FluentEvent in FluentCommunity
description: Turn on FluentEvent in FluentCommunity so members can see events, the Events page and the Events tab in your community.
---

# Enable FluentEvent in FluentCommunity

If you run a [FluentCommunity](https://wordpress.org/plugins/fluent-community/) portal, you can show events inside it. **FluentEvent** adds nothing to your portal until you turn it on there. Until then, members cannot see the **Events** page or the **Events** tab in spaces, and you cannot post events from the portal.

You do not need this page if your site has no community. FluentEvent works on its own.

## Before You Turn It On

- Install and activate both plugins. See [Install and activate FluentEvent](/install-and-activate-fluent-event).
- Log in as a site administrator.
- Use FluentCommunity 2.14.0 or newer. The menu names on this page come from version 2.18.0, and older versions word some of them differently.

## Opening the FluentEvent Settings

1. In the community portal, click **Settings** at the bottom of the sidebar.
2. Under **Add-ons**, choose **Features and add-ons**.
3. Scroll to **Fluent plugins**, find **FluentEvent** and click **View Settings**.

The card shows an **Installed** badge when the plugin is active.

![The FluentEvent card in Features and add-ons with an arrow pointing to View Settings](/images/getting-started/enable-fluent-event/1.-FluentEvent-Feature-Card.webp)

## Enabling the Community Side of FluentEvent

The **FluentEvent Settings** panel opens on the right.

1. Tick **Enable FluentEvent**.
2. Check the **Events URL slug**. The default is `events`, so the Events page is at `yoursite.com/portal/events`.
3. Click **Save Settings**.

The slug is used for the community events pages and the **Events** tab in spaces. Choose a word the community is not already using. FluentCommunity refuses an empty slug, a slug it already uses for another page, and the words it reserves for space tabs (`home`, `about`, `post`, `members`, `invitations`, `documents`, `media`, `page` and `settings`).

![The FluentEvent Settings panel with Enable FluentEvent ticked and the Events URL slug field](/images/getting-started/enable-fluent-event/2.-FluentEvent-Settings-Drawer.webp)

The panel also has an **Open Admin** button that takes you to the FluentEvent admin.

## Finishing the Community Setup

1. Show the **Events** link in the portal menu and the **Events** tab in your spaces. See [Turn on Events in your community](/turn-on-events-in-your-community).
2. Post your first event. See [Create an event from the community portal](/create-an-event-from-the-community-composer).

## Turning FluentEvent Off Again

Clear **Enable FluentEvent** and click **Save Settings**. FluentEvent then adds nothing to your community again. Your events, guests and settings stay in the FluentEvent admin.

::: warning
Changing the **Events URL slug** changes the address of the Events page, so links people already have stop working.
:::
