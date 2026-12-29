# Inbox Pilot

Inbox Pilot helps someone working through a busy inbox decide which message to open first. The React dashboard shows a category, a short summary and a reason for the category.

[Open the demo](https://inbox-pilot-ten.vercel.app) · [React client](./client) · [Express server](./server)

## How it works

1. The React client sends the message to the Node.js and Express backend.
2. The backend uses the Gemini API to classify and summarize the message.
3. If the API is unavailable, a rule-based fallback keeps classification available. A fallback label should be reviewed in context.

The key design decision was to keep classification available even when the language model cannot respond. A keyword rule can identify obvious cues but may miss intent, especially when an email quotes an earlier request.

## Example for a walkthrough

Use synthetic messages only. Avoid submitting personal or confidential emails.

> Can you confirm the revised delivery date by 4 pm today? The original shipment was postponed.

Check whether the summary preserves the deadline and the request to confirm a date. Compare it with a second version that says “No confirmation needed.” The change in intent is a useful way to test the limits of keyword matching.

## Deployment

The React client is hosted on Vercel and the Express API on Render. See [deployment notes](./DEPLOYMENT-NOTES.txt).
