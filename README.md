## Real-Time Chat App (MERN + Microservices)

A production-ready real-time messaging application built using a microservices architecture. The system is fully scalable, event-driven, and ready for cloud deployment with support for real-time communication & OTP-based authentication.

---

## Features

- **Real-time Chat** using Socket.IO
- **OTP-based Email Authentication**
- **Microservices Architecture** with RabbitMQ for service communication
- **Redis Caching** for improved performance
- **Scalable and Modular Backend**
- **Responsive UI** with Next.js
- **Fully Deployed** on AWS

---

## Architecture Overview

Frontend → Next.js (TypeScript + Tailwind CSS)
Microservices → User, Chat & Mail Services (Node.js / Express)
Communication → RabbitMQ (async microservice messaging)
Auth → OTP-based email verification
Cache Layer → Redis (performance boost)
Real-Time → Socket.IO
Database → MongoDB (Mongoose)
Deployment → AWS-ready architecture

---


---

## Setup

### 1. Clone the Repository
```bash
git clone <repo-url>
cd backend
cd chat
npm install
cd ../mail
npm install
cd ../user
npm install
PORT=5000
MONGO_URI=<your_mongodb_connection_string>
RABBITMQ_URI=<your_rabbitmq_connection_string>
REDIS_URI=<your_redis_connection_string>
# Start User Service
cd user
npm run dev

# Start Mail Service
cd ../mail
npm run dev

# Start Chat Service
cd ../chat
npm run dev
```

Deployment

The app is fully deployable on AWS.
Each service is modular, making scaling and maintenance easy.

