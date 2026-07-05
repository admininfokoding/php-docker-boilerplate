# PHP Docker Boilerplate

This is a ready-to-use Docker boilerplate for PHP projects, featuring Nginx, PHP-FPM, and MySQL.

## Requirements
- Docker
- Docker Compose

## Quick Start
1. Clone this repository.
2. Run `docker-compose up -d`.
3. Open `http://localhost:8080` in your browser.

## Architecture
- **Nginx**: Web server acting as a reverse proxy for PHP requests.
- **PHP-FPM**: Application server executing PHP scripts.
- **MySQL**: Relational database storage.
