# Bus Booking System

A full-stack web-based Bus Booking System designed to simplify online bus reservations through route searching, real-time seat availability, interactive seat selection, and digital ticket generation.

## Overview

The Bus Booking System provides a convenient platform for passengers to search for buses, check seat availability, select seats, and manage their bookings.

The application uses real-time communication to keep seat availability updated and generates QR-based digital tickets for a smoother booking experience.

## Features

- **User-Friendly Interface:** Responsive frontend built with React.js.
- **Route Search:** Search for buses and available routes.
- **Seat Selection:** Interactive seat selection for passengers.
- **Real-Time Seat Availability:** WebSocket-based updates using Django Channels.
- **Digital Tickets:** QR code-based ticket generation.
- **SMS Integration:** SMS notifications for booking-related updates.
- **Backend APIs:** RESTful APIs for booking and application operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Django | Backend framework |
| Django REST Framework | REST API development |
| Django Channels | Real-time communication |
| WebSockets | Live seat availability updates |
| QR Code | Digital ticket generation |
| SMS Integration | Booking notifications |

## System Workflow

1. User accesses the bus booking application.
2. Searches for available buses using route details.
3. Views available buses and seat information.
4. Selects preferred seats.
5. Completes the booking process.
6. Receives a digital ticket with a QR code.
7. Receives booking-related SMS notifications.

## Project Structure

```text
bus-booking-system/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── manage.py
│   ├── apps/
│   └── requirements.txt
│
├── README.md
└── .gitignore
```

*Note: Update the structure to match your actual repository.*

## Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd bus-booking-system
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run migrations:

```bash
python manage.py migrate
```

Start the backend:

```bash
python manage.py runserver
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
npm start
```

*Adjust the frontend start command according to your actual React setup.*

## Real-Time Communication

Django Channels and WebSockets are used to support real-time seat availability updates.

This helps users receive updated seat information without manually refreshing the application.

## Future Improvements

- Online payment gateway integration.
- User authentication and profile management.
- Booking history and cancellation.
- Admin dashboard for bus and route management.
- Improved deployment and scalability.

## Contribution

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request with a clear description.

## Author

**Regonda Shiva**

GitHub: https://github.com/regondashiva

---

If you find this project useful, consider giving the repository a star!
