# 👋 Hi, I'm Kirill! Backend / Go Developer

<p align="left">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=00ADD8&width=550&lines=Building+concurrent+APIs+with+Go+%26+Echo;Distributed+Systems+%7C+PostgreSQL+%26+Redis;Event-Driven+Architecture+%7C+RabbitMQ+%26+gRPC" alt="Typing SVG" />
  </a>
</p>

---

* 💻 **Backend Developer** focused on building reliable, concurrent web services and distributed systems.
* ⚡ Experienced with distributed locking (`Redis SETNX`), transactional data integrity (`PostgreSQL FOR UPDATE`), and asynchronous microservices (`RabbitMQ` + `gRPC`).
* 💼 Open to **Junior Go Developer / Backend Intern** roles (Part-time 20–30h/week or Remote).

### 🚀 Tech Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=google&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

### 🔥 Featured Project

#### [Seatly — Concurrent Ticket Booking System](https://github.com/KirillS13/Ticket-app)
A full-stack ticket reservation platform built to prevent race conditions under high concurrent load:
* **Two-Layer Concurrency Control:** Distributed 5-minute seat holds in **Redis** (`SETNX`) paired with atomic **PostgreSQL** row-level locking (`SELECT ... FOR UPDATE`).
* **Event-Driven Microservices:** Asynchronous ticket processing via **RabbitMQ** and a standalone **gRPC** QR-code generation service.
* **Observability & CI/CD:** **Prometheus** metrics and automated **GitHub Actions** pipeline (`go vet`, `-race` concurrency tests, Docker image builds).

### 📫 Get in Touch

* **Telegram:** [@KaBaN4Ik_2](https://t.me/@KaBaN4Ik_2)
* **Email:** furtunaceril@gmail.com
