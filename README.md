# Cape Town Food Fest Ticket Landing Page

A Vue 3 single-page landing page for Cape Town Food Fest. The app displays Bronze,
Silver and Gold ticket tiers from local data, highlights the featured tier, and lets
visitors favourite ticket options to simulate an e-commerce style interaction.

## Features

- Dynamic ticket cards rendered from local data
- Reusable `TicketCard` component with props and events
- Featured ticket styling for the Silver tier
- Favourite toggle with live summary text
- Price sorting by featured, lowest price or highest price
- Dark/light mode toggle
- Responsive layout for mobile and desktop screens

## Installation

```bash
npm install
```

## Run the Project

```bash
npm run dev
```

Open the local URL shown in the terminal, usually `http://localhost:5173/`.

## Build for Production

```bash
npm run build
```

## Screenshot

![Cape Town Food Fest landing page](docs/screenshot.png)

## Project Structure

```text
src/
  components/
    TicketCard.vue
  data/
    tickets.js
  App.vue
  main.js
  style.css
```
