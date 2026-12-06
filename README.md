<div align="center">

# 📚 ZenReads AI

### *An AI-Enhanced Digital Library & Book Rental Platform*

> *“A calm, intelligent reading experience for every user.”*

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-16.2-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.1-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Powered-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Razorpay](https://img.shields.io/badge/Razorpay-Payments-02042B?style=for-the-badge&logo=razorpay&logoColor=3395FF)](https://razorpay.com/)

[Features](#-features) •
[Architecture](#-system-architecture) •
[Tech Stack](#-technology-stack) •
[API Reference](#-api-reference) •
[Getting Started](#-getting-started) •
[Project Structure](#-project-structure)

</div>

---

## ✨ Overview

**ZenReads AI** is a full-stack digital library management and book rental platform combining a **Spring Boot 3** REST backend, an **Angular 16** single-page application, and **Google Gemini AI** for personalized book discovery and conversational support.

Whether you're browsing titles, requesting rentals, checking out with Razorpay, or asking the AI concierge for your next read based on your personal rental and rating history, ZenReads AI streamlines every step with security and resilience built in.

---

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top">

### 📖 Reader Experience
- **Smart Catalog Discovery** — Browse and search books with instant availability status and rental fees.
- **Seamless Rental Workflow** — Submit book rental requests, track approval status, and view complete rental history.
- **Secure Payments** — Integrated **Razorpay** order creation and signature verification (with mock mode support for testing).
- **OTP Verification & Recovery** — Secure account registration and forgot-password flows via **Twilio Verify** & **Gmail SMTP**.
- **Ratings & Feedback** — Rate completed rentals and share reviews.

</td>
<td width="50%" valign="top">

### 🤖 AI Concierge & Admin Suite
- **Context-Aware Gemini Chatbot** — Grounded in the live FAQ base, full book catalog, and the logged-in user's rental & feedback history.
- **Personalized AI Recommendations** — Tailored book suggestions generated dynamically from past reads and ratings.
- **Admin Catalog Control** — Full CRUD management for books with duplicate detection and safe deletion guards.
- **Request & Ops Management** — Approve or reject rental requests, monitor platform metrics, and inspect feedback.
- **Resilient Engineering** — Auto-fallback from MySQL to H2 in-memory DB, AOP execution logging, and JSON catalog seeding on startup.

</td>
</tr>
</table>

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    Client["Angular 16 SPA<br/>(:8081)"] -->|HTTPS / JWT Bearer| Security["Spring Security<br/>JWT Filter & CORS"]
    Security --> Controllers["REST Controllers<br/>(:8080)"]

    subgraph Backend ["Spring Boot 3.0.1 Core"]
        Controllers --> Services["Service Layer<br/>+ AOP LoggingAspect"]
        Services --> Repositories["Spring Data JPA"]
    end

    Repositories -->|"Primary"| MySQL[("MySQL 8<br/>appdb")]
    Repositories -.->|"Auto Fallback (3s timeout)"| H2[("H2 In-Memory<br/>MySQL Mode")]

    Services -->|AI Chat & Recommendations| Gemini["Google Gemini API"]
    Services -->|Orders & Verification| Razorpay["Razorpay SDK"]
    Services -->|SMS OTP| Twilio["Twilio Verify"]
    Services -->|Email OTP & Alerts| SMTP["Gmail SMTP"]
```

---

## 🛠️ Technology Stack

| Layer | Technology | Version / Details |
| :--- | :--- | :--- |
| **Backend Framework** | Spring Boot | `3.0.1` (Web, Data JPA, Validation, AOP, Mail) |
| **Language** | Java | `17` |
| **Security** | Spring Security + JJWT | Stateless JWT Authentication (`jjwt 0.9.1`) |
| **Database** | MySQL / H2 | MySQL 8 primary with automatic H2 (`MODE=MySQL`) fallback |
| **Frontend** | Angular & TypeScript | Angular `16.2`, TypeScript `5.1.3`, RxJS `7.8` |
| **Generative AI** | Google Gemini API | Context-grounded Q&A chatbot & recommendation engine |
| **Payments** | Razorpay Java SDK | `1.4.6` (Order creation, verification & mock toggle) |
| **Verification & Mail** | Twilio SDK & Gmail SMTP | Twilio `9.14.0` + `spring-boot-starter-mail` |
| **Observability** | Logstash Logback Encoder | `7.4` structured JSON logs + AOP method timing |
| **Build Tool** | Maven Wrapper | `./mvnw` |

---

## 📡 API Reference

<details>
<summary><strong>🔐 Authentication & OTP (<code>/api</code>)</strong></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/register` | Register a new user account |
| `POST` | `/api/login` | Authenticate user and issue JWT token |
| `POST` | `/api/request-otp` | Request OTP for verification |
| `POST` | `/api/forgot-password/request-otp` | Request password reset OTP |
| `POST` | `/api/forgot-password/reset` | Reset password with verified OTP |

</details>

<details>
<summary><strong>📚 Books & AI Recommendations (<code>/api/books</code>)</strong></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/books` | Retrieve all books in catalog |
| `GET` | `/api/books/{bookId}` | Get book details by ID |
| `POST` | `/api/books` | Add a new book *(Admin)* |
| `PUT` | `/api/books/{bookId}` | Update an existing book *(Admin)* |
| `DELETE` | `/api/books/{bookId}` | Remove a book *(Admin)* |
| `GET` | `/api/books/recommendations/{userId}` | Get AI-generated book recommendations for user |

</details>

<details>
<summary><strong>📦 Rental Requests (<code>/api/bookrentalrequest</code>)</strong></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/bookrentalrequest` | Create a new book rental request |
| `GET` | `/api/bookrentalrequest` | List all rental requests *(Admin)* |
| `GET` | `/api/bookrentalrequest/user/{userId}` | Get rental history for a specific user |
| `GET` | `/api/bookrentalrequest/{requestId}` | Get rental request details |
| `PUT` | `/api/bookrentalrequest/{requestId}` | Approve / update rental request |
| `DELETE` | `/api/bookrentalrequest/{requestId}` | Cancel / delete rental request |

</details>

<details>
<summary><strong>🤖 AI Chatbot & FAQs (<code>/api</code>)</strong></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/chat` | Send message to Gemini-powered library assistant |
| `GET` | `/api/chat/history/{sessionId}` | Retrieve conversation history for a session |
| `DELETE` | `/api/chat/memory/{sessionId}` | Clear session chat memory |
| `GET` | `/api/faqs` | Fetch platform FAQs |

</details>

<details>
<summary><strong>💳 Payments, Feedback & Stats</strong></summary>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/payment/create-order/{rentalId}` | Create a Razorpay payment order |
| `POST` | `/api/payment/verify` | Verify Razorpay payment signature |
| `POST` | `/api/payment/mock/{rentalId}` | Process mock payment (when `payment.mode=mock`) |
| `POST` | `/api/feedback` | Submit book rental feedback & rating |
| `GET` | `/api/feedback` | Get all feedback entries |
| `GET` | `/api/feedback/user/{userId}` | Get feedback submitted by a user |
| `DELETE` | `/api/feedback/{id}` | Delete feedback entry |
| `GET` | `/api/stats` | Retrieve platform summary statistics |

</details>

---

## ⚙️ Getting Started

### Prerequisites
- **Java Development Kit (JDK)**: `17` or higher
- **Node.js & npm**: Node `18+` / `20+`
- **MySQL 8** *(Optional — if MySQL is unavailable, `DataSourceConfig` automatically falls back to an H2 in-memory database)*

---

### 1. Clone the Repository

```zsh
git clone https://github.com/AaryanPalve5/zenreads-ai.git
cd zenreads-ai
```

---

### 2. Configure Environment & Properties

Create a `.env` file inside `springapp/` for your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

> [!TIP]
> Update `springapp/src/main/resources/application.properties` with your local MySQL, Gmail SMTP, Twilio, and Razorpay credentials if running in live integration mode. For quick local testing, OTP and payment modes support mock configurations (`otp.mode=mock`, `payment.mode=mock`).

---

### 3. Run the Spring Boot Backend

```zsh
cd springapp
./mvnw spring-boot:run
```

The backend API starts at **`http://localhost:8080`** and automatically seeds initial books from `booksDB.json` if the catalog is empty.

---

### 4. Run the Angular Frontend

Open a second terminal window:

```zsh
cd angularapp
npm install
npm start
```

*(Alternatively, run `npm install && npm start` inside `angularapp-redesign/` for the redesigned UI.)*

The web application will be available at **`http://localhost:8081`**.

---

## 📂 Project Structure

```text
zenreads-ai/
├── springapp/                          # Spring Boot 3 Backend
│   ├── src/main/java/com/examly/springapp/
│   │   ├── aspect/                     # AOP request & performance logging
│   │   ├── config/                     # JWT security, CORS, DataSource fallback, DB seeder
│   │   ├── controller/                 # REST API endpoints
│   │   ├── dto/                        # Request & response transfer objects
│   │   ├── exceptions/                 # Custom domain exceptions & global handler
│   │   ├── mapper/                     # Entity ↔ DTO mappers
│   │   ├── model/                      # JPA entities (Book, User, Rental, ChatMessage, etc.)
│   │   ├── repository/                 # Spring Data JPA repositories
│   │   └── service/                    # Business logic, Gemini AI, Razorpay, OTP & Email
│   └── src/main/resources/             # application.properties, seed JSON & logback config
├── angularapp/                         # Angular 16 Frontend
├── angularapp-redesign/                # Redesigned Angular 16 UI
└── README.md
```

---

<div align="center">

Built with ❤️ using **Spring Boot**, **Angular**, and **Google Gemini**

</div>
