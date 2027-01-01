# 🏨 Enterprise Hotel Management System

A robust, enterprise-grade full-stack hotel management platform engineered to automate and optimize every facet of hotel operations—from guest reservations and dynamic room management to food ordering, concierge support, and analytics.

[![Architecture diagram of satyanarayana2712/hotel-management-system](https://gitdiagram.com/satyanarayana2712/hotel-management-system/diagram.png)](https://gitdiagram.com/satyanarayana2712/hotel-management-system?utm_source=readme&utm_medium=picture)

---

## 🌟 Executive Summary
Modern hospitality demands seamless digital experiences and reliable backend coordination. This project delivers a production-ready solution featuring a decoupled architecture, strict role-based access control, secure JWT authentication, versioned REST endpoints, and an integrated AI concierge.

---

## 🚀 Key Features & Capabilities

*   **🔒 Enterprise Authentication & Security:** Secure user registration, password hashing, and stateless token-based sessions using JSON Web Tokens (JWT).
*   **👥 Role-Based Access Control (RBAC):** Distinct permission layers separating customer actions (booking, ordering) from administrative operations (inventory management, staff oversight).
*   **🛏️ Comprehensive Resource Booking:** End-to-end management for luxury rooms, function halls, and transport/driver allocation.
*   **🍽️ Integrated Dining & Ordering System:** Real-time food menu browsing, category-based filtering, cart management, and status-tracked room delivery orders.
*   **🤖 AI-Powered Concierge:** Contextual assistant leveraging the Google Gemini API to answer guest inquiries and assist with hotel navigation.
*   **🌐 Versioned API Design:** Scalable API routing under `/api/v1/` ensuring backward compatibility and clean maintenance.

---

## 🏛️ System Architecture & Design

The application implements a **Decoupled Client-Server Architecture** designed for horizontal scalability, high availability, and separation of concerns:

```text
┌────────────────────────────────────────────────────────┐
│                   Client Layer (SPA)                   │
│         React 19 / Vite / Tailwind CSS / Axios         │
└───────────────────────────┬────────────────────────────┘
                            │ HTTPS / REST (JSON)
                            ▼
┌────────────────────────────────────────────────────────┐
│                 API Gateway & Backend                  │
│       Django & Django REST Framework (DRF) / JWT       │
└───────────────────────────┬────────────────────────────┘
                            │ SQL / ORM Pool
                            ▼
┌────────────────────────────────────────────────────────┐
│                     Data Tier                          │
│               PostgreSQL (Neon Cloud)                  │
└────────────────────────────────────────────────────────┘
```

### 📊 Database Entity-Relationship (ER) Model

The core relational structure mapping users, rooms, bookings, food orders, and payments:

```text
┌──────────────┐         1:N         ┌──────────────┐
│     User     │────────────────────▶│   Booking    │
│  (Custom)    │                     │  (Rooms/etc) │
└──────┬───────┘                     └──────────────┘
       │
       │ 1:N
       ▼
┌──────────────┐         1:N         ┌──────────────┐
│  FoodOrder   │────────────────────▶│  OrderItem   │
└──────────────┘                     └──────┬───────┘
                                            │ N:1
                                            ▼
                                     ┌──────────────┐
                                     │   FoodItem   │
                                     │    (Menu)    │
                                     └──────────────┘
```

*   **User ── Booking (1:N):** A registered user can place multiple room or hall reservations.
*   **User ── FoodOrder (1:N):** A user can place multiple food orders during their stay.
*   **FoodOrder ── OrderItem (1:N):** Each food order contains multiple individual menu items with specific quantities and prices.
*   **FoodItem ── OrderItem (1:N):** Menu items are referenced across multiple customer order items.

---

## 📂 Modular Project Structure

The backend is structured into domain-driven Django apps, keeping code cleanly isolated and maintainable:

```text
hotel-management-system/
├── backend/                        # Django REST Backend
│   ├── apps/
│   │   ├── users/                  # Custom User model & JWT Auth
│   │   ├── rooms/                  # Room inventory & availability
│   │   ├── bookings/               # Reservation workflows
│   │   ├── food/                   # Menu items, orders, items
│   │   ├── payments/               # Transaction tracking
│   │   └── ai_assistant/           # Gemini AI concierge integration
│   ├── config/                     # Global settings, wsgi, and routing
│   ├── manage.py                   # Django management utility
│   ├── requirements.txt            # Python dependencies
│   └── Procfile                    # Render production process file
├── frontend/                       # React / Vite Client Application
│   ├── src/
│   │   ├── components/             # Reusable UI elements (Navbar, Toast, Chatbot)
│   │   ├── pages/                  # Views (Dashboard, Rooms, FoodMenu, Login)
│   │   ├── services/               # Axios API client configuration
│   │   └── routes/                 # Protected routing & Guards
│   ├── package.json                # Node dependencies & scripts
│   └── vite.config.js              # Vite bundler configuration
└── docs/                           # Documentation & Postman collections
```

---

## 🧰 Technology Stack Rationale

| Layer | Technology | Why Chosen |
| :--- | :--- | :--- |
| **Frontend** | React 19 + Vite + Tailwind CSS | Component reusability, lightning-fast HMR builds, and utility-first responsive styling. |
| **Backend** | Django & DRF | "Batteries-included" security features (CSRF, XSS protection), robust ORM, and rapid REST API creation. |
| **Database** | PostgreSQL | Enterprise relational integrity, ACID compliance, and robust handling of complex relational schemas. |
| **Auth** | SimpleJWT | Stateless token authentication, perfect for decoupled SPA-to-API communication. |
| **AI** | Google Gemini SDK | High-performance contextual understanding for the smart concierge feature. |
| **Deployment**| Render & Neon | Cloud-native hosting with automated pipelines and managed database scaling. |

---

## 🏃‍♂️ Quick Start Guide

### Prerequisites
*   Python **3.12+**
*   Node.js **20+**
*   PostgreSQL instance

### 1. Backend Setup (Django)
```bash
cd backend
python -m venv venv
# Activate virtual environment:
# On Windows: .\venv\Scripts\activate
# On macOS/Linux: source venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
*(Backend runs at `http://127.0.0.1:8000/`)*

### 2. Frontend Setup (React)
```bash
cd frontend
npm install
npm run dev
```
*(Frontend runs at `http://localhost:5173/`)*

---

## 🔑 Demo Credentials
For testing and demonstration purposes:
*   **Admin Access:** `admin101@gmail.com` / `Password@123`
*   **Customer Access:** `customer101@gmail.com` / `Password@123`

---

## 📈 Scalability & Future Roadmap
*   **Redis Caching:** Introduce caching for high-frequency reads (room availability lists, menu items) to minimize DB load.
*   **Containerization:** Package services with Docker and Docker Compose for uniform staging and production environments.
*   **Automated Testing:** Expand unit test coverage (pytest for backend, Vitest for frontend) to support CI/CD pipelines.
