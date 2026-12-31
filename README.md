# Plumwick Kitchen (Demo)

**Live demo:** https://ricfilipi.github.io/restaurant-demo/

A one-page website for a neighborhood restaurant, written in plain HTML, CSS and JavaScript with no dependencies and no build step.

> **This is a demonstration, not client work.** "Plumwick Kitchen" is a fictional business with a fictional address. Reservations are not sent anywhere.

![The home section](cover.png)

## Features

- Menu with a category filter (starters, mains, desserts, drinks) and vegetarian marks
- Opening hours table with today highlighted
- "Open now / Closed now" badge based on the visitor's local time
- Table reservation form with validation and time slots that follow opening hours
- Preview of the message a live site would send (nothing is sent or stored)
- Original artwork drawn in inline SVG, so there are no image files or external requests
- Responsive down to 375px, with a skip link, labelled fields and keyboard focus styles

## Stack

| Piece | Role |
|---|---|
| HTML5 | structure, table and form semantics |
| CSS | responsive grid, printed-menu styling, focus states |
| JavaScript | menu filter, open/closed badge, reservation validation and preview |
| Inline SVG | hero illustration |

## Project structure

```
index.html      page, styles, script and artwork
cover.png       screenshot used in this README
README.md       this file
LICENSE         MIT license
```

## What a live version would add

- A booking backend or messaging link that actually delivers the request
- Real table availability, holidays and special opening hours
- Hours evaluated in the restaurant's time zone, not the visitor's
- The restaurant's own photos, menu, prices, address and contact details
- Allergen information and a privacy notice for the data collected

## Run it

Open `index.html` in a browser. There is nothing to install.

## License

MIT, © 2026 Ricardo. See [LICENSE](LICENSE).
