# PoshPolysh Booking

Static booking-request page for **PoshPolysh** (@poshpolysh), private nail tech specializing in acrylics, Scarborough / Victoria Park area.

**Powered by ReplyVend** — DM-to-sale booking for small businesses. PoshPolysh is the pilot client; the customer-facing page keeps PoshPolysh branding primary, with a Powered by ReplyVend badge in the footer.

Customers pick a service, length, art tier, date and time, get an estimated total, and send the ready-made booking request via Instagram DM. There is no backend and no payment on this page. A deposit to secure the appointment is confirmed in DM.

## How availability works (important)

GitHub Pages is static hosting. That means:

- Customers see the availability published in [`availability.json`](availability.json) in this repo.
- The **Owner: edit availability** editor on the page saves changes in `localStorage` on that device only, so Cleo can preview her week on her phone.
- Editor changes do **not** auto-publish to customers. To publish, export the availability JSON/code from the editor and update `availability.json` in this repo (Basit/Dolly can do this, or Cleo can export and send it over).
- Default template is Tue-Sat, 10:00 AM-6:00 PM start times, to be confirmed by PoshPolysh.

## Menu

- Full sets: Short $30 / Medium $35 / Long $40 / X-Long $45
- Fill-ins: Short $20 / Medium $25 / Long $30 / X-Long $35
- Art tiers (assumed add-on, estimate confirmed by PoshPolysh): Tier 1 $25, Tier 2 $30, Tier 3 $35, Tier 4 $45+ (starting at)
- Toes: acrylic $20-25, gel polish $10
- Lengths: short 0-2, medium 3-4, long 5-7, x-long 8-10

## Next steps to a real bridge

1. Confirm prices, tier add-on rule, deposit, hours, and cancellation policy with PoshPolysh.
2. Put the live link in the @poshpolysh bio.
3. Later: official Instagram Messaging API / WhatsApp Business API for in-DM auto-replies. Never password sharing or unofficial automation.
