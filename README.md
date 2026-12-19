# Apartment sites map

A private map of apartment construction sites. This repository holds **only the program** and a street map.
All personal data (site list, notes, visit times, photos, the Excel file) stays in the owner's own Google Drive,
read and written directly by the browser after the owner signs in with Google. Nothing is sent anywhere else.

- `index.html` – the app (Greek UI)
- `config.js` – the Google OAuth client ID (public by design, not a secret)
- `lib/` – Leaflet and the bundled street map (OpenStreetMap / Overture Maps data)
