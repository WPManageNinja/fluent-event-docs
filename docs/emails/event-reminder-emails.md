---
title: Event Reminder Emails
description: Send guests one or more reminders before an event starts, choose how long before, and learn how reminders react to event changes.
---

# Event Reminder Emails

**Reminder emails** remind registered guests that an event is about to start. You choose how long before the start each reminder goes out.

## Turning On Reminder Emails

Go to **FluentEvent** › **Settings** › **Email Notifications** and turn on **Reminder Emails**. They are on by default.

![The Reminders section with a schedule set to 24 hours before](/images/emails/reminders/1.-Reminder-Schedule.webp)

## Setting the Reminder Schedule

The **Schedule** list holds up to 5 reminders. Each has a number and a unit:

- **Minutes Before**
- **Hours Before**
- **Days Before**

The default is one reminder, **24 Hours Before**. Click **Add Reminder** to add another, for example 1 day and 15 minutes. Use whole numbers. A reminder can be from 5 minutes to 30 days before the event. Click **Save Settings** when you finish.

Each extra reminder adds a row with a number, a unit and an **x** to remove it. The **Schedule** header counts them, for example **2 of 5**. The example below has one reminder 24 hours before and one 15 minutes before. Nothing is saved until you click **Save Settings**.

![The Reminder schedule with two reminders, 24 hours before and 15 minutes before](/images/emails/reminders/2.-Two-Reminders.webp)

## Which Guests Receive a Reminder

Guests who are **Going** or **Checked In**. Guests who are **Not Going**, **Waitlisted** or **Cancelled** get none. Reminders are sent only for events whose visibility is **Public**, **Unlisted** or **Private**, so a **Draft** event sends none.

The subject is "Reminder:" followed by the event name and "is coming up". The email states the start date, time and timezone. Click the eye icon next to **Reminder Emails** to preview it. See [Email notifications overview](/email-notifications-overview).

The preview below shows the reminder with sample details. It greets the guest, states the event name, date, time and timezone, adds the venue, the online URL or both, and ends with "See you there!".

![The Email Preview window showing the subject and body of the reminder email](/images/emails/reminders/3.-Reminder-Email-Preview.webp)

## How Reminders Respond to Event Changes

- Reminders are scheduled when you create an event.
- If you change an event's start time, its reminders are rescheduled to match.
- If you delete an event, its queued reminders are cancelled.
- If you change the schedule in settings, reminders for upcoming events are rescheduled.

Reminders are sent by a background task, so they go out on the schedule even when nobody is in the admin.
