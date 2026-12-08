<!-- The pictures in guide/ are real app screens, rendered from the app's
     source by `node tool/screenshots/render.mjs`. Re-run it after UI changes
     and copy guide/ and this file to the public repository. -->

# Using MyMec

<p align="center">
  <img src="guide/hero.webp" alt="MyMec's garage, a vehicle's service plan, and its history" width="760">
</p>

MyMec keeps each vehicle's service plan, odometer, and work history on your
phone and tells you what needs doing before it is due. This guide walks
through the app from the first launch to exporting a service record.

- [First launch](#first-launch)
- [Add a vehicle](#add-a-vehicle)
- [Your garage](#your-garage)
- [A vehicle's service plan](#a-vehicles-service-plan)
- [Logging and managing a service](#logging-and-managing-a-service)
- [Bundles](#bundles)
- [History and PDF records](#history-and-pdf-records)
- [Reminders](#reminders)
- [Settings, cloud backup, and themes](#settings-cloud-backup-and-themes)
- [Trash](#trash)
- [Tips](#tips)

## First launch

<p align="center">
  <img src="guide/welcome.webp" alt="The three welcome pages" width="780">
</p>

MyMec first asks which age group you are in: under 13, 13–17, or 18 or
older. MyMec is for people 13 and older; under 13 cannot continue. For
13–17, a parent or guardian reads and accepts the Terms for them. Everyone
else accepts the Terms for themselves. There is a separate box, unticked, for
sharing error reports.

After that, three short pages introduce the app: what it does, what the
colored dots mean, and how reminders work. On the last page, **Turn on
reminders** asks for notification permission. You can skip the tour and
replay it any time from **Settings › Replay welcome tour**. Cloud backup is
offered last and stays off unless you turn it on (for 13–17, a parent or
guardian decides).

## Add a vehicle

<p align="center">
  <img src="guide/add-vehicle.webp" alt="The Add tab, before and after choosing a model" width="560">
</p>

Open the **Add** tab. Tap **Year**, then pick the make and the model from
the built-in catalog (it works offline): each choice opens the next. The
drawing at the top shows the vehicle as your garage will, and **Look**
changes its drawing and paint. Once the model is set, enter the current
**odometer** (miles or kilometers) and, if you like, the trim (the menu
beside it lists common ones), a nickname, and the VIN, then tap **Add to
garage**. **Edit vehicle** (the ••• menu) changes any of it later.

When you save, MyMec sets up a service plan of 16 common services with
intervals at the sooner end of typical guidance. Differential and transfer
case fluid start paused on vehicles that may not have them; turn them on if
yours does.

## Your garage

<p align="center">
  <img src="guide/garage.webp" alt="The garage, with numbered notes" width="640">
</p>

The garage lists every vehicle with its mileage and how much it is driven.
Each card shows **colored dots** for what is due:

| Dot | Meaning |
|---|---|
| Red, filled | Overdue |
| Amber, filled | Due soon |
| Ring | Coming up |
| Green check | Nothing due |

The card at the top counts everything that needs attention across the
garage; tap it for the **reminder center**, which groups what is due by
vehicle. Tap a vehicle to open it.

On a big screen (a foldable phone opened up, iPhone Duo opened up, an iPad,
or a large Android screen) the garage stays in a sidebar and the vehicle you
tap opens beside it, so you can go from car to car in one tap; it stays on
the same tab (Services, Bundles, or History) as you move. **Add vehicle** and
**Trash** open there too, from the capsule at the foot of the sidebar.

<p align="center">
  <img src="guide/foldable.webp" alt="A foldable phone unfolded, and half open with the two sides meeting at the fold" width="760">
</p>

When a foldable phone or iPhone Duo is half open, the two sides meet at the
fold: the vehicles on one side, the vehicle you picked on the other. On the
Duo's outer display, the tabs sit in the side bar under the time.

## A vehicle's service plan

<p align="center">
  <img src="guide/vehicle.webp" alt="A vehicle's Services tab, with numbered notes" width="640">
</p>

The top of the page shows the odometer and the miles driven each month.
**Update the odometer** every so often with the pencil: MyMec learns how much
you drive from your readings, so it can tell when a service comes due between
them.

A service with a mileage interval is due by **mileage**, measured against an
odometer MyMec estimates from how much you drive, so its reminders arrive when
the miles do. A service with only months is due by **date**, and a mileage
service goes by its months until there are enough readings to estimate your
driving. Each row shows when it is due, a bar for how far along the interval
you are, and the miles left. Services are grouped by what needs doing first: overdue, due
soon, coming up, and healthy, followed by snoozed and paused ones.

The bar at the bottom logs a service or adds a **custom service** of your
own: its name, a category, how often it repeats, and how early to remind
you.

## Your vehicle's look

<p align="center">
  <img src="guide/look.webp" alt="Choosing a vehicle's look and paint, with numbered notes" width="640">
</p>

Every vehicle is drawn as a pixel-art side view. MyMec picks one from the
make and model when you add it, so many popular models get their own
drawing, and a few have a hidden one of their own. To change it, open the
vehicle's **•••** menu, choose **Edit vehicle**, and pick a look and a paint.

## Logging and managing a service

<p align="center">
  <img src="guide/service.webp" alt="A service's options, with numbered notes" width="640">
</p>

Tap any service to see when it is due, when it was last done, and its
interval. From here you can:

- **Log service** to mark it done, with the date, odometer, cost, and the
  shop (or DIY), plus parts, labor, and notes.
- **Log past** to add a visit you did before.
- **Schedule** to change the interval in months and miles, and how early to
  be reminded.
- **Snooze** to be reminded later, or **Skip** a cycle you don't need.
- **Pause** a service you don't want tracked, or delete it.

<p align="center">
  <img src="guide/log-service.webp" alt="Choosing which service to log, and a new custom service" width="560">
</p>

## Bundles

<p align="center">
  <img src="guide/bundles.webp" alt="A bundle, the item browser, and adding a part" width="780">
</p>

A **bundle** groups several things you'll do or buy at once: a trip to the
shop for an oil change, an alignment, and a tire balance; a brake job; or
upgrades you're planning.

- On the **Bundles** tab, tap **New bundle** and name it. Then add its
  items: **search** for anything, or browse by group (Shop work, Engine,
  Brakes, Exterior, Interior, and more) down to the exact item. Your own
  services are listed first, and anything else can be added as you type it.
- Give each item a price and, for parts, how many and where they're from.
- Tap an item's icon as it moves along. Work goes from **To do** to
  **Done**; parts go **Planned**, **Ordered**, **Arrived**, then
  **Installed**. Each step has its own section, so you can see at a glance
  what is still to order, what has arrived, and what is already on the
  vehicle.
- Forgot to tick something off? Tap the item and pick its step: the date
  starts as today, and you can change it to the day it really happened.
  Tap the item itself to edit, move, or remove it.
- The tab shows what you've spent and what's still to buy or do. Bundles are
  grouped as in progress, planned (nothing started yet), and done.
- When the last item is done, MyMec offers to add the bundle to **History**
  as one entry, with its items and total cost filled in. Items that are one
  of your services (an oil change, say) count as done, so their reminders
  start over.
- **Use again** starts the same bundle over for the next visit, with its
  items and prices and nothing checked off. Changed something after it went
  to History? **Update history** brings the entry up to date.

## History and PDF records

<p align="center">
  <img src="guide/history.webp" alt="The History tab, with numbered notes" width="640">
</p>

Switch to **History** to see every visit, grouped by year with its count and
cost. The summary shows how many services, how much you spent, and how long
since the last one, with a bar for each of the last 12 months. Filter by
service and date range; the summary follows the filter. Tap an entry to edit
it, or use **Add history** to enter older records.

<p align="center">
  <img src="guide/pdf.webp" alt="The PDF export options and an exported page" width="560">
</p>

Tap **Export PDF** to export what the filter shows as a service record to
print, email, or hand over when you sell. **Full** includes everything, and
**No prices** leaves out what you paid. **Custom** lets you choose what each
entry includes (odometer, cost, shop or DIY, notes, parts and labor) and
which sections to add (VIN and odometer, totals by service, and the current
service plan). **Preview** shows every page as it will print (pinch to
zoom); then **Save** it to your files or **Share** it.

## Reminders

<p align="center">
  <img src="guide/reminders.webp" alt="The reminder center and the reminders welcome page" width="560">
</p>

With notifications on, MyMec reminds you before a service is due, on the day
it is due, and twice while it is overdue (after a week and after three
weeks). Services coming due around the same time are gathered into one
notification, so you hear from MyMec at most every other day, in the morning.
Only the services that matter most remind you: oil changes, brakes and brake
fluid, coolant, transmission, and the timing belt. Everything else stays on
your service list without a notification; turn off **Settings › Important
services only** to be reminded about every service. Reminders are scheduled
on your phone; nothing is sent to a server. Tapping one opens the vehicle it
is about. Use **Settings › Send a test reminder** to check they come through.

## Settings, cloud backup, and themes

<p align="center">
  <img src="guide/settings.webp" alt="Settings and cloud backup" width="560">
</p>

Open **Settings** from the garage (top right):

- **Appearance:** System, Light, or Dark. Android and iOS 18–25 also offer a
  **liquid glass** setting for the app's custom surfaces. On iOS 26 and later,
  Apple controls follow the system appearance and accessibility settings, so
  there is no separate glass switch.
- **Reminders:** notification status, and a test reminder.
- **Cloud backup** (optional): keeps your garage in sync across your devices
  with a 16-digit account code. Your garage is encrypted on your phone before
  it is uploaded, so no one else can read it, and there is no email or
  password. Keep the code safe: it cannot be recovered. **Devices** lists
  the phones using the code by an anonymous name ("Amber Otter") and lets
  you remove one. A code works on up to five phones; a new phone replaces the
  one that synced longest ago.
- **App lock:** require Face ID, a fingerprint, or your passcode to open the
  app.
- **Privacy:** **Share error reports** is off until you turn it on. When it
  is on, MyMec sends reports of errors and slow screens (the screen, your
  phone model, and app version, never your garage data or account code) so
  they can be fixed. Turn it off and nothing more is recorded or sent. For
  13–17, a parent or guardian turns it on.
- **Backup:** export your whole garage to a `.mymec` file, or restore one.
  Before a restore replaces your data, MyMec keeps a safety copy.

<p align="center">
  <img src="guide/themes.webp" alt="The light theme" width="560">
</p>

On Android, the app picks up your wallpaper's colors.

## Trash

<p align="center">
  <img src="guide/trash.webp" alt="The Trash tab" width="300">
</p>

Removing a vehicle moves it to the **Trash** for 3 days, with its reminders
turned off. Restore it from there, or delete it permanently right away.

## Tips

- Update the odometer when you fill up or every couple of weeks. The more
  readings MyMec has, the better it predicts mileage-based services.
- Add your past service records once: the history, spend totals, and due
  dates all get more accurate.
- Export a `.mymec` backup before you switch phones, or turn on cloud backup.
- Questions or ideas? Open an issue in this repository or email
  help@bosstudio.org.
