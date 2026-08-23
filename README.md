# React E-Commerce Platform

A full-stack e-commerce application with a separate client and server, supporting product browsing, cart, and checkout.

## Overview

This project implements the core flow of an online store: browsing products, managing a cart, and completing checkout. It's structured as a client/server application, with the frontend and backend developed and deployed independently.

## Tech Stack

- **Client:** React, Tailwind CSS
- **Server:** Node.js, Express
- **Auth:** Clerk
- **Payments:** Stripe
- **Database:** MongoDB / PostgreSQL

## Features

- Product listing and detail views
- Cart management (add, update, remove items)
- Authenticated checkout flow with Stripe payments
- Separate client/server architecture for independent scaling and deployment

## Getting Started

**Client:**
```bash
cd client
npm install
npm run dev
```

**Server:**
```bash
cd server
npm install
npm run dev
```

## What I'd improve next

- Add automated tests for the checkout flow
- Add order history and account dashboard
- Document required environment variables in a `.env.example` file
