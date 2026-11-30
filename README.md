# RentoQuick

RentoQuick is a peer-to-peer rental marketplace for discovering and booking items such as cameras, tools, and other equipment. Owners can publish listings, set prices and availability, and manage bookings from request through pickup and return.

## What you can do

- **Renters** can browse and filter listings, save searches, request rental dates, pay through Razorpay, and message owners.
- **Owners** can publish listings with photos, manage availability and bookings, and track earnings.
- **Renters and owners** can coordinate pickup and return with QR handovers, receive notifications, leave reviews, and raise disputes.
- **Administrators** can manage marketplace activity through dedicated admin tools.

The frontend uses React, Vite, and Tailwind CSS. The backend uses Express, MongoDB with Mongoose, and Socket.IO for real-time updates.

## How a rental works

1. **Find an item.** Browse listings by category or search for a specific item. Open a listing to review its photos, rental price, location, and availability before choosing dates.
2. **Request a booking.** Choose a rental period and submit a request. The owner can review the request and respond from their booking dashboard. The booking page lets both parties follow its status.
3. **Arrange payment and pickup.** When Razorpay is configured, renters can pay through the app. Both parties can use marketplace messaging to coordinate pickup and use a QR handover to record the exchange.
4. **Return the item and review the rental.** The handover tools also support returns. Reviews give participants a way to share feedback, and disputes provide a place to raise issues with a booking.

## How the app is organized

React renders the marketplace, account pages, and booking screens. Express provides the HTTP API for listing searches, account actions, booking updates, and payments. MongoDB stores marketplace records such as users, listings, and bookings. Socket.IO supports live updates such as chat messages.

During development, the frontend and API run as separate processes. The Vite proxy forwards frontend API requests to Express. In production, Express also serves the built React app, so the browser can load the UI and call the API from the same origin.

## Run locally

You'll need Git, Node.js 22.12 or later, npm, and a running MongoDB instance or a MongoDB Atlas connection string.

```sh
git clone https://github.com/iet27ashi/rentoquick-render.git
cd rentoquick-render
npm ci --prefix backend --include=dev
npm ci --prefix frontend --include=dev
```

Copy [`backend/.env.example`](backend/.env.example) to `backend/.env`. Set `JWT_SECRET` to a strong random value and set `MONGO_URI` to your database connection string. The example points to a local database named `rentoquick`.

Start the API and frontend in separate terminals from the repository root.

| Service | Command | Local URL |
| --- | --- | --- |
| Express API | `npm run dev:backend` | `http://localhost:5000/api/health` |
| React app | `npm run dev:frontend` | `http://localhost:5173` |

Vite proxies `/api` and `/uploads` to port 5000. If the backend runs on another address, set `API_PROXY_TARGET` in `frontend/.env.local`.

Open the frontend URL in your browser. To check the API independently, open the health URL from the table. If the API exits during startup, check that MongoDB is running and that the connection string in `backend/.env` points to an accessible database.

If you start with an empty database, create listings through the app or use the seed command below with a disposable development database. To try the booking flow locally, use separate accounts for the listing owner and renter.

## Configure integrations

Use [`backend/.env.example`](backend/.env.example) for the full list of supported settings. Keep secrets in `backend/.env` for local development and in the hosting service's environment for deployment.

| Feature | Configuration |
| --- | --- |
| Email verification and password reset | Configure Resend, Brevo, or SMTP using the settings in the backend example. |
| Google sign-in | Set the backend Google OAuth credentials and callback URL. Set `VITE_GOOGLE_CLIENT_ID` in `frontend/.env.local` for the frontend. |
| Hosted listing images | Set the Cloudinary cloud name, API key, and API secret. |
| Payments | Set `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, and `RAZORPAY_WEBHOOK_SECRET`. |
| Browser push notifications | Set the backend VAPID values and expose the public key as `VITE_VAPID_PUBLIC_KEY`. |

Vite exposes `VITE_*` values to the browser and reads them at build time. Use that prefix for public configuration only.

## Develop and test

| Command | What it does |
| --- | --- |
| `npm test --prefix backend` | Run the backend test suite. |
| `npm run build:frontend` | Build the frontend into `frontend/dist`. |
| `npm run seed` | Replace users, listings, and bookings in the configured database with sample data. Use a disposable development database. |

| Path | Contents |
| --- | --- |
| [`frontend/src`](frontend/src) | React pages, components, and client-side state. |
| [`backend/src/routes`](backend/src/routes) | HTTP routes for authentication, listings, bookings, payments, and other features. |
| [`backend/src/models`](backend/src/models) | MongoDB models. |
| [`backend/src/services`](backend/src/services) | Marketplace business logic and provider integrations. |
| [`backend/test`](backend/test) | Backend tests. |

### Explore the API

The routes below are the entry points for the main marketplace workflows. See the route files for individual endpoints and their request requirements.

| Route prefix | Purpose |
| --- | --- |
| `/api/auth` | Registration, sign-in, email verification, and password recovery. |
| `/api/listings` | Listing discovery and owner listing management. |
| `/api/bookings` | Rental requests and booking status updates. |
| `/api/messages` | Marketplace conversations. |
| `/api/payments` | Payment operations and provider callbacks. |
| `/api/handover` | Pickup and return confirmations. |
| `/api/reviews` and `/api/disputes` | Rental feedback and issue reporting. |

## Deploy to Render

The [Render Blueprint](render.yaml) defines one web service. In production, Express serves the compiled frontend and the API from the same origin. Render builds with `npm install && npm run build`, starts with `npm start`, and checks `/api/health`.

Set `MONGO_URI`, `JWT_SECRET`, `CLIENT_URL`, `FRONTEND_URL`, and the credentials for the integrations you enable. Set both URL variables to the public service origin. See the [deployment guide](DEPLOY.md) for the complete setup.

After deployment, open `/api/health` on your public URL and load the homepage. If you enabled Google sign-in, email, or payments, exercise each flow in the deployed app with the corresponding provider configuration. Set public `VITE_*` variables before building so they are included in the browser bundle.

