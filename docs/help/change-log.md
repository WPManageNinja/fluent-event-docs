---
title: Changelog
description: Release notes for FluentEvent, newest first.
---

# Changelog

## FluentEvent v1.4.0

*Released on December 10, 2026*

::: code-group

```md [🆕 New Features]
• Reusable Venues With a Venues Page in the Admin.
• Venue Picker in the Admin Event Form and Community Portal.
• Saved Venue Details on Public Event Pages.
```

```md [✨ Improvements]
• Community Events Follow FluentCommunity's Post Visibility.
• Admin Screens on Tablet and Mobile.
• RSVP Wording in the Hidden Meeting Link Note.
```

```md [🔒 Security]
• Sanitized Space Calendar Titles From FluentCommunity.
```

```md [🐞 Bug Fixes]
• Event Times Ignoring the Site Language and Week Start.
• Meeting Link Shown to Admins Who Have Not Registered.
• New Events Defaulting to the Site Timezone.
• Email Validation Messages in Guest Forms and Email Settings.
• Escape Key and Status Radios in the Events Filter.
• Admin Footer and Event Form Dates Cut Off on Mobile.
• Guest Trends Chart Clipping Its Last Date.
• Portal Back and Update Buttons Leaving the Portal.
• Keyboard Focus in the Public Registration Form.
• Registration Confirmation Date Layout.
• Portal Assets Not Loading in FluentCommunity's Admin App.
• Event Post Moves and Failed Deletes Skipping FluentCommunity Rules.
```

:::

## FluentEvent v1.3.0

*Released on December 4, 2026*

::: code-group

```md [🆕 New Features]
• Hybrid Events With Both a Venue and an Online URL.
• Events Tab in the FluentCommunity Portal Search.
• Filter for the Event Description Length Limit.
```

```md [✨ Improvements]
• Event Times Shown in the Visitor's Browser Timezone.
• Venue Name Required for In-Person Events.
• Venue and Online URL Labelled in Emails.
• Faster Admin Events List, Guest List and Permission Checks.
• Capacity Input Matches the Entry Type Card Width.
```

```md [🔒 Security]
• Description Length, Report Range and Portal Post Link Hardening.
```

```md [🐞 Bug Fixes]
• Blank Post Name in Community Event Post Notifications.
• Newest Guest Day Not Selectable in the Guest Trends Picker.
```

:::

## FluentEvent v1.2.0

*Released on November 26, 2026*

::: code-group

```md [🆕 New Features]
• Guest Waitlist for Full Events.
• Clone Event in the Admin and the Portal.
• Guest Bulk Actions.
• Member Registration on the Public Event Page.
• Upcoming Events Widget in the Space Sidebar.
```

```md [✨ Improvements]
• Smaller Script on FluentCommunity Portal Pages.
• Icons Synced Between the Public Pages and the Portal.
• Aligned Switches in the Event Forms.
• Stored Names Moved to the fevent Prefix With Automatic Migration.
• Action Scheduler 4.2.0 and Parsedown 1.8.0.
```

```md [🔒 Security]
• Output Escaping, Admin Access and Event Ownership Hardening.
```

```md [🐞 Bug Fixes]
• Reminder Scheduler Ignoring the Settings Limits.
• Space Event Pages Not Loading on Newer FluentCommunity.
• Admin Hooks Not Using the fluent_event/ Prefix.
• Low Contrast Colours in Light and Dark Mode.
• Double Sign-Up Not Showing Already Registered.
• Register Notes for Full Events and Host-Cancelled Guests in the Portal.
• Space Visibility Note on the Portal Create Page.
• Description Editor and RSVP Visitor Form Accessibility.
• Empty Lines Showing as Text in Event Descriptions.
• Event Description Lost on a Partial Update.
• Events Page Header Not Sticky in the Portal.
• Community Event Page Layout on Phones.
• Admin Timeline Card Squeezed on Phones.
• Date Picker Wider Than Small Phones.
• iPhone Zooming In on Text and Date Fields.
```

:::

## FluentEvent v1.1.0

*Released on November 18, 2026*

::: code-group

```md [🆕 New Features]
• Guest Capacity Limit for RSVP and Open Events.
• Show How Many Spots Are Left.
• Settings Tab on the Admin Event Page.
• Admin Menu on the Community Events Page Header.
• Phone Calendars in the Community and Admin.
• Live Countdown to an Event's Start.
• Guest Count on Admin Event Cards.
• Edit and Share Buttons in Event Details.
• Share Event Modal With the Link, Shortcode and Block.
```

```md [✨ Improvements]
• Guests Answer Going or Not Going.
• Only Admins Cancel a Registration.
• Registering Again Brings Back a Not-Going Guest.
• Warning When an Email Is Already Registered.
• New FluentEvent Logo and Admin Menu Icon.
• Slimmer Admin Header Matching FluentCart and FluentPlayer.
• Community Events Page Header Matches Spaces and Courses.
• Phone Month Calendar Shows a Tapped Day's Events.
• Event Covers and Timeline Kept on Phones.
• Guest Count in the Event Page Overview Tab.
• Required Field Marks in the Add Guest Form.
• Event Drawer Rows in the Event Page Order.
• Event Drawer Actions Open in a New Tab.
• One Copy Icon and Label Across the Admin.
• Reminder Time Accepts Only Whole Numbers From 1.
```

```md [🔒 Security]
• Public Registration and Email Settings Hardening.
```

```md [🐞 Bug Fixes]
• Events Unreachable From the Public Month Calendar on Phones.
• Event List Running Off Small Phone Screens.
• Admin Layout Overflows on Phones.
• Delete Button Beside the Danger Zone Input.
• Unstyled Flash When the Admin Page Opens.
• Tables Not Created on Older MySQL and MariaDB.
• Meta Table Not Created on MyISAM Databases.
• Missing Tables Not Created Again After an Update.
• Community Event Post Left Without Its Event.
• Event Cover Missing in Community Card View.
• Community Time Picker Rows Misaligned.
• Portal Calendar and Date Picker Dates Not Translated.
• Posted By Line Word Order in Translations.
• Link Button Text Hidden on Focus.
• Link Colours Lost in the FluentCommunity Page Template.
• PHP Deprecation Notice on the Admin Page.
• Events Page Error on a Bad Calendar Link.
```

:::

## FluentEvent v1.0.1

*Released on November 13, 2026*

::: code-group

```md [🆕 New Features]
• Automatic Plugin Updates With Checksum Verification.
• RTL Language Support.
• View in FluentEvent Link in the Community Event Menu.
```

:::

## FluentEvent v1.0.0

*Released on November 13, 2026*

::: code-group

```md [🆕 New Features]
• Initial release.
• Events posted in FluentCommunity discussion spaces, with a calendar for each space.
• RSVP and Open entry modes, with an optional guest count.
• Guest management: add, edit, remove and check in guests.
• Confirmation, cancellation and reminder emails.
• Add to Google Calendar and Apple Calendar.
• Admin dashboard with card, timeline and calendar views.
• Requires WordPress 6.7 and FluentCommunity 2.14.0 or newer.
```

:::
