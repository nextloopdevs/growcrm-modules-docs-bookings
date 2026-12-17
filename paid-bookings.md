---
title: Paid bookings
---

A booking type can require payment. Customers who book it online pay with the payment methods
already set up in Grow CRM, and the booking is confirmed automatically once the payment arrives.
This page covers the payment flow, the time limit, invoices, and staff bookings for paid booking
types.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Setting it up

1. Set up at least one payment method in the CRM, under **Settings → Payment Methods**.
2. On the booking type, set a **Price** above zero and tick **Payment Required**. See
   **[Booking types](/booking-types#creating-a-booking-type)**.
3. Check the **Payment Time Limit** in **[Settings](/settings#booking-rules)** (default 30 minutes).
4. Make sure the CRM's scheduled tasks (cron job) are running. Paid bookings are confirmed by a
   background process that runs every minute.

## How a paid booking works

1. **The customer books.** On the public booking page, the button reads **Continue to Payment**.
2. **The customer is matched or created.** A new customer gets a new client account and the
   CRM's welcome email with their login details. An existing client contact is asked to sign in
   first. See **[Public booking page](/public-booking-page#who-the-customer-becomes-in-the-crm)**.
3. **An invoice is created** for the client, and the booking is **Awaiting Payment**.
4. **The time is held** for the **Payment Time Limit**. Nobody else can book it during that time.
5. **The customer pays** on their **[customer booking page](/customer-booking-page#paying)**. They are
   taken there straight away and also get the **Complete Payment** email, which has a **Pay Now**
   button.
6. **The booking is confirmed.** Within about a minute of the invoice being paid in full:
   - the booking changes to **Confirmed**,
   - it is added to the staff member's CRM calendar,
   - the customer is sent the **Booking Confirmed** email,
   - the staff member is sent the **New Booking** email.

Payment counts as approval. Paid bookings are confirmed even when **New public bookings need
approval** is turned on.

## The invoice

The invoice is a normal Grow CRM invoice, visible under the client's invoices:

| Detail | Value |
|---|---|
| Status | Published (due) |
| Line item | One line: the booking type name with the booking date and time, quantity 1 |
| Amount | The booking type's price |
| Tax | None |
| Due date | The booking date |
| Category | The first invoice category |
| Terms | The CRM's default invoice terms |

The booking is only confirmed when the invoice is **paid in full**.

## When the time limit passes

If the invoice is not paid within the **Payment Time Limit**:

- the booking changes to **Expired** and the time becomes free again,
- the invoice is **cancelled**, with the reason "Booking not paid within the time allowed".

No email is sent. The customer booking page shows the **Expired** status and a **Book Again**
button.

If any payment has already been recorded against the invoice, the invoice is **not** cancelled,
but the booking still expires unless the invoice was paid in full.

## Staff bookings for paid booking types

Staff can book a paid booking type from **Bookings → Bookings**. These bookings are **Confirmed**
straight away and do not wait for payment.

When the customer is a **Client Contact**, a **Create Invoice** option is shown, ticked by default.
If it is ticked, the same kind of invoice is created for the client. This invoice is never cancelled
automatically, and paying it does not change the booking.

## Cancellations and refunds

When an **Awaiting Payment** booking is cancelled, by staff or by the customer, its invoice is
cancelled with the reason "Booking cancelled before payment". If any payment has already been
recorded against the invoice, it is left unchanged. The same applies when staff set an **Awaiting
Payment** booking to **Expired**.

Once a booking has been paid, cancelling it does **not** refund the payment or cancel the invoice.
Handle refunds and invoice changes in the CRM's payments and invoices.
