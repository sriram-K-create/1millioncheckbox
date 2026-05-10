# Real-Time Checkbox Grid

A scalable real-time checkbox system using Node.js, Express, Socket.IO, Redis Bitmap, Redis Pub/Sub and JWT authentication.

## Features

- Real-time checkbox synchronization
- Redis bitmap storage
- Redis Pub/Sub
- JWT auth
- Custom Redis-based rate limiting
- Virtualized frontend rendering
- Multi-server ready architecture

## Tech Stack

### Frontend
- HTML
- CSS
- Vanilla JavaScript

### Backend
- Node.js
- Express
- Socket.IO
- Redis
- JWT

## Run Locally

### Backend

```bash
cd backend
npm install
npm run dev
```

### Frontend

Open `frontend/index.html`

## Environment Variables

Create `.env`

```env
PORT=3000
JWT_SECRET=supersecret
REDIS_URL=redis://localhost:6379
```

## Redis Setup

Install Redis locally and start:

```bash
redis-server
```

## Architecture

- Redis Bitmap stores checkbox states efficiently
- Socket.IO handles realtime updates
- Redis Pub/Sub syncs multiple backend instances
- Redis-based rate limiting prevents spam
