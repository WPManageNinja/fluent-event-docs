---
title: Event Details and Settings
description: A reference for every field on the FluentEvent event form, including visibility, date and timezone, venue type and registration options.
---

# Event Details and Settings

The event form in the admin (**FluentEvent** › **Events** › **Add Event**) and the form in the community portal share most of their fields. This page explains each section, its default value and what guests see.

Two fields exist only in the admin form: **Calendar** and **Visibility**. The [portal form](/create-an-event-from-the-community-composer) has **Where do you want to post this event?** and **Feed Post** instead. For a step-by-step walkthrough, see [Create an event from the admin](/create-an-event-from-the-admin).

## Adding a Cover Image

The cover image is optional. It shows at the top of the event page and on event cards.

1. Click **Click to add a cover image**.
2. Choose an image from the media library, then click **Use this image**.

After you add an image, the same area lets you **Change cover image** or **Remove cover image**.

![The Cover Image section with an empty image area](/images/events/event-details/1.-Cover-Image-Section.webp)

## Setting the Event Name and Calendar

- **Event Name** (required): The title people see, for example `Friday Q&A`. It can be up to 255 characters.
- **Calendar** (required, admin form only): The calendar the event belongs to. A colored dot shows each calendar's color, and a tag marks calendars that are not public.

If no calendar exists yet, the form asks you to create one first. To learn what a calendar does, see [Calendars overview](/calendars-overview).

## Controlling Who Can Find the Event

The **Visibility** section is in the admin form. **Public** is selected by default.

- **Public**: Anyone can find it.
- **Unlisted**: Only accessible with the direct link.
- **Private**: No public page.
- **Draft**: Not ready yet. Guests do not receive any emails for a draft event.

An event gets its own public page only when it is **Public** or **Unlisted** and its calendar is public. To copy the page link, see [Clone and share an event](/clone-and-share-an-event).

![The Visibility section with Public, Unlisted, Private and Draft options](/images/events/event-details/2.-Visibility-Options.webp)

## Writing the Event Description

The description is optional and appears on the event page under **About This Event**. You format the text as you type.

- Type `/` to open a menu of blocks: **Text**, **Heading 1** to **Heading 6**, **Quote**, **Bullet list**, **Numbered list**, **Image** and **Divider**.
- Select a word to format it, for example to make it bold or add a link.
- Choose **Image** to pick a picture from the media library.

![The Description editor with the slash menu open showing Text, headings and Quote](/images/events/event-details/3.-Description-Editor.webp)

## Setting the Date, Time and Timezone

A new event starts at the next full hour and lasts one hour. Change either value to suit your event.

- **Start** and **End**: Each has a date and a time. The end must be after the start.
- **Timezone**: The timezone the times are entered in. It starts as the timezone of your browser, so change it when the event takes place somewhere else.

Guests see the event in their own timezone, taken from their browser. When that differs from the event's timezone, the event page adds a line with the **Event local time**.

![The Date and Time section with start, end and timezone fields](/images/events/event-details/4.-Date-And-Time.webp)

## Choosing the Start Time Display

**Start Time Display** sets how the event page shows the time until the start.

- **Time Left** (default): A short line, like "Starts in 3 days".
- **Countdown**: Days, hours, minutes and seconds, ticking down to the start.

Click the **?** next to the heading to see both.

![The Start Time Display section with Time Left and Countdown](/images/events/event-details/7.-Start-Time-Display.webp)

## Choosing In Person, Online or Hybrid

**In Person** is selected by default.

- **In Person**: The event needs a venue.
- **Online**: The event needs an **Online URL**. Only `http` and `https` links are accepted.
- **Hybrid**: The event has both, so guests can come to the venue or join online.

### Adding a Venue to an Event

For an in-person or hybrid event, choose where the venue comes from.

- **Saved Venue**: Pick a place from **Select Venue**. A preview shows its address.
- **New Venue**: Enter a **Venue Name** and an **Address** (both required), and a **City**, **ZIP Code**, **Country** and **Map Link** if you like. The place is saved to your venues, so you can pick it next time.

If you have no saved venues yet, the form shows the fields for a new one. See [Manage venues](/manage-venues).

![The Venue Type section set to In Person with the venue picker](/images/events/event-details/5.-In-Person-Venue.webp)

### Adding an Online URL

Paste the link to your call or stream in **Online URL**. Who can see it depends on the entry type. See [Meeting link visibility](/meeting-link-visibility).

![The Venue Type section set to Online with the Online URL field](/images/events/event-details/6.-Online-Venue.webp)

A hybrid event shows both parts.

![The Venue Type section of a hybrid event with a saved venue and an online URL](/images/events/event-details/8.-Hybrid-Saved-Venue.webp)

## Configuring Event Registration

**Entry Type** decides how guests join. **Open** is selected by default.

- **Open**: Guests register with a name and email, with no login needed.
- **RSVP**: Logged-in members say whether they are going.
- **None**: Nobody registers.

To compare them, see [RSVP and Open modes](/event-entry-modes-rsvp-and-open).

**Guest control** appears for **Open** and **RSVP** events.

- **Capacity**: How many guests can be going at once. Leave it empty for no limit.
- **Show how many guests are going** (on by default): Shows the going count.
- **Show how many spots are left** (off by default): Shows the free seats. It needs a capacity.
- **Let guests join a waitlist when the event is full** (off by default): It needs a capacity too. See [Event capacity and waitlist](/capacity-and-waitlist).

![The Guest control section with a capacity and the three switches](/images/events/event-details/9.-Guest-Control.webp)

Click **Create Event** (or **Update Event** when editing) to save.
