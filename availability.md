---
title: Availability
---

Availability decides which times can be booked. It is set in **Bookings → Availability**, which has
three tabs: **Business Hours**, **Staff Hours** and **Closed Dates**. This page also explains how the
module works out the free times it offers.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

Team members with the `View` permission can see these tabs but cannot change them.

## Business hours

The hours when bookings can be made. Staff members use these hours unless they have their own.

Each day of the week has an **Open** checkbox and **From** / **To** times, in 15-minute steps. Untick
**Open** to close that day. Click **Save Changes** to save the whole week.

The default week is Monday to Friday, 09:00–17:00, with Saturday and Sunday closed.

The end time must be after the start time on every open day. Otherwise the week is not saved and
the CRM shows, for example: "Monday - the end time must be after the start time".

## Staff hours

Select a staff member to see their hours. Each staff member either:

- **Uses business hours** (the default): the **Use business hours** box is ticked, or
- **Has their own week**: untick **Use business hours**, set their days and times, and click
  **Save Changes**.

A staff member's own week **replaces** the business hours for them. It is not limited to the
business hours, so a staff member can be available outside them.

To go back to the business hours, tick **Use business hours** again and save.

## Closed dates

No bookings can be made on these dates (e.g. public holidays). Closed dates apply to **everyone**.

Pick a date, add an optional title such as "Public holiday", and click **Add**. Each date can only be
added once. The list shows the newest dates first, and each date can be deleted.

Adding a closed date does not cancel or move bookings already made for that date.

## How free times are worked out

When a customer or a staff member picks a booking type and a date, the module offers the start
times that are free. For each staff member who delivers that booking type:

1. **Working hours.** The day must be open in the staff member's hours (their own week, or the
   business hours).
2. **Start times.** Possible start times step through the working day at the **Time Slot Interval**
   (see **[Settings](/settings#booking-rules)**), starting from the opening time. A time is only
   offered if the whole booking ends by the closing time.
3. **Busy times.** A time is not offered if the booking, plus the booking type's **Buffer After**,
   would overlap:
   - another booking for the same staff member that is **Pending**, **Confirmed**, or
     **Awaiting Payment** while its payment time limit has not passed, including that booking's own
     buffer, or
   - one of the staff member's own timed events in the CRM calendar, when **Block times in the
     staff member's calendar** is turned on. This covers events they created, events shared with them,
     and events shared with the whole team. All-day events do not block times.
4. **Closed dates.** Nothing is offered on a closed date, a past date, or for an inactive booking
   type.

The public booking page also applies the **Minimum Notice** and **Booking Window** settings. Staff
booking from inside the CRM can book any free time from now onwards.

### Any available

When the customer or staff member chooses **Any available**, a time is offered if **at least one**
staff member is free then. When the booking is made, it goes to the free staff member with the
fewest open bookings on that day.

### Two people booking the same time

If two people book the same time for the same staff member at the same moment, the first booking
wins. The second person sees: "Sorry, this time has just been taken. Please choose another time."
