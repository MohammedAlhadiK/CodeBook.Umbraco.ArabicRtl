# Arabic (RTL) for the Umbraco backoffice

Makes the Umbraco backoffice usable in Arabic: a right-to-left layout, the backoffice's own text in Arabic, and a
font that renders Arabic properly.

Built and tested on Umbraco 19.

![The content section in Arabic, laid out right-to-left](screenshots/01-content-arabic.png)

## Demo video

It plays here without sound. To hear the voice that explains each step, [download the MP4](https://github.com/MohammedAlhadiK/CodeBook.Umbraco.ArabicRtl/raw/main/video/demo.mp4) (1:13).

![Demo video of the Arabic backoffice](video/demo.webp)

## What it does

When a user's UI language is Arabic:

- **Right-to-left layout.** The whole backoffice switches to right-to-left: the section sidebar moves to the
  right, sidebar dialogs slide in from the left, and forms, toolbars and menus are mirrored. Umbraco's
  components are styled for left-to-right only (margins, paddings, rounded corners, badges and buttons pinned to
  the left), so the package mirrors their styles while the backoffice is in Arabic: spacing, corners, menus,
  sliders, tables and arrow icons all sit on the correct side.
  Users with any other language keep the normal left-to-right layout. Several users can each use their own language.
- **English content reads correctly.** Document names, descriptions, block labels and rich text are often in
  English. Each text takes its direction from its own language, so punctuation stays where it belongs
  ("page will be used." instead of ".page will be used") while the layout stays right-to-left. Code editors stay
  left-to-right.
- **Complete Arabic translation.** Umbraco's own Arabic dictionary leaves about 730 of its 2,850 terms in English.
  This package translates all of them, with correct Arabic plurals for counts (عنصر واحد، عنصرين، 3 عناصر، 11 عنصرًا).
- **Text Umbraco hard-codes in English.** Several hundred labels have no translation key, so no language pack can
  reach them: dashboards, the settings of every property editor, rich text toolbar settings, notifications. The
  package shows those in Arabic too. It matches whole labels in their own place and only changes what is displayed,
  so a page or folder that happens to be called "Packages" or "Tags" keeps its name.
- **Your own wording wins.** To change a term, register your own `localization` extension for the culture `ar` with
  `"weight": 0`; its terms replace this package's.
- **Arabic font.** Umbraco's font (Lato) has no Arabic letters. The package adds IBM Plex Sans Arabic for
  Arabic text only; Latin text keeps Lato. The font is served from the package itself, not from a CDN.
- **Resizable sidebar works in RTL.** Without a fix, Umbraco's sidebar divider measures from the left edge, so in
  right-to-left the sidebar takes most of the screen and dragging moves it the wrong way. The package corrects
  this for dragging, the arrow keys and the initial layout.
- **Login screen.** The login screen is mirrored too when the site's default UI language is Arabic (see below).

## Screenshots

The same page for a user working in Arabic (above) and for a user working in English, on the same site:

![The content section in English, unchanged](screenshots/02-content-english.png)

Settings:

![The settings section and health check in Arabic](screenshots/03-settings.png)

Users:

![The users section in Arabic](screenshots/04-users.png)

## Install

```bash
dotnet add package CodeBook.Umbraco.ArabicRtl
```

Then, for each user: **User profile → Edit → UI Culture → العربية**, and save.

To show the **login screen** in Arabic as well, set the site's default UI language in `appsettings.json`:

```json
{
  "Umbraco": {
    "CMS": {
      "Global": {
        "DefaultUILanguage": "ar"
      }
    }
  }
}
```

## Pricing

| Licence | Price | Covers |
|---|---|---|
| Single site | **$149 per year** | One production domain and all its subdomains, including staging |
| Agency | **$499 per year** | Up to 10 client sites |

**Launch offer:** the first 10 customers pay **$99** for the first year of a single-site licence.

Prices are in US dollars. Localhost is always free, so you can try everything before you buy. A licence includes the
updates released during the year. If you don't renew it, the package switches off and the backoffice goes back to plain
Umbraco.

To buy, or to ask about an invoice, a purchase order or more sites, email [mohammed.s.alhadik@gmail.com](mailto:mohammed.s.alhadik@gmail.com).

## Licence key

The package is commercial. **On localhost it works without a key**, so you can try it and develop with it freely.
On any other domain it needs a licence key.

Licences are yearly, per website: see the [current prices](#pricing).

**To buy a licence**, email [mohammed.s.alhadik@gmail.com](mailto:mohammed.s.alhadik@gmail.com) with the domains you want to
use it on. You receive a key by email; add it to `appsettings.json`
(or to an environment variable `ArabicRtl__LicenceKey`):

```json
{
  "ArabicRtl": {
    "LicenceKey": "ARTL1...."
  }
}
```

A key is issued for specific domains. A key for `example.com` also covers `www.example.com`; a key for
`*.example.com` covers `example.com` and all its subdomains (useful for staging sites).

The site's log shows the licence state at startup, for example
`Arabic RTL: licensed to <your company> for example.com`. On a domain the key does not cover, the package simply
stays off: the backoffice works exactly as plain Umbraco, and the browser console shows a short notice.

The key can be changed in `appsettings.json` while the site runs; it is picked up without a restart.

## Known limitations

- Names your team gave to things stay as written: pages, media, folders, document types, properties, tabs, data
  types, user groups and languages. Rename them in Umbraco to show them in Arabic.
- Developer-facing text stays as written: extension names and aliases in Extension Insights, and messages in the
  Log Viewer.
- The section name in the browser tab title can stay in English, because Umbraco builds it from untranslated names.
- **Webhooks** is kept as the English loanword, as in Umbraco's own Arabic dictionary.
- Packages from other vendors are translated only if they ship their own Arabic text.
- Content from outside the backoffice (for example the news dashboard fetched from umbraco.com) stays in English.
- A line that Umbraco builds by putting an English name in front of an Arabic phrase (for example
  "Test Admin لم يتم قفله" in the user details) is laid out left-to-right, so the name is shown on the left.
- Packages from other vendors are mirrored with the rest of the backoffice; one that positions its own elements
  from script may still place them for left-to-right.
- The licence is checked against the host name of each request. If your site sits behind a proxy that changes the
  `Host` header, include the host name the site itself receives in your licence.

## Help and bug reports

Please open an issue at [github.com/MohammedAlhadiK/CodeBook.Umbraco.ArabicRtl/issues](https://github.com/MohammedAlhadiK/CodeBook.Umbraco.ArabicRtl/issues).

## Licence

Commercial software: a paid licence is required to use it on any domain other than localhost.
See the [licence terms](https://github.com/MohammedAlhadiK/CodeBook.Umbraco.ArabicRtl/blob/main/LICENSE).

The bundled font IBM Plex Sans Arabic is © IBM Corp., under the SIL Open Font License 1.1
(`fonts/IBMPlexSansArabic-OFL.txt`); it is not covered by the commercial licence.
