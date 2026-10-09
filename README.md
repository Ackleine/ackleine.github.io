# Jarod Mowry — Personal Website

A responsive, single-page personal website for Jarod Mowry. It introduces Jarod's IT background, shares his work creating free and open-source software, and includes optional PayPal contributions. The page also contains network, image, and location tools.

## Features

- Personal introduction and professional background
- Optional PayPal checkout with preset or custom USD contribution amounts
- Network lookup, EXIF metadata, image upload, and a Chicago shelter location page
- Responsive layouts and reduced-motion support
- Three.js visual effects and a Discord contact popup

## Run locally

Open `index.html` in a browser, or serve the project over HTTP:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## PayPal setup

The PayPal JavaScript SDK is configured in `index.html` with the site's client ID. Checkout creates a USD order for the selected amount and captures it after the supporter approves it in PayPal. The page reports checkout, cancellation, and capture status to the visitor.

Before publishing, confirm that the configured client ID belongs to the intended **live** PayPal account. A sandbox client ID only creates sandbox transactions, and a valid client ID must be associated with the account that should receive the contributions. Complete a small live contribution from a separate account to verify the real checkout and settlement; code checks alone cannot confirm PayPal account configuration or settlement.

## Third-party services

- PayPal JavaScript SDK for checkout
- Three.js for visual effects
- Google Maps for the location page
- ipapi.co and Google DNS-over-HTTPS for lookup tools
- Imgur for image uploads

Some services require network access, and Google Maps features require a valid API key.
