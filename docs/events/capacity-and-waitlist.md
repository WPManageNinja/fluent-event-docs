---
title: Event Capacity and Waitlist
description: Limit how many guests can join an event, show the spots left, and let people join a waitlist when the event is full.
---

# Event Capacity and Waitlist

Set a **capacity** when a room, a budget or a call has a limit. Once the seats are taken, FluentEvent stops new registrations or, if you turn it on, offers a **waitlist**. Both work for events with the **RSVP** or **Open** entry type.

## Setting a Guest Capacity

1. Create an event, or open one and click **Edit Event**.
2. Scroll to **Guest control**.
3. Enter a number in **Capacity**. Leave it empty for no limit.
4. Choose what guests see.
    - **Show how many guests are going** (on by default): shows the going count.
    - **Show how many spots are left** (off by default): shows the free seats, for example "9 spots left".
    - **Let guests join a waitlist when the event is full** (off by default): offers a waitlist instead of closing registration.
5. Save the event.

The last two switches appear only after you enter a capacity.

![The Guest control section with a capacity of 20 and the three switches](/images/events/capacity-waitlist/1.-Guest-Control-Settings.webp)

A seat is taken by every guest who is **Going** or **Checked In**. Guests who are **Not Going**, **Waitlisted** or **Cancelled** do not take one.

## What Guests See When an Event Is Full

The event page shows **Event full**. What happens next depends on the waitlist switch.

- **Waitlist on**: The button reads **Join waitlist**. The page says "Join the waitlist and the host will let you know if a spot opens up."
- **Waitlist off**: There is no button. The page says "This event is full and no longer taking registrations."

![A full event page showing Event full, 8 going and the Join waitlist button](/images/events/capacity-waitlist/2.-Event-Full-Join-Waitlist.webp)

Someone who joins the waitlist gets the status **Waitlisted** and the [waitlist email](/confirmation-and-cancellation-emails). They do not see the online URL and do not receive reminders. A logged-in member can give up their place with **Leave waitlist**.

## Giving a Waitlisted Guest a Seat

FluentEvent does not move guests off the waitlist by itself. When a seat opens, you choose who gets it.

1. Open the event and go to the **Guests** tab.
2. Click the **Waitlisted** tab to see who is waiting.
3. Click **More** on the guest's row and choose **Edit**.
4. Change the **Status** to **Going**.
5. Tick **Send Confirmation Email** so the guest knows they are in.
6. Click **Update Guest**.

To move several guests at once, select them and use **Change status**. See [Manage event guests](/manage-event-guests).

![The Waitlisted tab of an event's guest list with three guests waiting](/images/events/capacity-waitlist/3.-Waitlisted-Guests.webp)

::: tip
Admins can go over the limit. A guest you add yourself, or move to **Going**, is accepted even when the event is full.
:::
