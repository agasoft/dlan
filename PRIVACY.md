# Dlan – politika privatnosti

Poslednja izmena: 19. decembar 2026.

Dlan je početni ekran (launcher) za Android, napravljen pre svega za slepe i slabovide korisnike. Ovaj dokument objašnjava koje podatke Dlan koristi i šta se sa njima dešava.

## Ukratko

- Dlan **ne šalje ništa autoru** i nema naloga, oglasa ni analitike.
- Internet koriste **samo odeljci Vreme i Vesti** na ekranu Danas, i to samo ako ih sami uključite: Vreme servisu Open-Meteo šalje koordinate grada koji ste izabrali, a Vesti preuzimaju naslove sa sajta koji ste izabrali. Ništa drugo ne napušta telefon.

## Koje podatke Dlan koristi i zašto

- **Spisak instaliranih aplikacija.** Dlan mora da zna koje aplikacije imate, da bi ih prikazao, pretraživao i (ako to izaberete) sam razvrstao u fascikle. Spisak se ne čuva nigde osim na telefonu.
- **Vaš raspored.** Fascikle, polica, preimenovane aplikacije, prečice i vidžeti čuvaju se u memoriji aplikacije na telefonu. Uz njih se čuvaju i male ikonice aplikacija, da bi aplikacija koja još nije instalirana (npr. na novom telefonu) imala svoju ikonicu.
- **Nedavno otvarane aplikacije.** Pamti se poslednjih nekoliko aplikacija otvorenih iz Dlana, samo na telefonu. Prikaz možete isključiti u podešavanjima.
- **Broj nepročitanih obaveštenja.** Neke aplikacije same javljaju launcheru broj nepročitanih poruka (sistemska poruka BADGE_COUNT_UPDATE). Dlan pamti samo taj broj i paket aplikacije, da bi ga prikazao i izgovorio.
- **Brojevi iz obaveštenja (samo ako ih uključite).** Neke aplikacije (npr. Google Poruke i Telefon) ne javljaju broj nepročitanih. Za njih u Podešavanjima Dlana možete sami dozvoliti pristup obaveštenjima. Tada Dlan za svaku aplikaciju samo broji koliko obaveštenja ima. Dlan **ne čita i ne čuva sadržaj obaveštenja** (naslov, tekst, pošiljaoca) i ništa ne šalje. Pristup možete isključiti bilo kad u podešavanjima telefona.
- **Prečice i vidžeti.** Prikazuju se pomoću sistema Android; njihov sadržaj daje sama aplikacija kojoj pripadaju.
- **Kalendar (samo ako ga uključite).** Na ekranu Danas Dlan može da prikaže događaje za danas i sutra iz kalendara na telefonu (uključujući Google kalendar). Za to traži dozvolu za kalendar tek kad uključite taj odeljak. Događaji se samo čitaju i prikazuju; Dlan ih ne čuva, ne menja i ništa ne šalje.
- **Vreme (samo ako ga uključite).** Grad birate sami, pretragom po nazivu; Dlan ne koristi lokaciju telefona. Naziv koji ukucate pri pretrazi i, posle izbora, koordinate tog grada šalju se servisu Open-Meteo (open-meteo.com), najviše jednom u 30 minuta i samo dok je ekran Danas prikazan. Kao i svaki internet servis, Open-Meteo pri tome vidi i IP adresu telefona. Prognoza se čuva samo na telefonu. Open-Meteo ne traži nalog; njegova pravila privatnosti su na open-meteo.com.
- **Vesti (samo ako ih uključite).** Dlan preuzima najnovije naslove direktno sa sajta čiju ste adresu sami uneli, najviše jednom u 30 minuta i samo dok je ekran Danas prikazan. Taj sajt pri tome vidi IP adresu telefona i da ga je pozvao Dlan, kao kad bilo koja aplikacija za vesti preuzima feed. Ništa se ne šalje osim samog zahteva za feed. Vest koju otvorite otvara se u aplikaciji Čitač vesti (ako je instalirana) ili u pregledaču.
- **Brze beleške** na ekranu Danas čuvaju se samo na telefonu, zajedno sa rasporedom, i ulaze u rezervnu kopiju Dlana.
- **Sledeći alarm i stanje baterije** na ekranu Danas čitaju se iz sistema, samo za prikaz.
- **Korišćenje aplikacija (samo ako to izaberete).** Kad uključite „Sve aplikacije na početnim ekranima“ i izaberete redosled po korišćenju, Dlan jednom pročita koliko ste koju aplikaciju koristili u poslednjih 30 dana, da bi ih tim redom poređao. Za to je potreban „Pristup korišćenju“, koji sami uključujete u podešavanjima telefona. Ti podaci se samo čitaju na telefonu, ne čuvaju se i nikud se ne šalju.

## Rezervne kopije

- **Ručna rezervna kopija** pravi se samo kad je vi pokrenete, u fajl i na mesto koje sami izaberete (telefon, Google Disk ili drugo).
- **Automatska rezervna kopija Androida:** ako je na telefonu uključena, Android čuva podešavanja i raspored Dlana na vašem Google nalogu i vraća ih kad Dlan instalirate na novom telefonu. To radi Google, po podešavanjima vašeg telefona; autor Dlana te podatke ne vidi.
- **Uvoz iz Microsoft Launcher-a** čita samo fajl koji sami izaberete.

