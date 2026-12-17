---
title: Frequently Asked Questions
description: Quick answers about requirements, who can create events, registration types, meeting links, emails and your data in FluentEvent.
---

# Frequently Asked Questions

::: faq
== Does FluentEvent work without FluentCommunity?
Yes. FluentEvent works on its own: your events get public pages, and visitors register with a name and email. FluentCommunity 2.14.0 or newer is optional, and the free version is enough. Your site needs WordPress 6.9 or newer. See [Install and activate FluentEvent](/install-and-activate-fluent-event).
== Why do I not see Events in my community?
FluentEvent adds nothing to the community until you enable it in FluentCommunity 2.14.0 or newer. In the portal, go to **Settings** › **Features and add-ons**, open the **FluentEvent** settings and tick **Enable FluentEvent**. Then check that **Events** is on under **Navigation**. See [Enable FluentEvent in FluentCommunity](/enable-fluent-event-in-fluentcommunity) and [Turn on Events in your community](/turn-on-events-in-your-community).
== Can I change the address of the Events page?
Yes. Change the **Events URL slug** in the FluentEvent settings in FluentCommunity. The default is `events`. Links people already have stop working after you change it. See [Enable FluentEvent in FluentCommunity](/enable-fluent-event-in-fluentcommunity).
== Who can create events?
Site administrators. The FluentEvent admin and the **Create Event** page in the portal are for administrators only. See [Who can manage events](/team-permissions).
== Can community members create events?
No. Members can browse events and RSVP, but creating events is limited to administrators.
== What is the difference between RSVP, Open and None?
With **Open**, anyone registers with a name and email. With **RSVP**, logged-in members choose Going or Not going. With **None**, nobody registers. See [RSVP and Open modes](/event-entry-modes-rsvp-and-open).
== Can I limit how many people join an event?
Yes. Set a **Capacity** on RSVP and Open events. You can also show the spots left and let people join a waitlist when the event is full. See [Event capacity and waitlist](/capacity-and-waitlist).
== Does FluentEvent move waitlisted guests up automatically?
No. When a seat opens, change a waitlisted guest to **Going** yourself and tick the confirmation email.
== Can an event be both in person and online?
Yes. Choose **Hybrid** under **Venue Type** and add a venue and an online URL. See [Event details and settings](/event-details-and-settings).
== Who can see the online meeting link?
On RSVP and Open events, only people who are going. This includes administrators, who otherwise find the link in the FluentEvent admin. On events with no registration, everyone who can see the event. See [Meeting link visibility](/meeting-link-visibility).
== Why does my event show a Draft badge or no emails?
A **Draft** event is not ready. It sends no emails. Change its visibility to **Public**, **Unlisted** or **Private** to publish it.
== Why can't I create an event?
An event needs a calendar. If you have none, the form asks you to create one. See [Create and edit a calendar](/create-and-edit-a-calendar).
== How do I change when reminders are sent?
Go to **Settings** › **Email Notifications** and edit the **Schedule**. You can set up to 5 reminders in minutes, hours or days before the start, from 5 minutes to 30 days. See [Event reminder emails](/event-reminder-emails).
== Why do guests not receive emails?
When you change a guest yourself, an email goes out only if you tick the email box. Otherwise, check that the email is turned on, that the event is not a draft, and that your site can send email. FluentEvent uses WordPress's standard mail function, so an SMTP plugin helps. See [Email notifications overview](/email-notifications-overview).
== Can guests add an event to their calendar?
Yes. Once they are going, guests see **Google Calendar** and **Apple / Outlook** links. See [Add an event to your calendar](/add-an-event-to-your-calendar).
== Which timezone do guests see?
Their own, taken from their browser. When it differs from the event's timezone, the event page also shows the **Event local time**.
== Does it support paid tickets or recurring events?
No, neither is available. To repeat an event, use **Clone Event**. See [Clone and share an event](/clone-and-share-an-event).
== Why does an event link show a page not found?
An event has a public page only when its visibility is **Public** or **Unlisted** and its calendar is **Public**. Private and draft events, and events in a private or draft calendar, show a not-found page. See [Public events pages](/public-events-pages).
== How do I show all my events on a page of my site?
Go to **FluentEvent** › **Settings** › **General** › **Public Pages**, choose or create an **All Events Page** and save. You can also add the `[fluent_events]` shortcode to any page. See [Public events pages](/public-events-pages).
== Can visitors register without an account?
Yes, on the public page of an event. They register with a name and email on **RSVP** and **Open** events. See [Public events pages](/public-events-pages).
== Can guests cancel their own registration?
Logged-in guests can change their answer to **Not going**. Guests without an account ask the host, because only administrators can cancel a registration for someone else.
== What happens to my data if I delete the plugin?
Your events, guests and settings are kept, so nothing is lost if you reinstall.
:::
