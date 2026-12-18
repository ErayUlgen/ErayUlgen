[Eray Ülgen](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) / University project  ·  [Türkçe](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/shiftsync.md) · **English**

# ShiftSync

**Weekly schedules, shift swaps and time tracking**

Managers plan the week on a computer. Employees check their next shift and request swaps on their phones. I built the manager dashboard in React and the staff app in React Native with Expo.

![Part of a weekly schedule showing roles, hours and days](../gorseller/shiftsync/takvim.png)

*The screenshots use sample data for six employees and 36 shifts in a local environment.*

## Publishing a schedule

A manager can copy last week’s rota or start from a saved template. The dashboard separates published shifts, pending approvals and availability conflicts for the selected branch.

![Branch and week selectors, publishing status and planning tools](../gorseller/shiftsync/yayin.png)

<details>
<summary>See the full weekly schedule for all six employees</summary>

![Full weekly dashboard for a sample branch](../gorseller/shiftsync/plan.png)

</details>

## What happens if a swap fails halfway through?

Suppose someone wants to trade Tuesday morning for Friday evening. A colleague agrees and the manager makes the final decision.

1. I blocked duplicate requests for the same shift.
2. At approval time, the service checks that the request is still open and both employees are available.
3. I used Prisma to save both assignments and the approval in one PostgreSQL transaction. If any step fails, both employees keep their original shifts.

## Losing a connection

The app keeps the last downloaded schedule available for a limited time. A swap stays pending until the server confirms it.

## Test results

**28 of 28 attendance tests passed.** For a 9 a.m. shift, the app rejects a clock-in at 8:49 and accepts one at 8:50. The Jest tests cover both sides of that cutoff, duplicate clock-ins, expired QR codes and codes from another branch.

**Technologies** · TypeScript, React, React Native, Expo, NestJS, PostgreSQL, Prisma, Jest

[← All projects](https://github.com/ErayUlgen/ErayUlgen/blob/main/README.en.md) · [Test details](https://github.com/ErayUlgen/ErayUlgen/blob/main/testler.en.md) · [SATIR BACKS →](https://github.com/ErayUlgen/ErayUlgen/blob/main/projeler/satir-backs.en.md)