## Dozvole

- **Pristup obaveštenjima** – samo ako ga sami uključite, za brojeve nepročitanih (vidi gore).
- **Čitanje kalendara** – samo ako uključite odeljak Kalendar na ekranu Danas (vidi gore).
- **Pristup korišćenju** – samo ako izaberete redosled po korišćenju (vidi gore).
- **Internet** – samo za odeljke Vreme i Vesti na ekranu Danas, ako ih uključite (vidi gore).
- **Zahtev za deinstaliranje aplikacija** – za radnju „Deinstaliraj“; sistem uvek traži vašu potvrdu.
- **Otvaranje panela sa obaveštenjima** – za pokret prevlačenja nadole po početnom ekranu.

## Deca

Dlan nije namenjen posebno deci i ne prikuplja podatke ni od koga.

## Kontakt

Pitanja i predlozi: agasoft@gmail.com

---

# Dlan – Privacy policy

Last updated: December 19, 2026.

Dlan is a home screen (launcher) for Android, made first of all for blind and low-vision users.

## In short

- Dlan **sends nothing to the author** and has no account, ads or analytics.
- **Only the Weather and News sections** of the Today screen use the internet, and only if you turn them on: Weather sends the coordinates of the city you chose to Open-Meteo, and News downloads headlines from the site you chose. Nothing else leaves the phone.

## What Dlan uses and why

- **The list of installed apps**, to show and search them and, if you choose, to sort them into folders. It is kept only on the phone.
- **Your layout** (folders, dock, renamed apps, shortcuts, widgets) and small app icons, stored in the app's private storage, so an app that is not installed yet (for example on a new phone) still has its icon.
- **Recently opened apps** – the last few apps opened from Dlan, only on the phone. You can turn this off in settings.
- **Unread counts.** Some apps report their unread count to the launcher (the BADGE_COUNT_UPDATE broadcast). Dlan keeps only that number and the app's package name, to show and speak it.
- **Counts from notifications (only if you turn them on).** Some apps (for example Google Messages and Phone) do not report unread counts. For them you can allow notification access in Dlan settings. Dlan then only counts how many notifications each app has. Dlan **does not read or store notification content** (title, text, sender) and sends nothing anywhere. You can turn the access off at any time in your phone's settings.
- **Shortcuts and widgets** are shown through Android; their content comes from the app they belong to.
- **Calendar (only if you turn it on).** The Today screen can show today's and tomorrow's events from the calendars on your phone (including Google Calendar). Dlan asks for calendar permission only when you turn that section on. Events are only read and shown; Dlan does not store or change them and sends nothing anywhere.
- **Weather (only if you turn it on).** You choose the city yourself by searching for its name; Dlan does not use the phone's location. The name you type when searching and, once chosen, that city's coordinates are sent to Open-Meteo (open-meteo.com), at most every 30 minutes and only while the Today screen is shown. Like any internet service, Open-Meteo also sees the phone's IP address. The forecast is stored only on the phone. Open-Meteo needs no account; its privacy terms are at open-meteo.com.
- **News (only if you turn it on).** Dlan downloads the latest headlines straight from the site whose address you entered, at most every 30 minutes and only while the Today screen is shown. That site sees the phone's IP address and that Dlan made the request, as with any news app fetching a feed. Nothing is sent except the request for the feed itself. An article you open opens in the Čitač vesti (News Reader) app if it's installed, otherwise in the browser.
- **Quick notes** on the Today screen are stored only on the phone, together with the layout, and are included in the Dlan backup.
- **Next alarm and battery status** on the Today screen are read from the system, only to show them.
- **App usage (only if you choose it).** When you turn on “All apps on the home screens” and choose to order apps by usage, Dlan reads once how much you used each app in the last 30 days, to order them that way. This needs “Usage access”, which you turn on yourself in the phone's settings. The data is only read on the phone, not stored and not sent anywhere.

## Backups

- **Manual backup** is made only when you start it, to a file and place you choose.
- **Android Auto Backup:** if enabled on your phone, Android stores Dlan's settings and layout in your Google account and restores them when you install Dlan on a new phone. This is done by Google under your phone's settings; the author of Dlan cannot see this data.
- **Import from Microsoft Launcher** reads only the file you choose.

## Permissions

- **Notification access** – only if you turn it on, for unread counts (see above).
- **Read calendar** – only if you turn on the Calendar section of the Today screen (see above).
- **Usage access** – only if you choose to order apps by usage (see above).
- **Internet** – only for the Weather and News sections of the Today screen, if you turn them on (see above).
- **Request to uninstall apps** – for the "Uninstall" action; Android always asks you to confirm.
- **Expand the notification panel** – for the swipe-down gesture on the home screen.

## Children

Dlan is not directed at children and collects no data from anyone.

## Contact

Questions and suggestions: agasoft@gmail.com
