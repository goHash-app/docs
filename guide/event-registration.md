---
title: Event: Registration Setup
description: 
published: true
date: 2026-11-28T10:14:32.360Z
tags: 
editor: markdown
dateCreated: 2026-04-12T13:10:43.939Z
---

> Configure self-service event registrations in the portal so runners can sign up online while admins keep pricing, capacity, and payment rules under control.
{.is-info}

## 1. Choose the registration mode
Open **Runs & Events → Create or edit Event → Registration & Pricing** tab.

- **Registration** dropdown:
  - `None`: hide the form; only marketing content appears.
  - `Manual`: keep the legacy "contact us" instructions (no self-service form).
  - `Self-service`: enable the new registration form, ticket logic, and receipt uploads.
- **Group registrations** toggle: allow one organizer to submit multiple attendees in a single order. See [Group Registrations](./group-registrations.md) for attendee-level payment, partial balance, and cut-off rules.
- **Registration Edit Cut-off**: last date/time registrants can edit details with their secure link.

*(screenshot: registration tab showing mode, group toggle, edit cut-off)*

## 2. Set registration windows
- **Registration Opens / Closes** determine when the registration is open or closed. These obey the event timezone configured.
- When outside registration timeframe, the registration is automatically disabled and prevents new submissions while keeping existing registrations editable (until the edit cut-off).
- Pair windows with pricing phases so the correct ticket amount is selected automatically.

## 3. Define payment methods
Still on the Registration tab, configure the instructions runners will see after submission:

- Click **Add bank** to list bank-transfer details (account name, number, bank name, optional reference).
- Click **Add digital** for wallets like Touch 'n Go; capture label, recipient name, identifier (phone/email), and any notes.
- Reorder or remove lines as needed. The order shown here matches the order shown to registrants.
- These instructions power both the confirmation page and the emails sent with the edit link.

*(screenshot: payment method cards showing bank + digital entries)*

## 4. Configure capacity & ticket types
Switch to **Pricing & Add-ons**.

- **Capacity**: global attendee cap for the event. When reached, the form blocks new registrations.
- **Ticket Types**: represent your pricing tiers (e.g., Member, Guest, VIP). For each ticket type:
  - Choose `Fixed Price`, `Pricing Phases`, `Free`, or `Donation`.
  - For phased pricing, add rows (Early Bird, Standard, Late Entry) with start/end dates, price, and optional per-phase capacity limit.
  - For `Donation`, do not configure a ticket price. Each registrant enters a positive donation amount during registration. In group registrations, each attendee enters their own amount, so attendees can contribute different amounts.
  - Tie add-ons (shirts, meals, merch) to a ticket type when they’re required and included for free or optional at additional cost.
- **Currency & Timezone**: used across pricing calculations and window enforcement.

Donation ticket types are not free tickets. The entered donation amount is added to any paid add-ons, determines the registration total, and is used to calculate payment status and outstanding balance. A blank, zero, or invalid donation amount cannot be submitted.

Set a ticket type's overall capacity to **0** when it should be available for internal portal workflows but not selectable by public registrants. A zero-capacity ticket type remains visible to authorized portal users; it is omitted from public ticket-type responses. Use a positive capacity for a publicly available limited ticket, or leave capacity unlimited where appropriate. Zero-capacity pricing phases are not supported.

*(screenshot: pricing & add-ons tab with ticket phases + add-ons)*

## 5. Add-ons and included items
- Use **Available Add-ons** to collect add-ons and variant choices (shirt sizes, transport slots, merch bundles).
- Mark an add-on as **Required** + **Free** when it’s included in the ticket (e.g., included shirt) so fulfillment teams still get a size.
- Optional paid add-ons become separate order lines and can be toggled per attendee.

## 6. Configure event navigation

Use the event's **Navigation** editor to control the links shown across the public event pages.

- Built-in event destinations such as **Event Details**, **Who's Coming**, and **Registration** remain available.
- Add published Pages from the same kennel as event-specific navigation items.
- Set each linked Page's label, icon, enabled state, and order.
- Page content and the current public path are resolved from the linked Page, so edits to the Page remain reflected in the event.
- Disabled links and unpublished linked Pages are hidden from visitors while their event association is retained.

Keep navigation labels concise so the row remains usable on mobile. Linked Pages must be published and belong to the current kennel when added. Linking a Page to an event does not remove or change its normal standalone URL; the Page remains available there as well as through the event-specific path.

To add the event-specific version to the site's header menu, create a menu item with type **Internal URL** and enter the event path in this format: `/event/<event-slug>/<page-slug>`. Use the event's slug and the linked Page's slug, for example `/event/mh90/registration-faq`. Do not use the Page's standalone URL when you want the page to open inside the event shell.

## 7. Add a custom event waiver

To replace the default waiver shown during registration, open the event's **Settings** tab and enable **Custom Event Waiver**. Then open the **Content** tab and enter the copy in the **Custom Event Waiver** field below **Highlights**.

- The field is hidden while the setting is disabled.
- Leave it blank to use the default waiver, which includes the event and kennel names.
- Saved custom text is preserved when the setting is disabled, but registration uses the default until the setting is enabled again.
- Custom waiver text is shown to registrants as entered. Review the legal copy before saving.

## 8. Save, preview, and publish
1. Click **Save Event** to persist configuration.
2. Use **Open Event Page** to preview the public event—verify navigation, waiver copy, ticket phases, add-ons, and payment instructions.
3. Use **Open Event Dashboard** to watch early registrations and confirm receipts as they arrive.

## 9. Public workflow (what registrants see)
Once the steps above are complete:
- Registrants pick a ticket type (phase auto-selected based on today’s date), add attendees/add-ons, and submit.
- They receive a confirmation page + email with payment instructions and an edit link.
- Receipts are uploaded via the edit link and routed to admins for approval in the [Event Dashboard](./event-dashboard.md).

Share the public-facing instructions with runners if needed, but keep this page handy whenever you need to reconfigure registration rules mid-event.
