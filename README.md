# Sah Sah

A mobile-friendly static web app for splitting food bills.

## Run locally
Open `index.html` in a modern browser. Internet access is needed for the Google Fonts and Tesseract.js CDN used for receipt OCR. Manual item entry and splitting logic are local.

## Publish so friends can use it
Upload `index.html` to any static hosting provider, such as GitHub Pages, Netlify, or Cloudflare Pages. Share the public URL. No app installation is needed.

## Features
- Add people and choose currency.
- Add items manually and mark each as personal or shared.
- Assign personal items to a person.
- Add tax, service, delivery, and other fees separately.
- Upload a receipt photo for browser OCR. The app tries to classify item lines, tax, service, other fees, and totals separately.
- Share results through the device share sheet where supported, or copy the text.
- English and Sudanese colloquial Arabic interface.

## OCR and accuracy
Receipt OCR is best-effort. The app uses Tesseract.js in the browser and transparent keyword/amount rules to separate fees and totals. It does not send images to an AI service. Always review the extracted lines, especially if the receipt is blurry, has multiple amount columns, or uses unusual fee labels. A production-grade AI reader needs a server endpoint and a securely stored AI API key. Do not put a secret API key in this static HTML file.
