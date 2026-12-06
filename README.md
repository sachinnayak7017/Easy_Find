# 🔍 Khooya Paaya — Lost & Found Portal

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0-6DB33F?logo=springboot) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6-6DB33F?logo=springsecurity) ![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?logo=thymeleaf)

**Khooya Paaya** is a community web platform that helps people **report lost or found items and reconnect them with their owners**. Users post an item with a photo, description, time and contact number; anyone can browse the feed and get in touch.

---

## ✨ Features

### 📌 Post Management
- Create a lost / found post with **image upload**, description, time and contact number
- Edit and delete your own posts
- Public **feed of all posts** in a social-style layout
- Personal dashboard listing your posts

### 🔐 Authentication & Security
- Registration and login with **Spring Security**
- **Role-based access** (`USER`, `ADMIN`)
- Passwords hashed with **BCrypt**
- **Forgot password** with e-mail OTP verification
- Change-password screens

### 🛠️ Admin Panel
- View all registered users and their details
- Delete users
- Admin profile and password management

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring MVC, Spring Data JPA |
| Security | Spring Security 6, BCrypt |
| Frontend | Thymeleaf, HTML5, CSS3, JavaScript |
| Database | MySQL 8 (images stored as BLOB) |
| Utilities | JavaMail (OTP), Lombok |

## 🏗️ Project Structure

```
src/main/java/com/spring
├── Config/       # Security config, custom UserDetails, success handler
├── controller/   # Home, User, Admin, ForgotPassword controllers
├── service/      # Users, posts, OTP e-mail
├── dao/          # JPA repositories
├── entity/       # User, PostClass
└── helper/       # Session/message helpers
```

## ⚙️ Getting Started

### Prerequisites
- Java 17+
- Maven 3.8+ (or use the bundled `mvnw`)
- MySQL 8

### 1. Clone
```bash
git clone https://github.com/sachinnayak7017/khooya-paaya.git
cd khooya-paaya
```

### 2. Configure environment
Secrets are **never** stored in code. Copy `.env.example` and set the values as environment variables:

| Variable | Description |
|---|---|
| `DB_URL` | JDBC URL, e.g. `jdbc:mysql://localhost:3306/hackathon` |
| `DB_USERNAME` / `DB_PASSWORD` | MySQL credentials |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | Gmail address + [App Password](https://myaccount.google.com/apppasswords) for OTP mails |

```bash
# Linux / macOS / Git Bash
export DB_PASSWORD=yourpass MAIL_USERNAME=you@gmail.com MAIL_PASSWORD=yourapppass
```

### 3. Run
```bash
./mvnw spring-boot:run
```
Open **http://localhost:8081**. Tables are created automatically (`ddl-auto=update`).

## 🗺️ Roadmap
- [ ] Search & filter posts by category / location
- [ ] "Mark as returned" status
- [ ] In-app chat between finder and owner
- [ ] Cloud image storage (S3 / Cloudinary)

## 👨‍💻 Author
**Sachin Kumar** — Java Full Stack Developer
[GitHub](https://github.com/sachinnayak7017) · [LinkedIn](https://www.linkedin.com/in/sachin-kumar-860541286)

⭐ If you like this project, please give it a star!
