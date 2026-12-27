# Tonight's sky

An interactive planetarium with a guided tour of what is visible tonight, from dusk to dawn.
Open it in Chrome on a phone and choose **Install app** (or **Add to Home screen**) to keep it as an app. It works offline once opened.

- `index.html` – page and styles
- `app.js` – drawing, camera, time controls, tour and info panels
- `tour.js` – the sights and their stories; picks what is visible on a given night
- `astro.js` – positions of the Sun, Moon and planets (Meeus; JPL approximate elements)
- `catalog.js`, `sky-data.js` – stars, constellations and Milky Way
- `guide.js` – the short entries shown when something is tapped
- `places.js` – cities and towns for the location search

Star and constellation data: [d3-celestial](https://github.com/ofrohn/d3-celestial) by Olaf Frohn (BSD-3-Clause), from the Hipparcos catalogue.
Places: Natural Earth via [city-timezones](https://github.com/kevinroberts/city-timezones) (MIT), and [GeoNames](https://www.geonames.org/) (CC BY 4.0) via cities.json.
