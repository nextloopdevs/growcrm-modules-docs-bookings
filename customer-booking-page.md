---
title: Customer booking page
---

Every booking has its own customer booking page. The customer can view the booking, add it to
their calendar, pay for it (paid bookings) or cancel it. This page covers what the customer sees
and what they can do there.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## The link

Each booking's page has a unique, hard-to-guess address:

```
https://your-domain/modules/bookings/view/{booking-code}
```

- The customer is taken there straight after booking online.
- The link is in every customer email as the **View Booking** button.
- Staff can open it from the bookings list (the new-window icon on each row).
- Clients can open it from **My Bookings** in the client portal.

No login is needed. Anyone with the link can see the booking, so customers should not share it.

## What the page shows

- The **status**, e.g. **Confirmed**
- The booking type
- The date, the start and end times, and the time zone
- The staff member
- The location or meeting info, if the booking type has one
- **Booking for:** the customer's name and email

## Add to Calendar

**Add to Calendar** downloads the booking as a calendar file (`.ics`) that works with most calendar
apps. The file includes the booking type, your company name, the location and a link back to the
booking page.

The button is hidden for **Cancelled** and **Expired** bookings.

## Paying

For a booking that is **Awaiting Payment**, the page shows the **Amount Due**, the time to pay by,
and the payment options set up in the CRM. Once the payment has gone through, the page shows:
"Thank you - your payment has been received. Your booking will be confirmed in a moment."

See **[Paid bookings](/paid-bookings)**.

## Cancelling

The customer can cancel a **Pending**, **Awaiting Payment** or **Confirmed** booking up to the
**Cancellation Cut-off** (see **[Settings](/settings#booking-rules)**). The page shows, for example,
"You can cancel up to 24 hours before the booking". They can add an optional reason, then click
**Cancel Booking** and confirm.

When a customer cancels:

- the status changes to **Cancelled** and the time becomes free again,
- the CRM calendar entry is removed,
- the customer is sent the **Booking Cancelled** email,
- the staff member is sent the **Booking Cancelled By Customer** email, with the reason,
- for an **Awaiting Payment** booking, the unpaid invoice is cancelled.

After the cut-off, the cancel button is no longer shown. Customers who try to cancel late see: "This
booking can no longer be cancelled online. Please contact us."

> **No automatic refunds.** Cancelling a booking that has already been paid does not refund the
> payment or change the invoice. Refund the customer from the CRM's payments if needed.

## Book Again

For **Cancelled** and **Expired** bookings, a **Book Again** button links to the
**[public booking page](/public-booking-page)**. It is only shown while the public booking page is
turned on.
