# Hotel Management System

A high-performance, modular full-stack application designed to streamline hotel operations. Built with a scalable architecture, it manages guest bookings, food service, function halls, transport, and AI-driven concierge support.

[![Architecture diagram of satyanarayana2712/hotel-management-system](https://gitdiagram.com/satyanarayana2712/hotel-management-system/diagram.png)](https://gitdiagram.com/satyanarayana2712/hotel-management-system?utm_source=readme&utm_medium=picture)

---

## 🛠 Tech Stack

*   **Frontend:** React, Vite, Tailwind CSS, Framer Motion
*   **Backend:** Django, Django REST Framework (DRF)
*   **Database:** PostgreSQL (Neon Cloud)
*   **Authentication:** JWT (JSON Web Tokens)
*   **AI Integration:** Google Gemini API
*   **Deployment:** Render

---

## 🏗 System Architecture

The project follows a **Decoupled Client-Server Architecture**:

1.  **Client Tier (React):** A responsive Single Page Application (SPA) providing a polished user experience. State management is handled via React hooks and browser `localStorage`.
2.  **API Tier (Django REST Framework):** A robust backend providing RESTful endpoints, versioned under `/api/v1/`. It manages business logic, authentication, and database interaction.
3.  **Data Tier (PostgreSQL):** A relational database designed to maintain data integrity across complex relationships (Users, Rooms, Bookings, Orders).

---

## 📂 Project Structure

```text
hotel-management-system/
├── backend/            # Django project
│   ├── apps/           # Modular domain apps (users, rooms, bookings, food, etc.)
│   ├── config/         # Project settings and URL routing
│   └── manage.py       # Django CLI
├── frontend/           # React application
│   ├── src/            # Components, pages, and services
│   └── package.json    # Frontend dependencies
└── docs/               # API documentation (Postman collections)
```

---

## ✨ Core Features

*   **Guest Lifecycle Management:** Intuitive room booking, function hall reservations, and food ordering.
*   **Admin Dashboard:** Comprehensive control over hotel assets, user management, and service coordination.
*   **Role-Based Access Control (RBAC):** Secure separation between customer and administrative functionalities.
*   **AI Concierge:** Real-time guest support powered by the Gemini API.
*   **Versioned APIs:** Future-proofed endpoint management (`/api/v1/`).

---

## 🚀 Getting Started

### Prerequisites
*   Python 3.12+
*   Node.js 20+

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # or .\venv\Scripts\activate on Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 📄 License
This project is for educational and internship purposes.
