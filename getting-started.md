---
title: Getting started
---

The Bookings module adds online appointment booking to Grow CRM. You set up what people can book,
who delivers it and when you are open. Customers then book through a public booking page that only
offers times that are genuinely free. Bookings can be free or paid. Every booking appears in the
staff member's CRM calendar and is linked to a client or a lead.

## Requirements

- **Grow CRM 3.3 or later.**
- **The CRM's scheduled tasks (cron job) must be running.** A background process runs every minute to
  confirm paid bookings, expire unpaid ones and send customer reminders. Booking emails are also sent
  through the CRM's normal email queue.
- **Payment methods** set up in the CRM, only if you want to take payment for bookings. See
  **[Paid bookings](/paid-bookings)**.

## Where to find it

| Who | Where | What |
|---|---|---|
| Team members | **Bookings → Bookings** | The list of all bookings: add, edit, change status, delete. |
| Team members | **Bookings → Booking Types** | The things people can book, e.g. "Initial Consultation, 60 minutes". |
| Team members | **Bookings → Availability** | Business hours, staff hours and closed dates. |
| Team members | A client's page → **Bookings** tab | That client's bookings. |
| Team members | A lead → **Bookings** tab | That lead's bookings. |
| Team members | **Calendar** | Each booking appears as an entry in the assigned staff member's calendar. |
| Administrators | **Settings → Bookings → General Settings** | Booking rules, notifications and the public booking page. |
| Administrators | **Settings → Bookings → Email Templates** | The emails the module sends. |
| Clients | **My Bookings** (client portal) | The client's own bookings, and a button to book again. |
| Anyone | The public booking page | `https://your-domain/modules/bookings/book` |

## How it works

1. **Booking types.** Create a booking type for each thing people can book. Give it a duration,
   an optional price, and the staff members who deliver it.
2. **Availability.** Set your business hours, give staff their own hours if they differ, and add
   closed dates such as public holidays.
3. **Booking.** Customers pick a booking type, a free time and enter their details on the public
   page. Staff can also add bookings from inside the CRM.
4. **After booking.** The booking is added to the staff member's CRM calendar, emails are sent, and
   the customer gets their own booking page where they can add it to their calendar or cancel it.

Free times are worked out from the staff member's working hours, existing bookings (plus any
buffer time), closed dates and, optionally, the staff member's own CRM calendar events. See
**[Availability](/availability#how-free-times-are-worked-out)**.

## Key concepts

| Term | Meaning |
|---|---|
| **Booking type** | Something people can book, with a duration, price and assigned staff. |
| **Staff member** | The team member who delivers a booking. Each booking has exactly one. |
| **Any available** | Lets the system choose a free staff member for the chosen time. |
| **Customer** | The person the booking is for: a client contact, a lead, or just a name and email. |
| **Customer booking page** | A private link for each booking where the customer can view, pay for or cancel it. |
| **Status** | Where the booking is in its life, e.g. Pending, Confirmed, Cancelled. See **[Booking statuses](/statuses)**. |

## Time zone

All booking times use the CRM's system time zone. The public booking page and the customer booking
page say which time zone the times are shown in. Customers cannot choose their own time zone.

## Permissions

Access for team members is set per role in **Settings → User Roles**, under the role's module
permissions. The Bookings module has four levels:

| Level | What the team member can do |
|---|---|
| `None` | No access. The **Bookings** menu and the client and lead **Bookings** tabs are hidden. |
| `View` | See only the bookings assigned to them. See booking types and availability, but not change them. |
| `Manage` | See all bookings. Add and edit bookings, change their status, add and edit booking types, and change availability. |
| `Admin` | Everything in `Manage`, plus delete bookings and booking types. |

The module's settings and email templates, under **Settings → Bookings**, are available to users who
can open the CRM's settings.

## Uninstalling

Uninstalling the module deletes all bookings, booking types, working hours, closed dates, module
settings, the module's email templates and the bookings' calendar entries.

Leads, clients, client contacts, invoices and payments created by bookings are normal CRM records,
and are **kept**.

## What is not included

The module does not include recurring bookings, group bookings, Google or Outlook calendar sync,
SMS messages, coupons or deposits, automatic refunds, custom booking form fields, or an API.
Customers can cancel a booking online but cannot reschedule it themselves.

## Next steps

- **[Settings](/settings)**: booking rules, notifications and the public booking page.
- **[Booking types](/booking-types)**: set up what people can book.
- **[Availability](/availability)**: business hours, staff hours and closed dates.
- **[Managing bookings](/managing-bookings)**: the staff bookings list.
- **[Public booking page](/public-booking-page)**: how customers book online.
- **[Paid bookings](/paid-bookings)**: taking payment for bookings.
