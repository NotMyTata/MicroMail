# MicroMail

A simple open-source email platform built with microservices.

## Features

- User authentication
- Send and receive emails
- Inbox and sent mail
- Notifications
- Dockerized setup

## Architecture

```text
Frontend
   |
API Gateway
   |
-----------------------------------------
|            |              |
Auth       Mail       Notification
Service    Service    Service
```

## Tech Stack

- Node.js / NestJS
- PostgreSQL
- RabbitMQ
- React
- Docker Compose

## Getting Started

### Clone the repo

```bash
git clone https://github.com/yourusername/minimail.git
cd minimail
```

### Setup environment variables

```bash
cp .env.example .env
```

### Run with Docker

```bash
docker compose up --build
```

## Services

| Service | Port |
|---|---|
| Auth Service | 3001 |
| Mail Service | 3002 |
| Notification Service | 3003 |
| Frontend | 5173 |

## API Examples

### Login

```http
POST /login
```

### Send Email

```http
POST /emails
```

## Contributing

Pull requests are welcome.

Please read `CONTRIBUTING.md`.

## License

MIT License
