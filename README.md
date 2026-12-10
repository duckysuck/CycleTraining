# Cycle Training

A mobile web app for planning bike training loops. Pick a start point and a distance, and it builds a loop route and a ride card: climbs, gradients, power targets, gear choices and fuelling.

- Map: Leaflet + OpenStreetMap tiles
- Routing with elevation: [BRouter](https://brouter.de), falling back to OSRM bike routing plus Open-Meteo elevation
- Place search: Nominatim
- No API keys. Everything runs in the browser from `site/index.html`.

Rider and bike settings (weight, FTP, chainrings, cassette, tyres, cadence) are stored in the browser.
