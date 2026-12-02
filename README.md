
# Claim Denial Tracker

A full-stack web application designed to manage, track, and analyze insurance claim denials. It helps users organize claim records, monitor claim statuses, manage appeals, and track follow-up activities through a centralized dashboard.

## 🚀 Project Overview

Claim Denial Tracker simplifies the process of managing insurance claims by providing a centralized platform to track submitted, denied, appealed, and paid claims.

The application aims to improve claim visibility, organize denial information, and make follow-up activities easier to manage.

## ✨ Features

- **Dashboard:** View claim statistics and status summaries.
- **Claim Management:** Create, view, update, and delete claim records.
- **Claim Status Tracking:** Track claims as Submitted, Denied, Appealed, or Paid.
- **Denial Management:** Store and review reasons for claim denials.
- **Appeal Tracking:** Manage appeal records and follow-up activities.
- **Search & Filters:** Search claims and filter them by status.
- **Responsive UI:** Access the application across desktop and mobile devices.
- **Authentication:** Secure user access with JWT-based authentication.

## 🛠️ Technology Stack

**Frontend**
- React.js
- JavaScript
- HTML5
- CSS3

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- PostgreSQL

**Authentication & Tools**
- JSON Web Token (JWT)
- Git & GitHub
- Postman
- VS Code

## 📂 Project Structure

```text
claim-denial-tracker/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── App.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── .gitignore
└── README.md
```

*The folder structure may be updated during development.*

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:
- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/claim-denial-tracker.git
cd claim-denial-tracker
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the server directory:

```env
PORT=5000
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_secret_key
```

### 3. Frontend Setup

Open another terminal:

```bash
cd client
npm install
```

### 4. Run the Application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in another terminal:

```bash
cd client
npm start
```

*Use the scripts configured in the respective `package.json` files. Commands may vary depending on the project setup.*

## 🔗 Planned API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | User login |
| GET | `/api/claims` | Retrieve all claims |
| POST | `/api/claims` | Create a new claim |
| GET | `/api/claims/:id` | Retrieve a specific claim |
| PUT | `/api/claims/:id` | Update claim details |
| DELETE | `/api/claims/:id` | Delete a claim |
| GET | `/api/appeals` | Retrieve appeal records |
| POST | `/api/appeals` | Create an appeal |

## 🗄️ Database Design

The application is planned around three main entities:

- **Users:** Stores user account information.
- **Claims:** Stores claim references, provider details, amounts, submission dates, statuses, and denial reasons.
- **Appeals:** Stores appeal details, appeal status, dates, and notes.

## 🔒 Security

- JWT-based authentication.
- Password hashing.
- Server-side input validation.
- Protected API routes.
- Secure database queries.
- Environment variables for sensitive configuration.

## 🔮 Future Enhancements

- Advanced analytics and dashboard charts.
- CSV and Excel report exports.
- Automated follow-up reminders.
- Claim status notifications.
- Role-based access control.
- Advanced filtering and pagination.

## 👨‍💻 Author

**Aravind Reddy**

- GitHub: [Aravind-Reddy7](https://github.com/Aravind-Reddy7)
- LinkedIn: [Aravind Reddy](https://linkedin.com/in/aravind-reddy-371ab02a9)

---

⭐ If you find this project interesting, feel free to explore the repository!

**Note:** This project is intended for educational and demonstration purposes. Use synthetic data only; do not store real patient information or protected health information (PHI).
