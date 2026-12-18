[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) / Kodpit Teknoloji · Software engineering internship  ·  [Türkçe](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/satir-backs.md) · **English**

# SATIR BACKS

**Restaurant website, menu and reservation requests**

Guests browse the menu and request a table. The restaurant team manages dishes, promotions and requests in one place. During my internship at Kodpit, I built the public pages with Next.js and set up the staff dashboard in Payload CMS.

![SATIR BACKS homepage with featured dishes and menu links](../gorseller/satir-backs/anasayfa.png)

## Updating the menu during service

Staff can change prices, photos and categories without waiting for a developer to edit the site.

![Restaurant menu with dish photos, names and prices](../gorseller/satir-backs/menu.png)

*Each featured dish links to the relevant section of the menu.*

## Requesting a table

Guests enter a party size, date, time and contact details. The team checks availability and confirms the reservation separately.

![Reservation form with fields for party size, date, time and contact details](../gorseller/satir-backs/rezervasyon.png)

## What if a guest taps Submit twice?

On a slow connection, the same request can reach the server twice. I made repeat submissions return the original booking reference. The form also keeps its contents after a connection error so the guest can try again without retyping everything.

## Test results

**Both the menu and reservation checks passed.** I verified editing permissions and submitted the same request twice. Both replies returned the same reference, and PostgreSQL stored one reservation.

**Technologies** · Next.js, React, TypeScript, Payload CMS, PostgreSQL

[← All projects](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) · [Test details](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.en.md) · [Ramazan İnanç Hair Art Studio →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/ramazan-inanc.en.md)
