# Kindred — Food Waste Rescue Chatbot

A mobile-friendly, bilingual (English/Hinglish) food rescue chatbot prototype. Open `index.html` in a modern browser; no build step or external service credentials are required.

## What it can do

- **Donation guidance:** practical food-safety and handoff tips.
- **Nearby donation points:** opens a live Google Maps search for food banks, community fridges, and donation centres; optional browser location access can centre the search.
- **Expiry reminders:** save an item's date and receive a browser notification one day before it, while this page is open and notifications are permitted.
- **Donor/organization connection:** save a shareable food offer locally, then share or copy it to coordinate with a trusted nearby organization.
- **Local dashboard:** reminders and offers persist in this browser using `localStorage`.

## Prototype limitations and safety

This is a front-end prototype, not a hosted matching network: offers and reminders stay on the current device and are not visible to organizations or other users. Maps results are provided by Google Maps; verify opening hours, accepted items, recipient identity, and pickup details directly. Notifications require permission and the page to remain open. The app does not verify food safety. Do not donate expired, spoiled, or improperly stored food; follow local food-safety guidance and disclose ingredients/allergens and storage requirements.

## Run locally

Open `index.html` in a browser. For browser geolocation/notifications, use HTTPS or `localhost` (browser permission policies apply).
