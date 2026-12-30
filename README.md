# Bistro Boss Restaurant

A full-stack restaurant website where customers order food and pay online, and administrators manage the menu and users.

## Features

**Customer**
- Register and log in with email or a social account
- Browse the menu by category and read reviews
- Add food to the cart and pay by card with Stripe
- View payment history

**Administrator**
- Add, update and delete menu items
- Manage users and give admin access
- See revenue and order statistics as charts

## Built with

| Part | Technology |
|---|---|
| Client | React, Vite, Tailwind CSS, TanStack Query, React Hook Form, Recharts |
| Server | Node.js, Express, MongoDB, JSON Web Tokens |
| Services | Firebase Authentication, Stripe, Mailgun |

## Getting started

```bash
git clone https://github.com/maruf119459/maruf119459-final-restaurant-project.git
cd maruf119459-final-restaurant-project
```

### Server

Create `restaurant-server/.env` with your own values:

```env
PORT=5000
DB_USER=
DB_PASS=
ACCESS_TOKEN_SECRET=
STRIPE_SECRET_KEY=
MAIL_GUN_API_KEY=
MAIL_SENDING_DOMAIN=
```

```bash
cd restaurant-server
npm install
node index.js
```

### Client

Create `restaurant-client/.env.local`:

```env
VITE_apiKey=
VITE_authDomain=
VITE_projectId=
VITE_storageBucket=
VITE_messagingSenderId=
VITE_appId=
VITE_IMAGE_HOSTING_KEY=
VITE_Payment_Gateway_PK=
```

```bash
cd restaurant-client
npm install
npm run dev
```

The client expects the server at `http://localhost:5000`.

## Project structure

```text
restaurant-client/              React app
restaurant-server/              Express API
restaurant-project-resources/   Figma design and sample data
```

## Author

**Md. Mohiuddin Maruf** · [GitHub](https://github.com/maruf119459)
