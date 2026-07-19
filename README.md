# 🐳 PHP Docker Boilerplate

A modern **PHP Docker Boilerplate** for quickly building PHP applications with **Docker**, **MySQL**, and **PDO**.

This project provides a ready-to-use development environment so you can start coding immediately without spending time configuring Apache, PHP, or MySQL manually.

> 📖 **Complete Tutorial (Bahasa Indonesia)**
>
> **How to Connect MySQL Database Using PHP PDO**
>
> https://infokoding.com/tutorial/backend/koneksi-database-mysql-dengan-pdo

---

# ✨ Features

- 🐳 Docker Ready
- ⚡ PHP 8.x
- 🗄️ MySQL Database
- 🔒 Secure PDO Connection
- 📦 Docker Compose Support
- 🔄 Automatic Container Build
- 🌐 Apache Web Server
- 📁 Organized Project Structure
- 🔧 Environment Variables (.env)
- 🚀 Beginner Friendly
- 📖 Open Source

---

# 📚 Documentation

If you're learning PHP backend development, follow the complete tutorial on **InfoKoding**.

## Learn PHP PDO

https://infokoding.com/tutorial/backend/koneksi-database-mysql-dengan-pdo

The tutorial explains:

- Installing Docker
- Docker Compose
- Running PHP in Docker
- MySQL Container
- PHP PDO
- Database Connection
- CRUD Operations
- Prepared Statements
- SQL Injection Prevention
- Best Practices

---

# 📁 Project Structure

```text
php-docker-boilerplate/

├── docker/
├── public/
├── src/
├── config/
├── database/
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── README.md
```

---

# 🚀 Quick Start

Clone repository

```bash
git clone https://github.com/admininfokoding/php-docker-boilerplate.git
```

Go to project

```bash
cd php-docker-boilerplate
```

Start Docker

```bash
docker compose up -d
```

Open browser

```
http://localhost
```

---

# Example PDO Connection

```php
<?php

$host = "mysql";
$db   = "app";
$user = "root";
$pass = "password";

$pdo = new PDO(
    "mysql:host=$host;dbname=$db;charset=utf8mb4",
    $user,
    $pass,
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
    ]
);
```

For a detailed explanation of each line, visit the complete tutorial:

📖 https://infokoding.com/tutorial/backend/koneksi-database-mysql-dengan-pdo

---

# Why PDO?

PDO provides:

- Database Abstraction
- Prepared Statements
- SQL Injection Protection
- Better Error Handling
- Multiple Database Drivers
- Object-Oriented API

---

# 🌍 About InfoKoding

**InfoKoding** is an Indonesian platform that provides free tutorials, developer tools, networking guides, and backend programming resources.

Useful Resources

🌐 Website

https://infokoding.com

📚 Backend Tutorials

https://infokoding.com/tutorial/backend

🐘 PHP Tutorials

https://infokoding.com/tutorial/backend/koneksi-database-mysql-dengan-pdo

🛠️ Free Developer Tools

https://infokoding.com/tools

🔐 Secure Password Generator

https://infokoding.com/tools/password-generator

---

# Related Tutorials

If you're interested in PHP development, you may also like:

- PHP Basics
- Docker for PHP
- MySQL Tutorial
- PHP PDO CRUD
- SQL Injection Prevention
- REST API with PHP
- Authentication System
- Session Management

Browse more tutorials:

https://infokoding.com/tutorial

---

# Contributing

Contributions are welcome.

Feel free to fork this repository and submit a Pull Request.

---

# License

MIT License

---

⭐ If this project helps you, please consider giving it a Star.

Made with ❤️ by **InfoKoding**

https://infokoding.com
