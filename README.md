# fssai-ckecker
Lightweight single-file web app to track FSSAI license expiry. Shows status, alerts and WhatsApp reminders in Hinglish, English and Hindi. No backend, data stays in your browser.
# FSSAI License Expiry Checker

![HTML5](https://img.shields.io/badge/HTML5-single%20file-e34f26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![No backend](https://img.shields.io/badge/backend-none-15803d)
![License](https://img.shields.io/badge/license-MIT-blue)

A lightweight web app that helps food businesses in India keep track of their FSSAI licenses. Enter a license number and its expiry date, and the app shows whether the license is valid, expiring soon or already expired, raises alerts ahead of time and can send a reminder on WhatsApp.

The whole project is a single HTML file. There is nothing to install, no build step and no server.

## Table of contents

- [Features](#features)
- [Demo](#demo)
- [Getting started](#getting-started)
- [How it works](#how-it-works)
- [Languages](#languages)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- **Expiry status at a glance.** Every license is marked as Valid, Expiry near, Expiring soon, Very soon, Expires today or Expired, with the number of days left.
- **Early alerts.** Alert banners appear for any license expiring within 90 days, and turn more urgent at 30 and 7 days.
- **WhatsApp reminders.** Add a WhatsApp number and send a ready-made alert message in one tap.
- **Browser notifications.** Optional desktop and mobile notifications for licenses that need attention.
- **Multiple licenses.** Track as many licenses as you need, sorted by the nearest expiry date.
- **Summary numbers.** Total, valid, expiring within 90 days and expired counts at the top of the list.
- **Three languages.** Hinglish, English and Hindi, switchable from the header.
- **Input validation.** 14-digit license number, valid Indian mobile number format and duplicate detection.
- **Responsive and theme aware.** Works on phones and desktops, and follows the system light or dark mode.
- **Private by design.** All data stays in your browser through `localStorage`.

## Demo

Add a screenshot or a live link here once the project is hosted.

```
![App screenshot](docs/screenshot.png)
```

Live demo: `https://your-username.github.io/fssai-license-checker/`

## Getting started

### Option 1: open the file

1. Download or clone the repository.
2. Open `index.html` in any modern browser.

```bash
git clone https://github.com/your-username/fssai-license-checker.git
cd fssai-license-checker
```

### Option 2: host it on GitHub Pages

1. Rename `fssai-checker.html` to `index.html` and push it to your repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose the branch (for example `main`) and the root folder.
4. Save. Your site will be available at `https://your-username.github.io/<repository-name>/`.

Browser notifications need a secure context, so use the GitHub Pages link (HTTPS) or `localhost` rather than opening the file directly if you want to use them.

## How it works

1. Enter the business name, the 14-digit FSSAI license number and the expiry date printed on the certificate. A WhatsApp number is optional.
2. Press **Check and save**. The status is shown right under the form and the license is added to the list.
3. The app calculates the days left from today's date and assigns a status:

| Days left | Status | Colour |
| --- | --- | --- |
| More than 90 | Valid | Green |
| 31 to 90 | Expiry near | Amber |
| 8 to 30 | Expiring soon | Amber |
| 1 to 7 | Very soon | Red |
| 0 | Expires today | Red |
| Below 0 | Expired | Red |

4. Licenses with an amber or red status appear in the alert banner at the top of the list.
5. If a WhatsApp number was provided, the **Alert** button opens WhatsApp with a pre-filled message. The number is treated as an Indian number and `91` is added automatically.

### WhatsApp message format

The message contains the business name, license number, expiry date, status and the number of days left, in the language currently selected.

## Languages

| Code | Language |
| --- | --- |
| `hl` | Hinglish (default) |
| `en` | English |
| `hi` | Hindi (Devanagari) |

The choice is stored in `localStorage` and restored on the next visit. Translations live in the `translations` array in the script. Each row is `[Hinglish, English, Hindi]`, and the Hinglish text is used as the lookup key. To add a language, extend the `strings` object, add a column to each row and add an option to the language selector.

## Project structure

```
.
├── index.html     # the whole app: markup, styles and script
└── README.md
```

Inside the HTML file:

| Section | Purpose |
| --- | --- |
| `<style>` | Layout, colours, dark mode tokens and responsive rules |
| Translations | Hinglish, English and Hindi strings |
| Helpers | Date maths, escaping and formatting |
| Status logic | `getStatus()` maps days left to a status |
| Rendering | `renderLicenses()` builds the list, summary and alerts |
| Form handling | `handleAdd()` validates and saves a license |
| Notifications | Permission request and alert notifications |

### Data and storage

| Key | Content |
| --- | --- |
| `fssai-items` | Saved licenses (id, name, number, expiry date, phone) |
| `fssai-phone` | Last WhatsApp number used, to prefill the form |
| `fssai-lang` | Selected language |

Clearing the site data in your browser removes everything the app has stored.

## Limitations

- **No official lookup.** The app does not fetch details from the FSSAI database. FSSAI does not offer a public lookup API, so the expiry date must be entered from the certificate. To verify a license, use the official portal at [foscos.fssai.gov.in](https://foscos.fssai.gov.in).
- **WhatsApp is semi-automatic.** The app opens a WhatsApp chat with the message prepared, and you press send. Fully automatic messages need the WhatsApp Business API and a backend server.
- **Alerts run while the page is open.** Notifications are shown when the page loads or a license is added. There is no background service, so a closed browser will not send reminders.
- **Data is local to one browser.** Licenses are not synced across devices.
- **Fonts need internet.** Public Sans and Noto Sans Devanagari load from Google Fonts, with system fonts as a fallback when offline.

## Roadmap

- [ ] Export and import licenses as CSV
- [ ] Scheduled reminders through a small backend and the WhatsApp Business API
- [ ] Optional business-name lookup through a verification API
- [ ] Installable PWA with offline support
- [ ] Edit an existing license
- [ ] Add more languages

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/short-description`.
3. Make your changes and test them in a browser.
4. Commit with a clear message and push the branch.
5. Open a pull request describing what changed and why.

For bigger changes, please open an issue first so the idea can be discussed.

## Disclaimer

This project is independent and is not affiliated with, endorsed by or an official part of the Food Safety and Standards Authority of India (FSSAI). The status shown by the app is calculated only from the expiry date entered by the user. Always confirm license validity, renewal deadlines and late fees on the official FSSAI portal.

## License

Released under the MIT License. Add a `LICENSE` file to the repository with the full text, and replace the placeholder name and links in this README with your own.
