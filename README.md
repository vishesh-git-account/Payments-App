# Peer-to-Peer (P2P) FinTech Payment Engine

A full-stack, enterprise-grade Peer-to-Peer payment application built with the MERN stack. This project simulates a real-world digital wallet ecosystem, allowing users to securely search for peers, initiate money transfers, and view real-time balance updates. 

It is architected with a heavy focus on data integrity, utilizing ACID-compliant database transactions, asynchronous Stripe webhooks, and an event-driven WebSocket layer.

## Enterprise System Architecture

This system is built to handle edge cases, network drops, and concurrent user loads:

*   **ACID-Compliant Transactions:** Database operations are wrapped in Mongoose Sessions on a MongoDB Atlas Replica Set. Money transfers are "all-or-nothing"—if the server crashes midway, the transaction mathematically rolls back to prevent vanished funds.
*   **Event-Driven Webhooks:** Payments are verified server-to-server via Stripe Webhooks (catching `payment_intent.succeeded` and `payment_intent.payment_failed`), ensuring the ledger only updates when bank clearance is absolutely guaranteed.
*   **Real-Time WebSockets:** Integrated Socket.io to push live `paymentReceived` and `paymentSent` events to active clients, instantly updating their UI and wallet balances without a page refresh.
*   **In-Memory Caching:** Utilizes a Redis-style caching layer (`node-cache`) for heavy aggregation pipelines, reducing database CPU load. Includes surgical cache-invalidation triggers upon successful transfers.
*   **Automated Garbage Collection:** A background `node-cron` worker runs on a strict schedule to identify and clean up abandoned, pending checkout sessions.
*   **Security & Optimization:** Protected by Express rate-limiting to prevent brute-force attacks, optimized with MongoDB indexing, and streamed to the frontend via cursor-based offset pagination.

## Tech Stack

**Frontend (Client)**
*   React (Vite)
*   Tailwind CSS v4 (Global Theming)
*   React Router DOM
*   Recharts (Data Visualization)
*   Stripe Elements (PCI-Compliant Checkout)

**Backend (Server)**
*   Node.js & Express.js
*   MongoDB Atlas & Mongoose
*   Socket.io (WebSockets)
*   JSON Web Tokens (JWT) & bcryptjs
*   Node-Cron & Node-Cache

## Getting Started

### Prerequisites
*   Node.js installed
*   MongoDB Atlas Account (Replica Set required for ACID transactions)
*   Stripe Developer Account

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/p2p-payment-app.git](https://github.com/your-username/p2p-payment-app.git)
cd p2p-payment-app
```

### 2. Install Dependencies
This project uses a monorepo structure. You will need to install dependencies for the root, the client, and the server.
```bash
# Root dependencies (for concurrent startup)
npm install

# Backend dependencies
cd server
npm install

# Frontend dependencies
cd ../client
npm install
```

### 3. Environment Variables
Create a `.env` file in both the `client` and `server` directories based on the examples below.

**`server/.env`**
```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/payments_app?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key
STRIPE_SECRET_KEY=sk_test_your_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
CLIENT_URL=http://localhost:5173
```

**`client/.env`**
```env
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key
VITE_API_URL=http://localhost:5000
```

### 4. Run the Application
Navigate back to the root directory and start both the frontend and backend simultaneously:
```bash
npm run dev
```
*   The React frontend will be running on `http://localhost:5173`
*   The Node backend will be running on `http://localhost:5000`

### 5. Local Webhook Testing (Stripe CLI)
To test payments locally, you must forward Stripe events to your local server.
```bash
stripe listen --forward-to localhost:5000/api/webhooks/stripe
```

## Application Screenshots

*(Replace the placeholder links below with the actual paths to your image files once uploaded to your repository)*

**User Dashboard & Analytics**
<img width="1759" height="1401" alt="Screenshot 2026-08-06 002436" src="https://github.com/user-attachments/assets/93ca4bcc-7c25-4269-b23b-d9a7c8f7a1b9" />
*Real-time wallet balances, recent transaction history, and Recharts data visualization.*

**Dynamic Recipient Search**
<img width="1273" height="923" alt="Screenshot 2026-08-05 185442" src="https://github.com/user-attachments/assets/f23e80eb-7cae-488d-b2b1-5286cd351bbb" />
*Debounced database querying for lightning-fast user lookup.*

**Secure Checkout Flow**
<img width="1261" height="1135" alt="Screenshot 2026-08-05 185549" src="https://github.com/user-attachments/assets/ce6fab81-94d3-4ebf-8a34-701128272818" />
*PCI-compliant Stripe Elements integration for secure peer-to-peer transfers.*

---
*Designed and built by Vishesh .*
