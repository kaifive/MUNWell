# MUNWell

A web app for running a Model United Nations conference: registration,
committees, position allotments, invoicing and awards in one place. Built in
2021 so organizers at any experience level could run a conference without a
stack of spreadsheets.

**Demo:** [kaifive.github.io/MUNWell](https://kaifive.github.io/MUNWell/#/)
(front end only, see Status)

## What it does

- **Registration:** track each delegation and its registration details.
- **Committees:** committee rosters and positions.
- **Allotments:** assign country positions to delegations, committee by committee.
- **Invoicing:** position and payment invoices, exported as PDFs.
- **Awards:** committee, delegation and participation awards.
- **Dashboard:** conference totals at a glance.

## Stack

React 17 (Create React App) · CoreUI · Chart.js · Auth0 · jsPDF ·
Node.js + Express API · MongoDB (Mongoose) · front end on GitHub Pages,
API on Heroku

## Status

Archived, no longer maintained. The API ran on Heroku's free tier, which has
since shut down, so the demo loads the interface but can't load or save conference data.

## Run it locally

Needs a MongoDB connection string and Auth0 settings in a `.env` file.

```bash
npm install
npm run dev   # API and React dev server together
```

Built on the [CoreUI](https://coreui.io) React admin template (MIT).
