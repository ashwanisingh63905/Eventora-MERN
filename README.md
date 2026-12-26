# Eventora – Full-Stack Event Booking Platform

Eventora is a full-stack MERN application designed to simplify event discovery, registration, and booking management. Users can explore events, request tickets, and track their booking status, while administrators can manage events, verify bookings, and monitor platform activity through an admin dashboard.

The platform supports both free and paid events, with OTP-based verification and manual booking approval.

## Features

### Authentication & Security
- Secure user registration and login using JWT and bcrypt.
- Email OTP verification during registration.
- OTP verification for secure event booking requests.
- Role-based access control for users and administrators.

### User Features
- Browse available events.
- View event details, dates, categories, and ticket availability.
- Request tickets for free and paid events.
- Track pending and confirmed booking requests.
- Cancel bookings.

### Admin Features
- Create, update, and delete events.
- Manage incoming booking requests.
- Approve or reject booking requests.
- Update payment status.
- Monitor pending bookings, revenue, and confirmed paid bookings through the admin dashboard.

### Event & Booking Management
- Support for free and paid events.
- Event descriptions, categories, dates, images, and seating capacity.
- Booking requests require OTP verification.
- Pending booking requests are reviewed by administrators.
- Seat availability is validated to help prevent overbooking.

### Additional Features
- Automated email notifications using Nodemailer.
- Responsive user interface built with React and Tailwind CSS.
- Interactive UI with smooth transitions and micro-interactions.

---

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT, bcrypt |
| Email Services | Nodemailer |
| Development Tools | Git, GitHub, VS Code, Postman |

---

## Project Structure

```text
Eventora-MERN/
│
├── client/                  # React frontend
│   ├── public/
│   ├── src/
│   └── package.json
│
├── server/                  # Node.js and Express backend
│   ├── routes/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
├── Eventora_Postman_Collection.json
├── dfd.png
├── fc.png
├── package.json
├── package-lock.json
└── README.md
```

---

## Getting Started

Follow these instructions to run Eventora locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (comes with Node.js)
- A MongoDB database (local MongoDB or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))

### 1. Clone the Repository

```bash
git clone https://github.com/ashwanisingh63905/Eventora-MERN.git
```

Navigate to the project directory:

```bash
cd Eventora-MERN
```

### 2. Install Dependencies

Install the root dependencies:

```bash
npm install
```

Install the frontend and backend dependencies:

```bash
npm run install:all
```

### 3. Configure Environment Variables

Create a `.env` file inside the `server` directory.

Add the following variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email_address
EMAIL_PASS=your_email_app_password
PORT=5000
```

**Important:**
- Replace the MongoDB URI with your own database connection string.
- Use a secure secret for `JWT_SECRET`.
- For Gmail, generate an App Password and use it as `EMAIL_PASS`.
- Never upload your `.env` file or expose your credentials publicly.

### 4. Run the Application

From the project root directory, execute:

```bash
npm run dev
```

This starts both the frontend and backend using `concurrently`.

**Default local addresses:**

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

### Alternative: Run Frontend and Backend Separately

If you prefer separate terminals:

**Backend:**

```bash
cd server
npm run dev
```

**Frontend:**

```bash
cd client
npm run dev
```

---

## Available Root Commands

| Command | Description |
|---|---|
| `npm run install:all` | Installs frontend and backend dependencies |
| `npm run dev` | Starts frontend and backend together |
| `npm run dev:server` | Starts the backend |
| `npm run dev:client` | Starts the frontend |
| `npm run build` | Builds the frontend |
| `npm run lint` | Runs frontend linting |
| `npm run start` | Starts the backend and frontend preview |

---

## API Testing

An exported Postman collection is included in the repository:

```text
Eventora_Postman_Collection.json
```

Import this file into Postman to explore and test the available API requests.

---

## Acknowledgements

This project is maintained as a fork of the original Eventora MERN repository.

Original repository:
https://github.com/ShivaMani02/Eventora-MERN

The project has been forked and is being maintained with further local setup, documentation, and development changes.

---

## License

Refer to the original repository's license for applicable usage and distribution terms.
