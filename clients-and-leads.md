---
title: Clients, leads and the client portal
---

Bookings are linked to the CRM's clients and leads. This page covers the **Bookings** tab on a
client's page and on a lead, what happens to bookings when a lead is converted or deleted, and
**My Bookings** in the client portal.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

The client and lead **Bookings** tabs are shown to team members with any Bookings permission
except `None`.

## The client's Bookings tab

Open a client and click the **Bookings** tab to see that client's bookings. The tab uses the same
list, stats and actions as **[Managing bookings](/managing-bookings)**, limited to this client. The
search box only searches this client's bookings.

**Add Booking** from this tab fills in the client's main contact as the customer.

A booking belongs to a client when it was made:

- by staff, for one of the client's contacts,
- online, by someone whose email matches one of the client's contacts,
- from the client portal,
- for a lead that was later converted to this client (see below).

## The lead's Bookings tab

Open a lead and click the **Bookings** tab. Each of the lead's bookings is shown as a card with the
date, booking type, time, staff member, location and status. If there are none, the tab says "No
bookings yet".

Team members with `Manage` or `Admin` see an **Add Booking** button. It opens the add booking form
with the lead already filled in as the customer, and the tab is refreshed after saving.

A booking belongs to a lead when it was made:

- by staff, with **Lead** chosen as the customer,
- online, for a free booking type, by someone who is not a client, when **Create a lead for new
  customers** is on. See **[Public booking page](/public-booking-page#who-the-customer-becomes-in-the-crm)**.

### Converting a lead to a client

When a lead is converted, its bookings are moved to the new client and linked to the client's main
contact. They then appear on the client's **Bookings** tab and in that client's **My Bookings**. The
bookings also stay on the lead's tab while the lead exists.

### Deleting a lead

Deleting a lead does **not** delete its bookings or their calendar entries. The bookings are kept
with the customer's name, email and phone, and are no longer linked to a lead.

## The client portal

Logged-in client users see **My Bookings** in the client portal menu. It lists every booking linked
to their client account:

| Column | Shows |
|---|---|
| **Date / Time** | The date and the start and end times. |
| **Booking Type** | The booking type. |
| **With** | The staff member. |
| **Status** | The booking's status. |
| **Action** | **View** opens the **[customer booking page](/customer-booking-page)**, where the client can add the booking to their calendar, pay or cancel. |

The list includes bookings made by staff for the client, as well as those the client made
themselves. If there are none, it says "No bookings yet".

### Booking from the portal

When the public booking page is turned on, **My Bookings** has a **+** button (**Book an
appointment**). It opens the **[public booking page](/public-booking-page)** with the client's name
and email already filled in. These cannot be changed. Bookings made this way are always linked to
the client's account, including paid bookings, so the client is not asked to sign in again.
