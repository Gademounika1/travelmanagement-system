🚗 Travel Management System

A full-stack Travel Management System designed to simplify trip planning and travel management. The application allows users to explore travel destinations, plan trips, manage bookings, and view their travel details through an intuitive web interface.

The system consists of a Frontend, Backend REST API, and Database, with Docker support for containerized development and deployment.

🏗️ Project Architecture
travel-management/
│
├── frontend/                 # Frontend application
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
│
├── backend/                  # Backend REST API
│   ├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml        # Docker services configuration
├── .env.example              # Environment variables
└── README.md

🚀 Features
👤 User Features

User registration and login

JWT-based authentication

Browse travel destinations

Search and filter destinations

View destination details

Create and manage travel plans

View booking details

Manage travel history

🌍 Destination Management

Add travel destinations

Update destination information

Delete destinations

View destination details

Search destinations by location or category

🗓️ Trip Management

Create travel plans

Select destinations

Manage trip dates

Track planned trips

View upcoming and completed trips

📋 Booking Management

Create travel bookings

View booking details

Update booking information

Cancel bookings

View booking history

🔐 Admin Features

Admin authentication

Manage users

Manage destinations

Manage travel packages

Manage bookings

Monitor travel activities

🛠️ Technologies
Frontend

React.js

JavaScript

HTML5

CSS3

Axios

Backend

Node.js

Express.js

RESTful APIs

JWT Authentication

Database

MongoDB

DevOps

Docker

Docker Compose

Git / GitHub

🔄 Application Flow
                    ┌──────────────────┐
                    │     Frontend     │
                    │    React.js      │
                    └────────┬─────────┘
                             │
                             │ REST API
                             ▼
                    ┌──────────────────┐
                    │     Backend      │
                    │ Node.js/Express  │
                    └────────┬─────────┘
                             │
                             │ Database Queries
                             ▼
                    ┌──────────────────┐
                    │     MongoDB      │
                    └──────────────────┘

🐳 Running with Docker
1. Clone the repository
git clone <your-repository-url>
cd travel-management

2. Configure environment variables

Create a .env file using .env.example.

PORT=5000
MONGO_URI=mongodb://mongodb:27017/travel-management
JWT_SECRET=your_secret_key

3. Start the application
docker compose up --build


Application services:

Frontend  → http://localhost:3000
Backend   → http://localhost:5000
MongoDB   → localhost:27017

4. Stop the application
docker compose down


To remove containers and database volumes:

docker compose down -v

🐳 Docker Compose

Example docker-compose.yml:

services:

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - MONGO_URI=mongodb://mongodb:27017/travel-management
      - JWT_SECRET=your_secret_key
    depends_on:
      - mongodb

  mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:

🔌 API Endpoints
Authentication
Method	Endpoint	Description
POST	/api/auth/register	Register a new user
POST	/api/auth/login	Login user
GET	/api/auth/me	Get current user
Destinations
Method	Endpoint	Description
GET	/api/destinations	Get all destinations
GET	/api/destinations/:id	Get destination details
POST	/api/destinations	Add destination
PUT	/api/destinations/:id	Update destination
DELETE	/api/destinations/:id	Delete destination
Trips
Method	Endpoint	Description
POST	/api/trips	Create a trip
GET	/api/trips	Get trips
GET	/api/trips/my-trips	Get user's trips
PUT	/api/trips/:id	Update trip
DELETE	/api/trips/:id	Delete trip
Bookings
Method	Endpoint	Description
POST	/api/bookings	Create booking
GET	/api/bookings	Get bookings
GET	/api/bookings/my-bookings	Get user's bookings
PUT	/api/bookings/:id	Update booking
DELETE	/api/bookings/:id	Cancel booking
🔐 Authentication

The application uses JWT-based authentication.

User Login
    ↓
Backend validates credentials
    ↓
JWT token generated
    ↓
Frontend stores token
    ↓
Token included in protected API requests


Protected requests use:

Authorization: Bearer <token>

💻 Local Development
Frontend
cd frontend
npm install
npm run dev

Backend
cd backend
npm install
npm run dev


Make sure MongoDB is running locally and the required environment variables are configured.

📁 Backend Structure
backend/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   ├── config/
│   └── app.js
│
├── .env
├── Dockerfile
└── package.json

📁 Frontend Structure
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── services/
│   ├── hooks/
│   ├── context/
│   ├── assets/
│   └── App.jsx
│
├── public/
├── Dockerfile
└── package.json

🔒 Security

JWT-based authentication

Password hashing

Protected admin routes

Input validation

Environment variables for sensitive configuration

API authorization

CORS configuration

🚀 Future Enhancements

Online payment integration

Hotel and flight booking

Google Maps integration

Travel recommendations

Weather information

Email booking notifications

Reviews and ratings

Travel expense tracking

AI-based itinerary recommendations

Cloud deployment

👨‍💻 Author

Your Name

GitHub: https://github.com/Gademounika1

📄 License

This project is available under the MIT License.
