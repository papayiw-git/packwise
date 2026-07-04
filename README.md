# Packwise

[ภาษาไทย](README.th.md)

Packwise is a mobile-first packing-list prototype for travel planning. Enter a destination, travel dates, and activities, then the app builds a grouped checklist from built-in weather sample data and activity rules. It is designed as a PWA handoff and runs as a self-contained Design Component in the browser.

> Internal idea key: PackListSmart. The product name used in the UI and repository is Packwise.

## What Works

- Three-step onboarding for the packing workflow.
- Mock login and registration with local state persistence.
- Dashboard with next-trip progress, saved trips, templates, and empty state.
- Trip creation flow for destination, dates, activities, and checklist preview.
- Checklist grouped by documents, clothing, weather gear, toiletries, electronics, activities, and custom additions.
- Item check-off, custom item entry, trip editing, and reusable template saving.
- Thai and English UI toggle.
- Celsius and Fahrenheit setting.
- Mock pre-trip reminder toggle and test notification toast.
- Empty state and 404 style error state.

## Weather Logic

This prototype does not call a live weather API. `Packwise.dc.html` includes a local destination dataset for Chiang Mai, Phuket, Tokyo, Bangkok, Pai, Koh Samui, Osaka, plus a mild fallback for other destinations. The generator adjusts the checklist for cold weather, cool weather, heat, rain chance, international trips, and activities such as beach, hiking, city, business, camping, and food trips.

## Screenshots

![Packwise design overview](screenshots/packwise-design-overview.png)

| App screen | Alternate direction |
| --- | --- |
| ![Packwise onboarding](screenshots/packwise-onboarding.png) | ![Packwise sunset overview](screenshots/packwise-design-overview-sunset.png) |

## Files

- `Packwise.dc.html` contains the working prototype, UI, local data, and app logic.
- `Packwise Overview.dc.html` shows the multi-screen design overview.
- `support.js` is the Design Component runtime.
- `screenshots/` contains app-prefixed screenshots for documentation.

## Run Locally

Open `Packwise.dc.html` in a modern browser. No build step is required.

The prototype stores trips, templates, language, temperature unit, reminder preference, and mock user details in `localStorage`.

## Handoff Notes

- Replace the local `DEST` lookup with a real forecast service before production use.
- Replace mock auth with a real account store.
- Add a web app manifest and service worker for installability and real reminders.
- Keep the current checklist generator rules as a starting point for the production packing engine.

## Limitations

- Weather data is local sample data, not a live forecast.
- Authentication and notifications are mocked.
- Reminder scheduling and push delivery are not implemented.
- The layout is tuned for a 390px mobile frame, with responsive scaling for wider screens.
