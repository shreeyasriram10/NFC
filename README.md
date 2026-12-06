# NFC SmartID — Campus Identity & Attendance Prototype

A single-file web prototype of a contactless campus ID system: NFC tap-in attendance, access zones, a dining wallet and admin dashboards, all running in the browser.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Web NFC](https://img.shields.io/badge/Web_NFC-API-4285F4?style=flat-square)

## Overview
Built to explore how one tap of a student ID could handle attendance, building access and canteen payments. There is no backend: state is seeded with demo data and saved to `localStorage`, so it is a **front-end prototype**, not a production system.

## Features
- Role-based demo sign-in (admin, faculty, student). Demo credentials are pre-filled and checked client-side only
- Real NFC reading through the Web NFC API (`NDEFReader`) on Chrome for Android. Other browsers get emulated taps
- Student directory, class sessions and an attendance ledger
- Campus map of access-control zones with simulated turnstile entries and a "rush hour" simulation
- Dining terminal with wallet balances and recent transactions (simulated, no real payments)
- 3D ID-card studio, an NFC tag-programmer form, an audit trail and an SVG check-in chart
- Light/dark theme. SHA-256 hashing via Web Crypto for demo tokens

Note: the QR code on cards is drawn from a hash of the data. It looks like a QR code but is not a scannable one.

## Run
Open `nfc-smartid.html` in a browser. To try real NFC reading, serve it over HTTPS and open it in Chrome on an Android phone with NFC turned on. Clear the `smartid` key in `localStorage` to reset the demo data.

## Roadmap
- Backend API and database in place of `localStorage`, with real authentication
- Standards-compliant QR generation and NFC tag writing
- Split the ~5,800-line file into modules

Built by [Shreeya S](https://github.com/shreeyasriram10). License: not yet specified.
