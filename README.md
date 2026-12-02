# Elsewhere

Elsewhere is a Stanford CS 147L project about finding something spontaneous to do in an unexpected free hour. The website reuses the native app's React Native screens and logic. GitHub Pages serves the build from this repository's main branch.

[Open the interactive prototype](https://romina-jately.github.io/elsewhere-prototype/)

## Try the flows

- Select **Get started**, pick your interests, and optionally add a friend. The site remembers your profile, circle assignments, budget preferences, availability, and confirmed plans in this browser.
- Open **Discover** for nearby cafés, restaurants, parks, museums, and other activities. You can search and filter by walking time and known price. Stanford is the default. Select **Use my location** to browse your area if browser location is available.
- Open a venue to see its mapped location, available address and opening hours, and directions. Walking times are estimates. A venue with missing price information stays visible until you set an explicit price cap.
- Use **Plan a Visit** to schedule an outing. **Home → Calendar & availability** shows your manual availability and planned outings. A confirmed outing can prefill a Google Calendar event or export an iCalendar file.
- Use **Budget** to set category-specific spending preferences and **Circles** to organize friends. Choose a contact in a supported browser, import a single-contact .vcf file, or add a name. On iPhone, use **Share Contact → Save to Files** from the contact card, then **Import contact file** in Elsewhere. The import saves only the contact name. In this build, circles and availability stay on your device and live matching is unavailable.

## Data sources

- OpenStreetMap contributors supply venue data through Overpass and provide the street-map tiles. The prototype caches records for six hours, reuses cached records during an outage, and has five bundled Stanford locations for offline use.
- [Open-Meteo (CC BY 4.0)](https://open-meteo.com/en/license) supplies current conditions and the next hour's forecast. Home and Discover rank indoor venues higher in wet weather and outdoor venues higher in suitable weather.
- The fallback venue photos are from Wikimedia Commons, with attribution in the venue details.

The prototype sends approximate coordinates to the map and weather services when you use location. Opening calendar or directions hands the corresponding event or destination to the provider.

Live venues with a linked Commons file or Wikidata image load a photo from Wikimedia Commons. The app keeps the attribution with the venue details. Listings without a usable image still load.
