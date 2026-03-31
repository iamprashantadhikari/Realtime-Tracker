# Realtime Tracker

A simple realtime location tracking project built with Node.js, Express, EJS, Socket.IO, and Leaflet.

## Features

- Shares live browser location using the Geolocation API
- Broadcasts location updates to connected clients with Socket.IO
- Displays user positions on a Leaflet map
- Removes a user's marker when they disconnect

## Tech Stack

- Node.js
- Express
- EJS
- Socket.IO
- Leaflet

## Project Structure

```text
realtime_tracker/
|- app.js
|- package.json
|- public/
|  |- css/style.css
|  `- js/script.js
`- views/
   `- index.ejs
```

## Installation

```bash
npm install
```

## Run the Project

```bash
node app.js
```

Then open `http://localhost:3000` in your browser.

## How It Works

- The browser watches the user's current location
- Location data is sent to the server through Socket.IO
- The server broadcasts the location to all connected clients
- Each connected user is shown as a marker on the map

## Notes

- Allow location access in your browser for tracking to work
- The server runs on port `3000`
