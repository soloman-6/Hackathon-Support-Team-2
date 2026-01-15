# Full-Stack Application

This is a modern full-stack application built with React frontend and Node.js/Express backend.

## Features

- React frontend with modern hooks (useState, useEffect)
- Express.js backend with RESTful API
- CRUD operations for items
- Responsive design
- Real-time data fetching and updates

## Tech Stack

- **Frontend**: React, JavaScript, CSS
- **Backend**: Node.js, Express.js
- **Database**: In-memory storage (can be extended with MongoDB/PostgreSQL)
- **API**: RESTful endpoints

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:

```bash
npm install
cd client && npm install
```

3. Start the development servers:

```bash
# Terminal 1 - Start backend
npm run dev

# Terminal 2 - Start frontend
cd client && npm start
```

### Running in Development

To run both servers concurrently:

```bash
npm run dev:full
```

### API Endpoints

- `GET /api/items` - Get all items
- `GET /api/items/:id` - Get item by ID
- `POST /api/items` - Create new item
- `PUT /api/items/:id` - Update existing item
- `DELETE /api/items/:id` - Delete item

## Project Structure

```
├── server.js          # Express.js backend server
├── .env              # Environment variables
├── package.json      # Backend dependencies and scripts
├── client/           # React frontend application
│   ├── public/
│   └── src/
│       ├── App.js
│       ├── index.js
│       └── components/
└── README.md
```