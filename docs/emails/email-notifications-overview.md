---
title: Email Notifications Overview
description: See which emails FluentEvent sends to guests, when each is sent and where to turn them on or off.
---

# Email Notifications Overview

**FluentEvent** emails guests when they register, when they join a waitlist, when they cancel and before an event starts. Manage all four in **FluentEvent** › **Settings** › **Email Notifications**.

## The Four Emails FluentEvent Sends

- **Confirmation Email**: sent when a guest registers as going. See [Confirmation, waitlist and cancellation emails](/confirmation-and-cancellation-emails).
- **Cancellation Email**: sent when a guest who was going changes to not going, or when an admin cancels their registration.
- **Waitlist Email**: sent when a guest joins the waitlist of a full event.
- **Reminder Emails**: sent before the event starts, at times you choose. See [Event reminder emails](/event-reminder-emails).

All four are on by default. Each has its own switch, so you can turn any off. Click **Save Settings** after changing them.

![The Email Notifications screen with the registration and reminder settings](/images/emails/overview/1.-Email-Notifications-Screen.webp)

## Previewing an Email

Click the eye icon next to a switch to see what guests receive. The **Email Preview** window shows the **Subject** and the email as a guest sees it, with your footer. The preview uses sample details, such as a guest called Jane Doe, so no real guest is emailed.

- **Preview the confirmation email**: The email guests get when they register.
- **Preview the cancellation email**: The email guests get when a registration is cancelled.
- **Preview the waitlist email**: The email guests get when they join a waitlist.
- **Preview the reminder email**: The email guests get before the event starts.

![The Email Preview window showing the subject and the confirmation email](/images/emails/overview/2.-Email-Preview.webp)

## Sending Rules for Event Emails

- Emails go only to guests of events that are not drafts.
- When an admin changes a guest, an email goes out only if the admin ticks the email box.
- Emails are sent with WordPress's standard mail function, so they use whatever email delivery your site has, such as an SMTP plugin.
- The sender name, reply-to address and footer are set once for all event emails. See [Email sender settings](/email-sender-settings).
- Emails are sent in the background, so they can arrive a short time after the action that triggered them.
