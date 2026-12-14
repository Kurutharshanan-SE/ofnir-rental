# Stay & Still — accommodation catalogue

A lightweight, responsive catalogue website for presenting two accommodation properties. It uses plain HTML, CSS, and JavaScript; no build step or install is required.

## View it

Open `index.html` in a modern browser. For the best experience, use a local static server or publish this folder with a static hosting provider. The design loads Google Fonts and sample Unsplash photography over the internet.

## Personalize the catalogue

Edit `properties.js` to replace the sample property information, room details, prices, contact information, and photo URLs. Property content is centralized in that file. Put your own image files in `assets/` and use paths such as `assets/my-property.jpg` for the `cover` and `photos` fields.

Update the sample `.example` email and phone/WhatsApp values before sharing. WhatsApp numbers should use international digits only (no `+` or spaces). The website contains enquiry links only; it does not make reservations or take payments.

Displayed pricing is marked indicative. Adjust currency and prices to your own rates. Add accurate map searches in each property's `mapQuery` field.

## Publish

Upload the complete `stay-catalogue` folder to any static website host. Keep `index.html`, `styles.css`, `app.js`, and `properties.js` together in the same folder.
