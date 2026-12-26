# Room Light Bill Calculator

A simple web app that calculates monthly electricity and water bills for
**6 rented rooms** and sends each tenant a ready-to-send WhatsApp bill
message.

Built for my mother, who rents out rooms and previously depended on me for
the monthly calculation. The app is designed so she only has to enter the
current meter reading — everything else is remembered.

## Features

- **Two PIN logins** — an admin login for full control (tenants, history,
  settings) and a simple login for everyday bill entry.
- **Saved previous readings** — the previous month's meter reading is stored,
  so only the current reading is entered each month.
- **Automatic calculation** — `(current − previous) × ₹10 per unit + water
  bill`, with the water bill entered once for all tenants.
- **WhatsApp bill message** — one tap opens the tenant's WhatsApp chat with
  the bill pre-filled in a clean format; just press Send.
- **Editable tenants** — tenant name and mobile number per room can be
  changed when a tenant moves.
- **History & payments** — past months' readings and bills are kept, with a
  "paid" marker per bill.
- **Hindi + English labels** — so it is easy to use for a non-technical
  operator.

## Tech

- Web app (HTML/CSS/JavaScript frontend with a small hosted backend and
  database for tenants, readings and bill history).
- WhatsApp deep links (`wa.me`) with URL-encoded pre-filled messages.

## Purpose

A real family problem solved with software: monthly tenant billing that used
to wait on me now takes my mother a few minutes, with no calculation errors.

> Source is hosted separately; a live demo is available on request.
