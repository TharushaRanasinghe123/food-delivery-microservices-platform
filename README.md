# 🍔 Scalable Cloud-Native Food Delivery Platform (Microservices Architecture)

A distributed, cloud-native food delivery system built using microservices architecture principles.  
This project demonstrates scalability, fault tolerance, asynchronous communication, and real-world system design patterns used in modern backend engineering.

---

## 🚀 Project Overview

This system models a real-world food delivery platform similar to Uber Eats / DoorDash.

It is designed using:
- Microservices architecture
- Event-driven communication
- Database-per-service pattern
- Containerized deployment

The system is built to demonstrate:
- Scalability under high load
- High availability design
- Secure authentication system
- Synchronous and asynchronous service communication
- Cloud-native deployment principles


---

## 🧩 Microservices

### 👤 User Service
- User registration & authentication
- Role-based access control (Customer / Restaurant / Rider)
- Profile management

---

### 🍽️ Restaurant Service
- Restaurant onboarding
- Menu CRUD operations
- Availability management

---

### 🛒 Order Service
- Order creation & lifecycle management
- Order state machine (Created → Confirmed → Delivered)
- Order history tracking

---

### 💳 Payment Service
- Payment processing simulation
- Refund handling
- Transaction ledger

---

### 🚴 Delivery Service
- Rider assignment
- Live delivery tracking
- ETA calculation

---

### 🔔 Notification Service
- Email / SMS / push notification simulation
- Order status updates

---

### 🔍 Search Service
- Restaurant & menu search
- Geo-based filtering
- Fast query optimization

---

### ⭐ Review Service
- Ratings and reviews
- Post-order feedback system

---

## 🔁 Communication Design

### Synchronous Communication
- REST APIs between services (e.g., User → Order)

### Asynchronous Communication
- Event-driven messaging using Kafka
- Order events trigger:
  - Payment processing
  - Notifications
  - Delivery assignment

---

## 🗄️ Database Design

Each microservice has its own database:

| Service | Database |
|----------|----------|
| User Service | PostgreSQL |
| Order Service | PostgreSQL |
| Restaurant Service | MongoDB |
| Payment Service | PostgreSQL |
| Notification Service | Redis |
| Review Service | MongoDB |

---

## ⚙️ Tech Stack

### Backend
- Java + Spring Boot

### API Gateway
- Spring Cloud Gateway

### Messaging
- Apache Kafka

### Databases
- PostgreSQL
- MongoDB
- Redis

### Containerization
- Docker

### Orchestration (optional / future)
- Kubernetes (Minikube)

### CI/CD
- GitHub Actions

---

## 🔐 Security

- JWT Authentication
- Role-Based Access Control (RBAC)
- Secure API Gateway routing
- Input validation & request filtering

---

## 🐳 Deployment Strategy

- Each microservice is containerized using Docker
- Services communicate via internal Docker network
- Kafka runs as event streaming backbone
- System can be extended to Kubernetes for cloud deployment

---

## 📈 Scalability Features

- Horizontal scaling of individual services
- Stateless microservices design
- Event-driven architecture for decoupling
- Independent service deployment
- Load balancing via API Gateway

---

## 📌 Project Goals

This project is built to demonstrate:

- Real-world microservices system design
- Cloud-native architecture principles
- Distributed system communication patterns
- Scalable backend engineering practices
- Production-ready system thinking

---

## 🛠️ Future Improvements

- Kubernetes deployment (production-grade scaling)
- Monitoring with Prometheus + Grafana
- API rate limiting
- Distributed tracing
- Real payment gateway integration
- Mobile app integration

---

## 👨‍💻 Author

Final Year Computer Engineering Student  
University of Ruhuna, Sri Lanka

---

## ⭐ Note

This project is designed as a **portfolio-grade system** to demonstrate backend engineering, cloud architecture, and distributed systems understanding.
