[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) / Argede Bilişim Teknolojileri · Software engineering internship  ·  [Türkçe](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/masora.md) · **English**

# Masora

**QR ordering, shared carts and table service**

Three diners scan the QR code at their table and add dishes to the same cart from their phones. The kitchen gets one order. During my internship at Argede, I worked on the shared cart, the handover between diners and the way staff track each order.

![Masora floor plan showing tables in the dining room, on the terrace and in the garden](../gorseller/masora/salon.png)

*Drinks are ready at B3. The guests at T4 have asked for the bill. The floor team can see both updates on the same plan.*

## What diners see

<p align="center">
  <img src="../gorseller/masora/masa.png" width="31%" alt="Joining a table and handing over control of the order">
  <img src="../gorseller/masora/kontrol.png" width="31%" alt="Checking dishes, notes and the total before ordering">
  <img src="../gorseller/masora/gecmis.png" width="31%" alt="Order history with discounts and the table total">
</p>

*From left to right, joining a table, checking the order and viewing the order history. These screens show different sample orders.*

## Three problems with ordering together

**What if someone adds a drink while I’m typing “no onions”?**

An update from another phone used to refresh the cart and clear an unfinished note. I tied each draft to a stable cart item ID so it stays with the right dish as the cart changes.

**Who can send the order?**

One diner can offer to hand over control. Until the other person accepts, the original diner can still place the order. I used two browser sessions to check that both phones showed the same person in charge after the handover.

**What if the connection drops after I tap Order?**

The kitchen may already have the order even if the phone missed the confirmation. The app checks the status of the original request first. If it needs to try again, it keeps the same request ID to avoid sending a second order.

## Test results

**Seven scenarios passed on both Chromium and WebKit.** They cover shared carts, who can place the order and the full journey from joining a table by QR code to settling the bill. I updated a participant test to follow the current editing flow and reran it after the first attempt timed out.

**Technologies** · TypeScript, React, NestJS, PostgreSQL, Prisma, Socket.IO, Playwright

[← All projects](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) · [Test details](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.en.md) · [ShiftSync →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/shiftsync.en.md)
