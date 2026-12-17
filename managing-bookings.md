---
title: Managing bookings
---

**Bookings → Bookings** is where your team sees and manages every booking, whether it was made by a
customer online, by a client in the client portal, or by a team member. This page covers the list,
adding and editing bookings, changing their status and deleting them.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

> **Permissions:** team members with `View` see only the bookings assigned to them and cannot change
> them. `Manage` can add, edit and change the status of any booking. Only `Admin` can delete.

## The bookings list

Each row shows:

| Column | Shows |
|---|---|
| **Date / Time** | The date and the start and end times. |
| **Customer** | The customer's name and email, with a **Client** or **Lead** link when the booking is linked to one. |
| **Booking Type** | The booking type and its duration. |
| **Staff** | The assigned staff member. |
| **Status** | The booking's status. Team members who can change it can click it. |
| **Action** | Delete, edit, and a link that opens the customer's own booking page in a new tab. |

The newest dates are shown first. Click a column heading to sort the list.

### Stats

The stats panel above the list shows four counts. For team members with `View`, they only count
their own bookings.

| Stat | Counts |
|---|---|
| **Today** | **Pending** and **Confirmed** bookings for today. |
| **Upcoming** | **Pending** and **Confirmed** bookings after today. |
| **Pending** | All **Pending** bookings (e.g. waiting for approval). |
| **Awaiting Payment** | All **Awaiting Payment** bookings. |

### Search

The search box matches the customer's name, email or phone, and the booking type name. It also
finds a booking by the unique code at the end of its customer booking page link.

### Filter Bookings

The filter panel narrows the list by:

- **Status** (one or more)
- **Booking Type**
- **Staff** (one or more; not shown to team members with `View`)
- **Date** range (start and end)
- **Client**

## Adding a booking

Click the **+** button (**Add Booking**) and fill in the form:

| Field | Notes |
|---|---|
| **Booking Type** | Any **Active** booking type. |
| **Staff** | **Any available**, or one of the staff members assigned to the booking type. |
| **Date** | Defaults to today. |
| **Time** | The free start times for that booking type, staff member and date. Click a time to choose it. If there are none: "No times available on this day - please try another date". |
| **Customer** | **Client Contact** (search existing client contacts), **Lead** (search existing leads) or **Other Person** (enter **Name**, **Email** and an optional **Telephone**). |
| **Internal Notes** | Notes for your team only. Never shown to the customer. |
| **Create Invoice** | Only shown for a booking type with **Payment Required** when the customer is a **Client Contact**. Ticked by default. See **[Paid bookings](/paid-bookings#staff-bookings-for-paid-booking-types)**. |

When staff book, the times offered ignore the **Minimum Notice** and **Booking Window** settings,
but still respect working hours, closed dates and other bookings. See
**[Availability](/availability#how-free-times-are-worked-out)**.

When you save:

- The booking is **Confirmed** straight away.
- It is added to the staff member's CRM calendar.
- The customer is sent the **Booking Confirmed** email, if the booking has an email address.
- The staff member is sent the **New Booking** email, unless they made the booking themselves.

When a booking is added from a client's page or a lead's **Bookings** tab, the customer is already
filled in. See **[Clients, leads and the client portal](/clients-and-leads)**.

## Editing a booking

Click the edit button on a row. The form has the same fields as **Add Booking**, plus:

- **Status**: change the status at the same time (see below).
- **Customer Notes**: what the customer wrote when they booked online. Read only.

The booking's current time is always listed, even if it would not otherwise be offered (for example,
a booking in the past).

If you change the **date**, **time**, **booking type** or **staff member**, the new time is checked
for availability first. If the booking is still open (**Pending**, **Awaiting Payment** or
**Confirmed**):

- its CRM calendar entry is updated, and
- the customer is sent the **Booking Rescheduled** email ("Booking Updated").

The customer reminder is also reset, so it can be sent again for the new time. Changing only the
customer or notes sends no email.

## Changing the status

Click a booking's status in the list to open **Change Status**. When you choose **Cancelled**, an
optional **Reason** box appears. The reason is included in the customer's cancellation email.

**Awaiting Payment** cannot be chosen by staff. It is set by the system for online paid bookings,
and only appears in the list when it is the booking's current status.

Changing a **Cancelled**, **Expired**, **Completed** or **No Show** booking back to **Pending** or
**Confirmed** first checks that its time does not overlap another open booking for the same staff
member. If it does, the change is refused with: "This time is not available. Please choose another
time."

What happens next depends on the new status:

| New status | What happens |
|---|---|
| **Confirmed** | The booking is added to the CRM calendar if it is not already there. If it was **Pending** or **Awaiting Payment**, the customer is sent the **Booking Confirmed** email. Use this to approve a pending booking. |
| **Pending** | The booking is added to the CRM calendar if it is not already there. |
| **Cancelled** | The calendar entry is removed. If the booking was open, the customer is sent the **Booking Cancelled** email. If it was **Awaiting Payment**, its unpaid invoice is cancelled. |
| **Expired** | The calendar entry is removed. No email is sent. If it was **Awaiting Payment**, its unpaid invoice is cancelled. |
| **Completed** / **No Show** | The status changes. Nothing else happens. |

Bookings never change to **Completed** or **No Show** on their own. See
**[Booking statuses](/statuses)** for every status.

> **No automatic refunds.** Cancelling a booking does not refund a payment. Apart from the unpaid
> invoice of an **Awaiting Payment** booking, its invoice is not changed. Do this in the CRM's
> invoices and payments if needed. See **[Paid bookings](/paid-bookings#cancellations-and-refunds)**.

## Deleting bookings

Team members with `Admin` can delete a single booking from its row, or several at once by ticking
rows and using **Delete**.

Deleting a booking also removes its CRM calendar entry. No email is sent. Any invoice for the booking
is kept. Deleting cannot be undone. To keep a record, change the status to **Cancelled** instead.
