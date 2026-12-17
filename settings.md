---
title: Settings
---

This page covers every option on **Settings → Bookings → General Settings**. Changes take effect as
soon as you click **Save Changes**.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Booking Rules

| Setting | Default | Allowed values | What it does |
|---|---|---|---|
| **Time Slot Interval** | 30 min | 15, 30 or 60 min | How often a booking can start. With 30 minutes and hours of 09:00–17:00, bookings can start at 09:00, 09:30, 10:00 and so on. |
| **Minimum Notice** | 2 hours | 0–720 hours | How soon before the start time a booking can be made online. With 2 hours, a customer at 10:00 cannot book anything before 12:00. |
| **Booking Window** | 60 days | 1–730 days | How many days ahead customers can book online. |
| **Cancellation Cut-off** | 24 hours | 0–720 hours | Customers can cancel online up to this many hours before the booking. After that, the cancel button is no longer shown. |
| **Payment Time Limit** | 30 minutes | 5–1440 minutes | How long a paid booking's time is held while the customer pays. If it is not paid in time, the booking expires. See **[Paid bookings](/paid-bookings)**. |
| **New public bookings need approval** | Off | On / Off | When on, free public bookings arrive as **Pending** until a staff member confirms them. When off, they are **Confirmed** straight away. |

> **Staff bookings are not limited by the Minimum Notice or Booking Window.** Staff can book any
> free time from now onwards. Paid bookings are not affected by the approval setting: payment counts
> as approval.

## Notifications

| Setting | Default | What it does |
|---|---|---|
| **Customer Reminder** | 24 hours | Emails the customer this many hours before a **Confirmed** booking. Allowed values: 0–168. Set it to `0` to turn reminders off. |
| **Calendar reminder for staff** | On | Turns on a reminder on the booking's CRM calendar entry, using the CRM's calendar reminder timing. See **[CRM calendar](/calendar#staff-reminders)**. |
| **Block times in the staff member's calendar** | On | Times of a staff member's own CRM calendar events are not offered for booking. See **[Availability](/availability#how-free-times-are-worked-out)**. |

Each reminder is sent once per booking. If the booking is moved to a new time, from **Bookings** or
in the CRM calendar, the reminder can be sent again for the new time.

## Public Booking Page

| Setting | Default | What it does |
|---|---|---|
| **Enable the public booking page** | On | Turns the public booking page on or off. When off, the page shows "not found", and the **Book Again** and client portal booking buttons are hidden. Existing customer booking pages keep working. |
| **Public Link** | | The address of your booking page, with a copy button. |
| **Embed Code** | | An `<iframe>` code, with a copy button, for showing the booking page on your own website. |
| **Page Heading** | "Book an appointment" | The heading at the top of the booking page, also used as the browser tab title. |
| **Intro Text** | "Choose what you would like to book, pick a time that suits you and we will see you then." | A short paragraph under the heading. Leave it empty to hide it. |
| **Terms** | Empty | Optional terms text. When filled in, customers must tick **I agree to the terms** before they can book. Leave it empty to remove the checkbox. |
| **Show prices** | On | Shows each booking type's price (or "Free") on the booking page. |
| **Use reCAPTCHA** | Off | Adds a reCAPTCHA check to the booking form. reCAPTCHA must first be set up in **Settings → Other → reCAPTCHA**; if it is not, a warning is shown under this option and the check is skipped. |
| **Create a lead for new customers** | On | Free bookings from people who are not clients are added to your leads. |
| **Lead Status** | The CRM's default lead status | The status given to leads created by bookings. |
| **Lead Source** | "Bookings" | The source given to leads created by bookings. |

The public link and embed code look like this:

```
https://your-domain/modules/bookings/book
```

```html
<iframe src="https://your-domain/modules/bookings/book?embed=1" width="100%" height="900" frameborder="0"></iframe>
```

See **[Public booking page](/public-booking-page)** for how customers use the page, and who a new
customer becomes in the CRM.

## Email Templates

The emails the module sends are edited separately, in **Settings → Bookings → Email Templates**.
See **[Emails](/emails)**.
