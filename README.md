# 📘 Wiki.js with PostgreSQL (Docker Compose)

This repository provides a ready-to-use **Docker Compose stack** to run [Wiki.js](https://js.wiki/) – a modern and powerful wiki application – backed by a **PostgreSQL** database.

The setup is lightweight, persistent, and suitable for both **local development** and **small production deployments**.

---

## ✨ Features

* **Wiki.js v2** served on port `8001`.
* **PostgreSQL 17 (Alpine)** as the database backend.
* **Persistent storage** with a named Docker volume (`db-data`).
* **Automatic restarts** for resilience (`restart: unless-stopped`).
* Simple, self-contained stack (just two services).

---

## 🚀 Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### 2. Launch the stack

```bash
docker compose up -d
```

### 3. Access Wiki.js

Open [http://localhost:8001](http://localhost:8001) in your browser.
On first run, you’ll be guided through the initial setup wizard.

---

## ⚙️ Configuration

### Database (PostgreSQL)

The `db` service initializes with:

* **Database name:** `wiki`
* **Username:** `wikijs`
* **Password:** `wikijsrocks`

These values are also set in the Wiki.js service environment variables.

> 💡 For production, use a `.env` file or Docker secrets to avoid hardcoding credentials.

### Wiki.js

* Exposed on **host port 8001** (mapped to container port 3000).
* Configured to connect to the `db` service over Docker’s internal network.

---

## 📂 Data Persistence

A named Docker volume `db-data` is used to persist PostgreSQL data:

```yaml
volumes:
  db-data:
```

This ensures data is not lost when containers are restarted or recreated.

---

## 🔒 Security Recommendations

* Change the default database password (`wikijsrocks`).
* Store credentials in an `.env` file instead of inside `docker-compose.yml`.
* Use a reverse proxy (e.g., Traefik, Nginx) with HTTPS in production.
* Enable container logging for monitoring (logging is disabled for DB in this config).

---

## 🛠️ Useful Commands

* Start services:

  ```bash
  docker compose up -d
  ```
* Stop services:

  ```bash
  docker compose down
  ```
* View logs:

  ```bash
  docker compose logs -f wiki
  ```
* Remove everything (including the volume):

  ```bash
  docker compose down -v
  ```

---

## 🤝 Contributing

Feel free to open issues or submit pull requests to improve this setup (e.g., adding Traefik, TLS, or advanced configuration).

---

## 📜 License

This project is provided **as-is**. You are free to adapt it to your own environment.
