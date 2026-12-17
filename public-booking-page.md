---
title: Public booking page
---

The public booking page lets anyone book online, without logging in. Customers book in three steps:
choose what to book, pick a date and time, then enter their details. This page covers sharing the
page, the booking steps, and who the customer becomes in the CRM.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions) and **[Settings](/settings#public-booking-page)** (the page's options).
> Those apply to everything below and are not repeated here.

## Sharing the page

The page is at:

```
https://your-domain/modules/bookings/book
```

You can share this link, or show the page on your own website with the embed code. Copy both from
**Settings → Bookings → General Settings**:

```html
<iframe src="https://your-domain/modules/bookings/book?embed=1" width="100%" height="900" frameborder="0"></iframe>
```

When **Enable the public booking page** is turned off, the page shows "not found".

The page shows your CRM logo, the **Page Heading** and the **Intro Text**. If nothing can be booked,
it says: "There is nothing available to book at the moment". See
**[Booking types](/booking-types#when-a-booking-type-appears-on-the-public-page)**.

## Step 1: Choose

The customer picks a booking type. Each one shows its name, duration and description, plus its price
("Free" for no charge) when **Show prices** is on.

If the booking type has more than one staff member, a **With** dropdown appears. It defaults to
**Any available**, or the customer can choose a person. With only one staff member, the booking is
with that person.

## Step 2: Date & Time

The customer picks a date and then one of the free start times. The page shows which time zone
the times are in ("Times shown in ...").

Only free times are offered, within the **Minimum Notice** and **Booking Window** settings. See
**[Availability](/availability#how-free-times-are-worked-out)**. If there are none, the page says:
"No times available on this day - please try another date".

## Step 3: Your Details

A summary sentence repeats the choices, for example: "You are booking Initial Consultation with
Jane Doe on 12-11-2026 at 10:00 (60 min). $120.00". With **Any available**, it says "with our
team", and the price is left out when **Show prices** is off. The customer then enters:

| Field | Required |
|---|---|
| **Name** | Yes |
| **Email** | Yes |
| **Telephone** | No |
| **Anything we should know?** | No. Shown to staff as **Customer Notes**. |
| **I agree to the terms** | Only when **Terms** text has been set. |
| reCAPTCHA | Only when **Use reCAPTCHA** is on and reCAPTCHA is set up in the CRM. |

The button reads **Confirm Booking** for free booking types, and **Continue to Payment** for paid
ones. After submitting, the customer is taken to their own
**[customer booking page](/customer-booking-page)**.

## What happens after booking

### Free booking types

| Approval setting | Status | Customer email | Staff email |
|---|---|---|---|
| **New public bookings need approval** off | **Confirmed** | **Booking Confirmed** | **New Booking** |
| **New public bookings need approval** on | **Pending** | **Booking Received** (waiting for approval) | **New Booking** |

The booking is added to the staff member's CRM calendar in both cases. To approve a pending
booking, change its status to **Confirmed**. See
**[Managing bookings](/managing-bookings#changing-the-status)**.

### Paid booking types

The booking is **Awaiting Payment** and the time is held while the customer pays. See
**[Paid bookings](/paid-bookings)**.

## Who the customer becomes in the CRM

The module matches the customer to the CRM by their email address:

| The customer is... | Free booking type | Paid booking type |
|---|---|---|
| Logged in to the client portal | Linked to their client account. | Linked to their client account. |
| A client contact (the email matches) | Linked to that contact's client. | Asked to sign in first (see below). |
| An existing lead (the email matches) | Linked to that lead, when **Create a lead for new customers** is on. | A new client is created (see below). |
| Someone new | A new lead is created, when **Create a lead for new customers** is on. Otherwise the booking keeps just the name, email and phone. | A new client is created (see below). |

**New leads** are named after the customer and get the **Lead Status** and **Lead Source** from
settings. A lead with the same email is reused rather than created again.

**New clients** (paid bookings only) are created with the customer's name as the company name, and
the customer as the client's main contact. The CRM's normal welcome email, with their login details,
is sent to them.

### Signing in for paid bookings

If a paid booking's email already belongs to a client contact, the page shows "It looks like you
already have an account" instead of booking straight away. The customer enters their password and
clicks **Sign In & Continue**, and the booking continues with their details. A **Forgot password**
link is included.

## Booking from the client portal

Logged-in clients reach the same page from the **Book** button in **My Bookings**. Their name and
email are filled in and cannot be changed, and a **My Bookings** link takes them back. See
**[Clients, leads and the client portal](/clients-and-leads#the-client-portal)**.

## Limits

- Booking and sign-in attempts are limited to **10 per minute**. After that, the customer must wait
  before trying again.
- If someone else books the same time first, the customer sees: "Sorry, this time has just been
  taken. Please choose another time."
