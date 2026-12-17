# FluentEvent plugin catalog (v1.4.0)

Plugin (READ-ONLY): `~/Local Sites/test/app/public/wp-content/plugins/fluent-event`. FluentCommunity is optional.
Last fully audited: 2026-12-17 (synced 1.0.0 → 1.4.0, 41 pages). Needs WordPress 6.9+, PHP 7.4+.

## Admin screens (route → doc page)

| Route | Screen | Doc page |
|---|---|---|
| `/` | Dashboard | dashboard/admin-dashboard-and-guest-stats |
| `/events` | Events list (All/Upcoming/Past, search, cards/timeline/calendar, filter, side drawer) | events/manage-events-list-views |
| `/events/new`, `/events/:id/edit`, clone | Event form | events/create-an-event-from-the-admin, events/event-details-and-settings, events/capacity-and-waitlist |
| `/events/:id` | Detail: Overview, Description, Guests, Settings; Share, Edit, Clone | events/edit-or-delete-an-event, events/clone-and-share-an-event, guests/* |
| `/venues` (WordPress sub-menu only) | Saved venues | events/manage-venues |
| `/calendars*` | Calendars list/create/edit/detail | calendars/* |
| `/settings/general` | Default view, view switch, public pages, email sender + footer | settings/general-settings, emails/email-sender-settings |
| `/settings/email-notifications` | Confirmation, cancellation, waitlist, reminders | emails/* |
| Portal `/portal/events`, `/portal/events/create`, `/portal/events/<slug>/edit`, `/portal/space/<space>/events/<slug>` | FluentCommunity front end | community/*, events/create-an-event-from-the-community-composer |

## Verified facts (code + live UI)

- Entry types: `open` (default), `rsvp`, `none`. Venue types: in person (default), online, hybrid. Start time display: time left (default), countdown.
- Event visibility: public, unlisted, private, draft. Calendar status: public, private, draft.
- Guest statuses: going (default), not_going, checked_in, waitlisted, cancelled. Seats = going + checked_in. No automatic promotion from the waitlist; admins can exceed the capacity.
- Guests answer Going / Not going; only admins cancel. A host-cancelled guest cannot register again. Visitors without an account cannot change their answer.
- Times show in the viewer's browser timezone plus "Event local time" when it differs. New events default to the browser's timezone.
- Emails via `wp_mail` + Action Scheduler: confirmation, cancellation, waitlist, reminder. All on by default, none for drafts. Admin changes email only when the box is ticked. Reminders: up to 5, 5 minutes to 30 days, default 24 hours, to Going and Checked In only.
- Online URL hidden until Going on rsvp/open, for admins too on event pages; always in the admin overview.
- Post type `fevent_event`; theme templates `single-fevent_event.php`, `archive-fevent_event.php`.
- Community side: enabled in FluentCommunity (option `_fluent_event_settings`, route slug `events`); space tab and Upcoming Events widget are off by default.

## Gaps

- Not shipped: paid tickets, recurring events, member-created events, team permissions (admin only). Re-check on each release.
- Open on GitHub, not released as of 2026-12-17: activity log, registration window, privacy export/erase.
- Not screenshotted: the "You're registered" window (would create a guest record).
