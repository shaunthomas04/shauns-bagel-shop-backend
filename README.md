# Shaun's Bagel Shop Backend

A lightweight Express API for Shaun's Bagel Shop. It serves menu and location data from MongoDB for the storefront frontend.

## Features

- Express server with JSON parsing and CORS enabled
- MongoDB + Mongoose models for menu and location data
- Protected endpoints using three API key headers
- Simple REST routes for menu and location retrieval

## Tech Stack

- Node.js
- Express
- MongoDB
- Mongoose
- dotenv

## Prerequisites

- Node.js 18+
- MongoDB instance or MongoDB Atlas connection

## Installation

```bash
npm install
```

Create a `.env` file in the project root:

```env
PORT=3000
MONGO_URI=mongodb://localhost:27017/your-database
API_KEY=your_api_key_1
API_KEY_2=your_api_key_2
API_KEY_3=your_api_key_3
```

## Running the Server

```bash
node server.js
```

The server will run on `http://localhost:3000` by default.

## API

### GET /
Returns a simple health/check message.

### GET /menu/:title
Returns a single menu document by title.

Required headers:

- `api-key-1`
- `api-key-2`
- `api-key-3`

### GET /locations
Returns all stored location records.

Required headers:

- `api-key-1`
- `api-key-2`
- `api-key-3`

## Notes

This backend is designed to support a bagel shop website by exposing structured menu and location data stored in MongoDB.

## License

ISC
