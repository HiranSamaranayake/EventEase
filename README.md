# EventEase 🎟️

A full-stack event discovery, booking, and digital ticketing platform built with **React**, **Tailwind CSS**, **PHP**, and **MySQL**. EventEase supports three user roles—**Customers**, **Organizers**, and **Admins**—with JWT authentication, **PayHere** payment integration, automatic **QR code** ticket generation, and downloadable **PDF** tickets.

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3-06B6D4?logo=tailwindcss&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%2FMariaDB-Database-4479A1?logo=mysql&logoColor=white)

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Frontend Routes](#frontend-routes)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Screenshots & Documentation](#screenshots--documentation)
- [Contributing](#contributing)
- [License](#license)

---

## Features

### 👤 Customer
- **Event Discovery** — Browse approved events with search, category, and location filters.
- **Event Details & Booking** — View event date, venue, pricing (LKR), and capacity, and reserve tickets.
- **Online Payments** — Integrated with the **PayHere** payment gateway (sandbox mode) with success and cancel redirect flows.
- **Digital QR Tickets** — Automatically generates unique ticket codes and PNG QR codes (`endroid/qr-code`) after successful payment.
- **PDF Ticket Download** — Export an A4 printable PDF ticket (`dompdf/dompdf`) embedding event details and the QR code.
- **Customer Dashboard** — Track bookings, ticket history, and update profile information.

### 🎤 Organizer
- **Event Management** — Create, edit, and manage events with banner image uploads and categories.
- **Bookings & Attendees** — Monitor bookings across all events or per individual event.
- **Ticket Tracking & Validation** — Search and filter issued tickets (`unused` / `used`) and validate ticket codes at entry via the validation API.
- **Analytics Dashboard** — Interactive monthly revenue and booking charts powered by **Recharts**.

### 🛡️ Admin
- **Admin Dashboard** — Overview metrics with charts and light/dark mode toggle.
- **User & Organizer Management** — View users, manage accounts, and review organizer verification status.
- **Event Moderation** — Approve, reject, or delete organizer-submitted events.
- **Booking Oversight** — Inspect bookings, update booking statuses, and remove records.
- **Settings Panel** — Dedicated admin settings view.

### 🔐 Authentication & Security
- **JWT Authentication** — HS256 JSON Web Tokens issued on login (`firebase/php-jwt`) with 24-hour expiration.
- **Role-Based Access Control** — Protected frontend routes (`ProtectedRoute`) enforcing `customer`, `organizer`, and `admin` permissions and auto-logout on token expiry (`jwt-decode`).
- **Toast Notifications** — Modern feedback alerts powered by **React Toastify**.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, React Router 7, Tailwind CSS 4, Framer Motion, Recharts, Lucide React, React Icons, React Toastify, jwt-decode |
| **Backend** | PHP 8.x (REST-style JSON APIs), MySQLi |
| **PHP Packages (Composer)** | `firebase/php-jwt` (`^7.1`), `dompdf/dompdf` (`^3.1`), `endroid/qr-code` (`^4.8`) |
| **Database** | MySQL / MariaDB (`eventease`) |
| **Payments** | PayHere JavaScript SDK & Sandbox Checkout (LKR) |
| **Local Environment** | XAMPP (Apache + MySQL/MariaDB), Node.js, npm, Composer |

---

## Project Structure

```text
EventEase/
├── backend/
│   ├── api/                 # REST-style PHP API endpoints (auth, events, bookings, payments, tickets, admin)
│   ├── config/              # Database, JWT, and PayHere configuration files
│   ├── controllers/         # Auth, Event, Booking, Dashboard, and Admin controllers
│   ├── models/              # Database models (user, Event, Booking, Dashboard, Admin)
│   ├── uploads/             # Uploaded event images and generated QR codes (uploads/qr/)
│   ├── composer.json        # PHP dependencies
│   └── index.php
├── frontend/
│   ├── public/              # Static public assets
│   ├── src/
│   │   ├── assets/          # Images and hero video
│   │   ├── components/      # Reusable UI components (Navbar, Hero, Sidebar, Topbar, Charts, etc.)
│   │   ├── contexts/        # AuthContext for login state & token persistence
│   │   ├── layouts/         # Role-specific layout components
│   │   ├── pages/
│   │   │   ├── admin/       # Admin panel pages & components
│   │   │   ├── auth/        # Login & Register pages
│   │   │   ├── customer/    # Home, Events, EventDetails, BookEvent, Payment, Tickets, Profile
│   │   │   └── organizer/   # Organizer dashboard, Create/Edit Event, Bookings, Tickets, Analytics
│   │   ├── routes/          # ProtectedRoute & routing helpers
│   │   ├── utils/           # Auth & logout helper utilities
│   │   └── App.jsx          # Main route definitions
│   ├── index.html           # Entry HTML (includes PayHere JS SDK)
│   ├── package.json         # Frontend dependencies & scripts
│   └── vite.config.js       # Vite + React + Tailwind configuration
├── database/
│   ├── eventease.sql        # Full MariaDB/MySQL schema & sample data dump
│   └── database_setup.sql.txt
└── Documentation/           # Module notes, setup guides, and screenshots
```

---

## Database Schema

The `eventease` database includes 7 relational tables:

| Table | Purpose |
| --- | --- |
| `users` | User accounts (`full_name`, `email`, `phone`, hashed `password`, `role`: `customer` / `organizer` / `admin`) |
| `organizers` | Organizer profiles linked to `users` (`organization_name`, `verification_status`: `pending` / `approved` / `rejected`) |
| `events` | Event listings (`organizer_id`, `title`, `description`, `event_date`, `location`, `capacity`, `price`, `image`, `category`, `status`) |
| `bookings` | Event reservations (`user_id`, `event_id`, `ticket_quantity`, `total_amount`, `payment_status`, `booking_status`, `qr_code`) |
| `payments` | Payment transaction logs linked to `bookings` (`amount`, `transaction_id`, `payment_status`) |
| `tickets` | Issued tickets per booking (`booking_id`, unique `ticket_code`, `qr_code` path, `status`: `unused` / `used`) |
| `seats` | Optional seat-level inventory per event (`seat_number`, `price`, `status`: `available` / `reserved` / `booked`) |

---

## Frontend Routes

| Role | Route | Page |
| --- | --- | --- |
| **Public** | `/` | Home landing page |
| **Public** | `/events` | Browse & filter events |
| **Public** | `/event/:id` | Event details |
| **Public** | `/login`, `/register` | Authentication |
| **Customer** | `/customer-dashboard` | Customer dashboard *(Protected)* |
| **Customer** | `/my-bookings` | Customer booking history *(Protected)* |
| **Customer** | `/profile` | Profile management *(Protected)* |
| **Customer** | `/book-event/:id` | Event booking page |
| **Customer** | `/payment-success`, `/payment-cancel` | PayHere payment callbacks |
| **Customer** | `/booking-success` | Booking confirmation |
| **Customer** | `/ticket/:id` | Ticket details / view |
| **Organizer** | `/organizer`, `/organizer/dashboard` | Organizer dashboard *(Protected)* |
| **Organizer** | `/organizer/my-events` | Manage own events *(Protected)* |
| **Organizer** | `/organizer/create-event` | Create new event *(Protected)* |
| **Organizer** | `/organizer/edit-event/:id` | Edit existing event *(Protected)* |
| **Organizer** | `/organizer/bookings` | All organizer bookings *(Protected)* |
| **Organizer** | `/organizer/event-bookings/:id` | Bookings for a specific event *(Protected)* |
| **Organizer** | `/organizer/tickets` | Issued tickets management *(Protected)* |
| **Organizer** | `/organizer/analytics` | Revenue & booking analytics *(Protected)* |
| **Admin** | `/admin`, `/admin/dashboard` | Admin dashboard *(Protected)* |
| **Admin** | `/admin/users` | User management *(Protected)* |
| **Admin** | `/admin/organizers` | Organizer verification & management *(Protected)* |
| **Admin** | `/admin/events` | Event approval & moderation *(Protected)* |
| **Admin** | `/admin/bookings` | Booking management *(Protected)* |
| **Admin** | `/admin/settings` | Admin settings *(Protected)* |

---

## API Endpoints

All endpoints are served from `http://localhost/EventEase/backend/api/`.

### Authentication & Profile
- `POST register.php` — Register a new user
- `POST login.php` — Authenticate user and issue JWT token
- `GET profile.php` — Fetch user profile
- `POST update_profile.php` — Update user profile

### Events & Categories
- `GET events.php` — List approved events
- `GET event_details.php` / `get_event.php` — Fetch single event details
- `GET categories.php` — Fetch event categories with counts
- `GET upcoming_events.php` — Fetch upcoming events

### Bookings, Payments & Tickets
- `POST create_booking.php` / `book_event.php` — Create a booking
- `GET my_bookings.php` / `view_bookings.php` — Fetch customer bookings
- `POST cancel_booking.php` / `delete_booking.php` — Cancel or delete a booking
- `POST create_payment.php` — Generate PayHere payment payload & hash
- `POST payhere_notify.php` — PayHere server-to-server webhook callback
- `POST payment_success_update.php` — Mark booking paid/confirmed and generate QR ticket
- `GET confirm_payment.php` — Confirm payment status for a booking
- `GET my_tickets.php` / `ticket_details.php` — Retrieve ticket details
- `GET download_ticket_pdf.php?booking_id={id}` — Download ticket as A4 PDF
- `GET validate_ticket.php?ticket_code={code}` — Validate and mark a ticket as `used`

### Customer Dashboard
- `GET customer_dashboard.php` — Customer summary stats
- `GET customer_booking_chart.php` — Booking chart data
- `GET customer_ticket_chart.php` — Ticket chart data

### Organizer
- `GET organizer_dashboard.php` — Organizer summary metrics
- `GET my_events.php` — List organizer's events
- `POST create_event.php` — Create event (supports `multipart/form-data` image upload)
- `POST update_event.php` / `delete_event.php` — Update or delete an event
- `GET organizer_bookings.php` / `event_bookings.php` — Organizer booking lists
- `GET organizer_tickets.php` — List tickets for organizer's events
- `GET organizer_analytics.php` — Monthly revenue & bookings analytics

### Admin
- `GET admin_summary.php` / `admin_stats.php` / `admin_dashboard_stats.php` — Platform statistics
- `GET admin_users.php` / `view_all_users.php` / `delete_user.php` — User management
- `GET admin_organizers.php` — Organizer management
- `GET admin_events.php` / `view_all_events.php` / `admin_event_details.php` — Event listing & details
- `POST admin_event_status.php` / `admin_delete_event.php` — Approve/reject or delete events
- `GET admin_bookings.php` / `view_all_bookings.php` / `admin_booking_details.php` — Booking lists & details
- `POST admin_update_booking_status.php` / `admin_delete_booking.php` — Manage bookings

---

## Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (Apache, PHP 8.x, MySQL/MariaDB)
- [Node.js](https://nodejs.org/) (v18+ recommended) and npm
- [Composer](https://getcomposer.org/)

### 1. Clone the Repository
Place the project inside your XAMPP `htdocs` directory so the folder path is `htdocs/EventEase` (the frontend connects to `http://localhost/EventEase/backend/api/`):

```bash
cd C:\xampp\htdocs
git clone https://github.com/HiranSamaranayake/EventEase.git
```

### 2. Set Up the Database
1. Start **Apache** and **MySQL** from the XAMPP Control Panel.
2. Open phpMyAdmin at `http://localhost/phpmyadmin`.
3. Create a new database named `eventease`.
4. Import `database/eventease.sql` into the `eventease` database.

### 3. Install Backend Dependencies
```bash
cd C:\xampp\htdocs\EventEase\backend
composer install
```

Make sure the upload directories exist and are writable so event images and QR codes can be saved:
- `backend/uploads/`
- `backend/uploads/qr/`

### 4. Install & Run the Frontend
```bash
cd C:\xampp\htdocs\EventEase\frontend
npm install
npm run dev
```

The Vite development server will start at `http://localhost:5173`.

### Available Frontend Scripts
```bash
npm run dev      # Start development server
npm run build    # Build production bundle
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

---

## Configuration

Update the config files in `backend/config/` for your environment before running in production or testing payments:

1. **Database** — `backend/config/database.php`:
   ```php
   $host = "localhost";
   $user = "root";
   $password = "";
   $database = "eventease";
   ```

2. **JWT Secret** — `backend/config/jwt.php`:
   Set a strong, private `$secret_key` value used to sign HS256 tokens.

3. **PayHere Sandbox** — `backend/config/payhere.php`:
   Configure your own PayHere merchant credentials (`merchant_id` and `merchant_secret`). For local testing of server-to-server payment notifications (`payhere_notify.php`), expose your local Apache server using a tunnel (such as [ngrok](https://ngrok.com/)) and update `notify_url` in `backend/api/create_payment.php`.

> **Security Note:** Never commit real API secrets, PayHere merchant secrets, JWT secret keys, or production user data to a public GitHub repository. Use environment variables or ignored local config files in production.

---

## Screenshots & Documentation

Additional development notes, API documentation, setup guides (including Composer installation), and phpMyAdmin/Postman screenshots are available inside the [`Documentation/`](./Documentation/) directory.

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## License

This project is open-source. You can add a `LICENSE` file (e.g., MIT) to specify licensing terms.
