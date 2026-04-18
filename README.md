# Cal Clone

A full-stack meeting scheduling app inspired by Cal.com. Users can create event types, set availability, and share booking links — allowing others to book time slots directly.

## Live Demo

- **Frontend:** https://cal-clone-4qyzozs45-aru-jains-projects.vercel.app/
- **Backend API:** https://cal-clone-api-m5pe.onrender.com

---

## Tech Stack

**Frontend**
- React 19
- React Router DOM v7
- Axios
- React Datepicker
- Deployed on Vercel

**Backend**
- Node.js + Express
- PostgreSQL (via `pg`)
- Deployed on Render

---

## Project Structure

```
cal-clone/
├── client/                     # React frontend
│   ├── public/
│   └── src/
│       ├── components/
│       │   └── Sidebar.jsx
│       ├── pages/
│       │   ├── Availability.jsx
│       │   ├── BookingPage.jsx
│       │   ├── Bookings.jsx
│       │   ├── CreateEvent.jsx
│       │   ├── Dashboard.jsx
│       │   └── EditEvent.jsx
│       ├── App.js
│       └── index.js
│
└── server/                     # Express backend
    ├── routes/
    │   ├── availabilityRoutes.js
    │   ├── bookingRoutes.js
    │   ├── eventRoutes.js
    │   └── slotRoutes.js
    ├── db.js
    └── index.js
```

---

## Database Schema

```sql
CREATE TABLE event_types (
  id SERIAL PRIMARY KEY,
  title VARCHAR(100),
  description TEXT,
  duration INT,
  slug VARCHAR(100) UNIQUE
);

CREATE TABLE availability (
  id SERIAL PRIMARY KEY,
  day_of_week INT,   -- 0 = Sunday
  start_time TIME,
  end_time TIME
);

CREATE TABLE bookings (
  id SERIAL PRIMARY KEY,
  event_type_id INT,
  name VARCHAR(100),
  email VARCHAR(100),
  booking_date DATE,
  start_time TIME
);
```

---

## Getting Started

### Prerequisites
- Node.js v18+
- PostgreSQL

### 1. Clone the repo

```bash
git clone https://github.com/aru-jain/frontend-booking.git
git clone https://github.com/aru-jain/backend-booking.git
```

### 2. Setup the backend

```bash
cd server
npm install
```

Create a `.env` file:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/cal_clone
PORT=5000
NODE_ENV=development
```

Start the server:
```bash
node index.js
```

### 3. Setup the frontend

```bash
cd client
npm install
```

Create a `.env` file:
```env
REACT_APP_API_URL=http://localhost:5000
```

Start the app:
```bash
npm start
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/events` | Get all event types |
| POST | `/events` | Create a new event type |
| PUT | `/events/:id` | Update an event type |
| DELETE | `/events/:id` | Delete an event type |
| GET | `/availability` | Get availability settings |
| POST | `/availability` | Set availability |
| GET | `/slots/:eventId/:date` | Get available slots for a date |
| GET | `/bookings` | Get all bookings |
| POST | `/bookings` | Create a new booking |

---

## Deployment

- **Frontend** is deployed on [Vercel](https://vercel.com) — set `REACT_APP_API_URL` in Vercel environment variables
- **Backend** is deployed on [Render](https://render.com) — set `DATABASE_URL` and `NODE_ENV=production` in Render environment variables
- **Database** is hosted on Render PostgreSQL
