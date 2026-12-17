---
title: Booking statuses
---

Every booking has one of seven statuses. This page lists each status, whether it holds the time
slot, and how a booking reaches it.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Statuses

| Status | Value | Holds the time | Calendar entry | How a booking gets this status |
|---|---|---|---|---|
| **Pending** | `pending` | Yes | Yes | A free public booking when **New public bookings need approval** is on, or set by staff. |
| **Awaiting Payment** | `awaiting_payment` | Yes, until the **Payment Time Limit** passes | No | A public booking for a paid booking type, while the customer pays. |
| **Confirmed** | `confirmed` | Yes | Yes | A staff booking; a free public booking when approval is off; a paid booking once paid; or set by staff, e.g. to approve a pending booking. |
| **Completed** | `completed` | No | Kept | Set by staff. |
| **Cancelled** | `cancelled` | No | Removed | Cancelled by staff or by the customer. |
| **No Show** | `no_show` | No | Kept | Set by staff. |
| **Expired** | `expired` | No | Removed | A paid booking not paid within the **Payment Time Limit**, or set by staff. |

**Pending**, **Awaiting Payment** and **Confirmed** are **open** statuses:

- Only open bookings block their time for other bookings.
- Only open bookings can be cancelled by the customer, up to the cancellation cut-off.
- Customers are only told about date or time changes to open bookings.

Bookings do not change to **Completed** or **No Show** on their own. A **Confirmed** booking stays
**Confirmed** after its date until a staff member changes it.

## Changing a status

Staff with `Manage` or `Admin` change a status by clicking it in the bookings list, or from the edit
form. Staff cannot choose **Awaiting Payment**; only the system sets it. Reopening a closed booking
(e.g. **Cancelled** back to **Confirmed**) is refused if its time now overlaps another open booking.
For what each change does (calendar entry, emails), see
**[Managing bookings](/managing-bookings#changing-the-status)**.

## Automatic changes

| From | To | When |
|---|---|---|
| **Awaiting Payment** | **Confirmed** | The booking's invoice has been paid in full. Checked every minute. |
| **Awaiting Payment** | **Expired** | The **Payment Time Limit** has passed and the invoice is not paid in full. Checked every minute. |
| Any open status | **Cancelled** | The customer cancels on their **[customer booking page](/customer-booking-page#cancelling)**. |

See **[Paid bookings](/paid-bookings)** for the payment flow.
