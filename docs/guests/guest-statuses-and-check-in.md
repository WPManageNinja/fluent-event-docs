---
title: Guest Statuses and Check-In
description: Learn what Going, Not Going, Checked In, Waitlisted and Cancelled mean, how a status changes and how to check guests in at the event.
---

# Guest Statuses and Check-In

Each guest has one of five statuses. The status decides who is counted as coming and who receives reminders. You see the number of guests in each status on the tabs of the event's **Guests** tab.

![The status tabs on the Guests tab showing how many guests have each status](/images/guests/statuses/1.-Guest-Status-Tabs.webp)

## Understanding the Five Guest Statuses

- **Going**: The guest is registered and expected. This is the default for guests you add.
- **Not Going**: The guest said they cannot come.
- **Checked In**: The guest arrived and you checked them in. The check-in time is saved and shown on the guest row.
- **Waitlisted**: The event was full, and the guest is waiting for a seat. See [Event capacity and waitlist](/capacity-and-waitlist).
- **Cancelled**: An administrator cancelled the registration.

Guests who are **Going** or **Checked In** hold a seat. Both count in the going numbers on your [dashboard](/admin-dashboard-and-guest-stats) and in the going count guests see. Together they also use up the event's capacity.

## Checking a Guest In

Check guests in as they arrive, so you know who attended.

1. Open the event and go to the **Guests** tab.
2. Click the guest's status.
3. Choose **Checked In**.

FluentEvent saves the time and shows it under the status, for example "at: November 13, 2026 5:49 am". The **Checked In** tab lists everyone you have checked in, and **Guest Details** shows the time as **Checked in**.

![The Checked In tab listing guests with their check-in times](/images/guests/statuses/2.-Checked-In-Guests.webp)

If you check in the wrong guest, change the status back to **Going**. FluentEvent clears the check-in time.

## Changing a Guest's Status

You can set any status from the same menu or from the **Edit** dialog. To change several guests at once, see [Manage event guests](/manage-event-guests).

Guests answer only **Going** or **Not going** themselves, as described in [RSVP to an event](/rsvp-to-an-event). Only administrators can cancel a registration.

- A guest who is **Not Going** can register again later.
- A guest you **Cancelled** cannot register again. They see "Your registration was cancelled" and are asked to contact the host.
- A guest who is **Checked In** can no longer change their answer.

## How Status Changes Trigger Emails

When a guest changes their own status, FluentEvent sends emails automatically, if the matching email is turned on.

- **Confirmation email**: A guest who becomes **Going** gets it.
- **Waitlist email**: A guest who joins the waitlist gets it.
- **Cancellation email**: A guest who moves from **Going** to **Not Going** gets it.

When you change a status as an admin, FluentEvent sends an email only if you ask for it. Tick the email box in the **Add Guest**, **Edit Guest** or **Delete Guest** dialog, or in the window that confirms a bulk change. Changing a status from the guest list and checking a guest in never send an email.

Reminders go only to guests who are **Going** or **Checked In**. Guests who are **Not Going**, **Waitlisted** or **Cancelled** do not get them. See [Email notifications](/email-notifications-overview) for the full picture.
