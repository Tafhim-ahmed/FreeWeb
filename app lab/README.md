# Alzali

Full-stack Alzali platform with a Next.js frontend and an Express + MongoDB backend. This repository contains the full product stack for public pages, user dashboards, admin or employee tools, support workflows, order reporting, and realtime updates.

## Overview

This repo has two main applications:

- `client/`: Next.js frontend for the public site, auth flows, user dashboard, and admin or employee control panel
- `server/`: Express API with MongoDB, business logic, uploads, email flows, and Socket.IO realtime delivery

Together they power:

- user authentication and account management
- wallet, deposit, withdrawal, and send-money flows
- order lifecycle management
- support tickets
- order reports and admin review flows
- admin and employee control-panel tools
- realtime support and report updates between user and staff views

## High-Level Architecture

```text
Browser / Frontend UI
        |
        v
Next.js Client (client/)
        |
        +--> REST API calls to /api/*
        |
        +--> Socket.IO realtime connection
        v
Express API Server (server/)
        |
        +--> MongoDB
        +--> SMTP / email services
        +--> Cloudinary / media storage
```

## Repository Structure

| Path | Purpose |
| --- | --- |
| `client/` | Next.js frontend application |
| `server/` | Express + MongoDB + Socket.IO backend |
| `README.md` | Root overview and quick-start guide |

Detailed docs:

- [Client README](./client/README.md)
- [Server README](./server/README.md)

## Feature Overview

Current product areas in this repo include:

- public marketing and informational pages
- registration, verification, login, and password reset
- user dashboard pages and account tools
- wallet and transaction history
- deposits, withdrawals, and send money
- order creation, action flows, admin updates, and stats
- order reports with admin review and messaging
- support tickets with admin or employee replies
- realtime updates for support and order-report workflows
- admin and employee control-panel pages

## Quick Start

### 1. Install dependencies

```bash
cd alzali/client
npm install
```

```bash
cd alzali/server
npm install
```

### 2. Configure environment files

Client:

- set `NEXT_PUBLIC_SERVER_URL` to the backend REST API base, including `/api`

Typical local example:

```env
NEXT_PUBLIC_SERVER_URL=http://localhost:8000/api
```

Server:

- configure database, auth secrets, SMTP, and Cloudinary values

See the client and server READMEs for the full variable lists.

### 3. Start the backend

```bash
cd alzali/server
npm run dev
```

### 4. Start the frontend

```bash
cd alzali/client
npm run dev
```

### 5. Open the app

Typical local frontend URL:

```text
http://localhost:3000
```

## Local Development Notes

- The frontend expects `NEXT_PUBLIC_SERVER_URL` to include `/api` for REST requests.
- The frontend socket layer derives the backend root automatically from that API base, so no separate socket URL env var is required.
- Start the backend first, then the frontend.
- If the UI loads but data or realtime events are missing, check:
  - backend server is running
  - client env value is correct
  - bearer token flow is working
  - backend is reachable from the frontend

## Read This Next

- Frontend setup, app structure, and realtime client behavior:
  [Client README](./client/README.md)
- Backend setup, routes, auth model, and realtime server behavior:
  [Server README](./server/README.md)

## Notes

- This root README stays intentionally high-level.
- The client and server READMEs are the source of truth for subproject-specific details.
- Realtime support and order-report updates are implemented on top of REST, not as socket-only business actions.
