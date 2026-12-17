---
title: Booking types
---

A booking type is something people can book, for example "Initial Consultation, 60 minutes". Each
booking type has its own duration, price and team. This page covers creating, editing and removing
booking types.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Creating a booking type

From **Bookings → Booking Types**, click the **+** button and fill in the form:

| Field | Required | Default | Notes |
|---|---|---|---|
| **Name** | Yes | | What the customer sees, e.g. "Initial Consultation". |
| **Description** | No | | A short description, shown under the name on the public booking page. |
| **Duration** | Yes | 60 minutes | How long the booking lasts, from 5 to 1440 minutes. |
| **Buffer After** | No | 0 minutes | Free time kept after each booking, from 0 to 240 minutes. The next booking with that staff member cannot start until the buffer has passed. |
| **Location / Meeting Info** | No | | e.g. "Our office" or a video call link. Shown to the customer and added to the calendar entry. |
| **Price** | No | 0.00 | A price of `0` is shown as "Free". |
| **Payment Required** | No | Off | Public bookings are paid online before they are confirmed. A price above zero is required when this is on. See **[Paid bookings](/paid-bookings)**. |
| **Staff** | Yes | | One or more active team members who deliver this booking type. |
| **Show on the public booking page** | No | On | Turn off for booking types that only staff should book. |
| **Status** | Yes | Active | `Active` or `Inactive`. |

The booking types list shows each type's name, duration (and buffer), price, whether payment is
required, its staff, whether it is on the public page, and its status.

## When a booking type appears on the public page

A booking type is offered on the public booking page only when **all** of these are true:

- its status is **Active**,
- **Show on the public booking page** is ticked,
- at least one of its staff members is an active team member.

Staff can book any **Active** booking type from inside the CRM, whether or not it is on the public
page.

## Editing a booking type

Edit a booking type at any time. Changes apply to **new** bookings. Existing bookings keep the
times, price and location they were made with.

Changing the staff list changes who can be booked from then on. Existing bookings stay with the
staff member they were made with.

## Inactive vs delete

- **Inactive.** No new bookings can be made for an inactive booking type, from the public page or by
  staff. Existing bookings are not affected and can still be edited. Use this to retire a booking
  type that has bookings.
- **Delete.** Only possible when the booking type has **no bookings at all**, in any status.
  Otherwise the CRM shows: "This booking type has bookings and cannot be deleted. Set it to inactive
  instead." Deleting needs the `Admin` permission.
