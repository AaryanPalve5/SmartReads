# ZenReads

**ZenReads** – an AI‑enhanced Digital Library Management System.

> *“A calm, intelligent reading experience for every user.”*  

---




## 📚 Project Overview

ZenReads provides a unified platform where users can:

* **Browse** a catalog of books  
* **Request** rentals and view rental history  
* **Pay** securely via Razorpay  
* **Submit** feedback and ratings  

A **Chatbot** powered by Google Gemini offers AI‑based book recommendations and on‑demand assistance.

### Admin Features

* Full CRUD for book catalog  
* Approve / reject rental requests (auto‑reject pending overlapping requests)  
* View user feedback and system logs  

---

## 🛠️ Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| **Backend** | Spring Boot | 3.0.1 |
|             | Spring Data JPA | – |
|             | Spring Security (JWT) | – |
|             | H2 (in‑memory) / MySQL (fallback) | – |
| **Frontend** | Angular | 15+ |
|               | TypeScript | – |
| **AI** | Google Gemini (Chat API) | – |
| **Payments** | Razorpay Java SDK | 1.4.6 |
| **SMS/OTP** | Twilio Verify API | 9.14.0 |
| **Email** | Gmail SMTP (App Password) | – |
| **Build** | Maven Wrapper | – |
| **Logging** | Logstash‑Logback Encoder | 7.4 | 

---

## 📦 Installation & Run

### Prerequisites
* JDK 17  
* Node 20+ & npm  
* MySQL 8 (optional – the app falls back to H2)  

