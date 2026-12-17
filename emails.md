---
title: Emails
---

The Bookings module sends eight emails: six to customers and two to staff. This page lists when each
one is sent and to whom, how to edit them, and the variables you can use.

> New to Bookings? Start with **[Getting started](/getting-started)** (what the module does, where
> to find it, permissions). Those concepts apply to everything below and are not repeated here.

## Editing the emails

Go to **Settings → Bookings → Email Templates** and pick a template from the dropdown. The templates
are grouped as **Customer Emails** and **Team Emails**. For each one you can change:

- **Subject**
- **Email body**, in an HTML editor
- **Send this email**: untick to stop the email being sent at all

The editor lists the **Template Variables** for that email and the CRM's **General Variables**
(such as `{email_signature}` and `{email_footer}`). Click **Save Changes** to save.

All emails are added to the CRM's email queue and sent by its normal email process. Customer emails
are skipped when the booking has no email address.

## Customer emails

| Email | Default subject | When it is sent |
|---|---|---|
| **Booking Received (waiting for approval)** | Booking Received - {booking_type} | A free public booking is made while **New public bookings need approval** is on. |
| **Booking Confirmed** | Booking Confirmed - {booking_type} on {booking_date} | Staff add a booking; a free public booking is made while approval is off; a paid booking is paid; or staff change a **Pending** or **Awaiting Payment** booking to **Confirmed**. |
| **Complete Payment** | Complete Your Payment - {booking_type} | A public booking is made for a paid booking type. Includes a **Pay Now** button. |
| **Booking Cancelled** | Booking Cancelled - {booking_type} on {booking_date} | Staff cancel an open booking, or the customer cancels it. |
| **Booking Rescheduled** | Booking Updated - {booking_type} on {booking_date} | Staff change the date, time, booking type or staff member of an open booking, or move it in the CRM calendar. |
| **Booking Reminder** | Reminder - {booking_type} on {booking_date} at {booking_time} | The set number of hours before a **Confirmed** booking (**Customer Reminder** setting). Sent once, or again if the booking is moved in the CRM calendar. |

## Team emails

Team emails go to the booking's assigned staff member.

| Email | Default subject | When it is sent |
|---|---|---|
| **New Booking** | New Booking - {booking_type} on {booking_date} | A free public booking is made; a paid booking is paid; or another team member adds a booking for them. Not sent when staff book for themselves. |
| **Booking Cancelled By Customer** | Booking Cancelled by Customer - {customer_name} | The customer cancels on their customer booking page. |

No email is sent when a booking is deleted, when a paid booking expires, or when a booking is set
to **Completed** or **No Show**.

## Template variables

### Customer emails

| Variable | Value | Available in |
|---|---|---|
| `{customer_name}` | The customer's name | All |
| `{booking_type}` | The booking type name | All |
| `{booking_date}` | The booking date, in the CRM's date format | All |
| `{booking_time}` | The start and end time, e.g. `10:00 - 11:00` | All |
| `{staff_name}` | The staff member's full name | All |
| `{location}` | The location or meeting info, or `---` if there is none | All |
| `{booking_url}` | The link to the **[customer booking page](/customer-booking-page)** | All |
| `{ics_url}` | A link that downloads the booking as a calendar file | All (listed in the editor for Booking Confirmed and Booking Reminder) |
| `{amount}` | The price, in the CRM's currency format | Complete Payment |
| `{payment_deadline}` | The date and time the payment must be made by | Complete Payment |
| `{cancel_reason}` | The cancellation reason, or `---` if none was given | Booking Cancelled |

### Team emails

| Variable | Value | Available in |
|---|---|---|
| `{first_name}` | The staff member's first name | Both |
| `{customer_name}` | The customer's name | Both |
| `{customer_email}` | The customer's email, or `---` | Both |
| `{customer_phone}` | The customer's phone, or `---` | Both |
| `{booking_type}` | The booking type name | Both |
| `{booking_date}` | The booking date, in the CRM's date format | Both |
| `{booking_time}` | The start and end time | Both |
| `{booking_status}` | The booking's status, e.g. `Confirmed` | Both |
| `{booking_url}` | A link to the booking in **Bookings → Bookings** (staff login required) | Both |
| `{cancel_reason}` | The cancellation reason, or `---` | Booking Cancelled By Customer |
