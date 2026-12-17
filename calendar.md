---
title: CRM calendar
---

Every active booking appears in the assigned staff member's Grow CRM calendar. Staff can move a
booking by editing its calendar entry, and the booking is updated to match. This page covers what
the calendar entry contains, how it stays in sync, and what the calendar does and does not allow.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## The calendar entry

A calendar entry is created when a booking becomes **Pending** or **Confirmed**: straight away for
staff and free public bookings, and once a paid booking has been paid.

| Detail | Value |
|---|---|
| Title | The booking type and the customer's name, e.g. "Initial Consultation — Jane Doe" |
| Date and time | The booking's date, start time and end time |
| Location | The booking's location or meeting info |
| Details | The customer's email, phone and notes, and a **View Booking** link that opens the booking in **Bookings → Bookings** |
| Shared with | The assigned staff member |

## Keeping it in sync

Changes in **Bookings** update the calendar entry:

| In Bookings | In the calendar |
|---|---|
| Date, time, booking type or staff member changed | The entry is updated, and moves to the new staff member's calendar if the staff member changed. |
| Status changed to **Pending** or **Confirmed** | An entry is created if there is none. |
| Status changed to **Cancelled** or **Expired** | The entry is removed. |
| Booking cancelled by the customer | The entry is removed. |
| Booking deleted | The entry is removed. |

## Moving a booking in the calendar

Staff can change a booking's date or time by editing its calendar entry. The new time is checked
first. It must:

- start and end on the same day,
- be inside the staff member's working hours for that day,
- not be on a closed date,
- not overlap the staff member's other bookings (including their buffer time) or, when
  **Block times in the staff member's calendar** is on, their own calendar events.

If the time is not free, the change is refused with: "This booking cannot be moved to this time. The
staff member is not available."

Moves made in the calendar are not limited to the **Time Slot Interval**. They can also change the
booking's length, because the new end time is copied to the booking.

When the move is saved:

- the booking's date and times are updated,
- the customer reminder is reset, so it can be sent again for the new time,
- if the booking is still open, the customer is sent the **Booking Rescheduled** email
  ("Booking Updated").

Changes to the title, location or description of the calendar entry are not copied back to the
booking.

## What the calendar does not allow

| Action | Result |
|---|---|
| Making a booking's entry an all-day event | Refused: "A booking cannot be an all day event" |
| Deleting a booking's entry | Refused: "This entry belongs to a booking. Cancel it from Bookings." |

To remove a booking from the calendar, cancel or delete the booking in **Bookings → Bookings**.

## Staff reminders

When **Calendar reminder for staff** is on (see **[Settings](/settings#notifications)**), each
booking's calendar entry has a reminder turned on. It is sent by the CRM's normal calendar reminders,
using the CRM's calendar reminder timing. When a booking moves to a new time, the reminder can be
sent again.

The setting applies to calendar entries created after it is changed.

## Calendar events that block bookings

When **Block times in the staff member's calendar** is on, a staff member's own timed calendar
events stop those times being offered for booking. This covers events they created, events shared
with them, and events shared with the whole team. All-day events and booking entries are not
counted as calendar events here; bookings are already blocked by the booking itself. See
**[Availability](/availability#how-free-times-are-worked-out)**.
