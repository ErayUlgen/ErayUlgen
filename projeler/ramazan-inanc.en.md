[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) / Kodpit Teknoloji · Software engineering internship  ·  [Türkçe](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/ramazan-inanc.md) · **English**

# Ramazan İnanç Hair Art Studio

**Online booking and salon scheduling in Denizli**

During my internship at Kodpit, I built a booking system for Ramazan İnanç Hair Art Studio. Clients can choose a service, stylist and time without creating an account. Staff manage requests, daily appointments and the waiting list from one dashboard.

![Booking flow from service selection through confirmation](../gorseller/ramazan-inanc/randevu.jpg)

## Which services fit a time slot?

A haircut takes 60 minutes. A haircut and beard styling take 75. If the stylist is free from 2 to 3 p.m., only the haircut fits. I used the service duration and the stylist’s calendar together to determine which times to offer.

![Hair and beard services with prices and durations](../gorseller/ramazan-inanc/hizmet.jpg)

*The service list shows duration and price before the client makes a choice. Screenshots are from development.*

Clients can pick a stylist or choose the first available one. If the day is full, they can look for the next available date.

![Available times for a 60-minute haircut on the selected day](../gorseller/ramazan-inanc/takvim.jpg)

## Two people book the same slot

Two browsers can display the same 2 p.m. appointment. I sent two online requests for the same stylist and time simultaneously and checked that PostgreSQL stored only one booking. Staff can still make deliberate exceptions when entering appointments manually.

## Filling a cancellation

The salon sees waiting list entries that match the service duration, preferred stylist and client availability. When staff make an offer, the system holds the slot for **15 minutes**. Accepting the link confirms the appointment. If the offer expires, the slot reopens and the client stays on the list.

## Test results

**13 of 13 tests passed.** Eight scheduling tests cover service duration, breaks and start times. Five PostgreSQL tests check concurrent updates. When two clients requested the same stylist and time online, the database stored one appointment.

**Technologies** · TypeScript, React, Vite, NestJS, Prisma, PostgreSQL, Jest, Playwright

[← All projects](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) · [Test details](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.en.md) · [AI-Powered Life Coach →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/yasam-kocu.en.md)
