
# Jira Data Center Swagger UI

A self-hosted Swagger UI for exploring and testing Jira Data Center REST APIs using Personal Access Tokens (PAT).

## Features

- Swagger UI for Jira Data Center REST API
- PAT (Bearer Token) authentication
- Nginx reverse proxy to avoid browser CORS issues
- HTTPS certificate verification for Jira
- Collapsed API endpoints by default
- Docker Compose deployment

## Requirements

- Docker Engine
- Docker Compose v2
- Jira Data Center
- Jira Personal Access Token
- Jira SSL certificate (if using a private or self-signed CA)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/jira-swagger.git
cd jira-swagger
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and configure your Jira connection:

```env
JIRA_HOST=your-jira-server-ip
JIRA_HOSTNAME=jira.example.local
JIRA_CERT_PATH=/absolute/path/to/jira.crt
```

### 3. Add Jira certificate

Place your Jira CA certificate at the path specified by `JIRA_CERT_PATH`.

### 4. Start services

```bash
docker compose up -d
```

### 5. Open Swagger UI

Open:

```text
http://localhost:8085
```

## Authentication

1. Open Swagger UI.
2. Click **Authorize**.
3. Enter your Jira Personal Access Token.
4. Click **Authorize** again.

Do not include the `Bearer ` prefix; Swagger adds it automatically.

## Configuration

- `JIRA_HOST`: Jira server IP or hostname used by Nginx to connect.
- `JIRA_HOSTNAME`: Jira hostname used for TLS verification and the HTTP Host header.
- `JIRA_CERT_PATH`: Absolute path to the Jira CA certificate on the Docker host.

## Security

- Never commit `.env`, PATs, private keys, or certificates.
- Use a Jira service account with read-only permissions.
- Do not expose this service publicly without HTTPS and appropriate access controls.

## License

MIT
