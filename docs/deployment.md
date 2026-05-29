# Deployment Documentation

## Production Environment

The application is deployed on a Linux VPS environment.

## Server Stack

* Ubuntu Server
* Nginx
* Gunicorn
* Python Virtual Environment
* MariaDB

## Deployment Flow

```text
Developer
   │
   ▼
GitHub Repository
   │
   ▼
VPS Server
   │
   ▼
Nginx
   │
   ▼
Gunicorn
   │
   ▼
Django Application
   │
   ▼
MariaDB
```

## Frontend Deployment

The frontend is built using Next.js and deployed in production mode.

### Process

1. Pull latest changes from repository
2. Install dependencies
3. Build production version
4. Start application
5. Verify deployment

---

## Backend Deployment

The backend is deployed using Django and Gunicorn.

### Process

1. Pull latest changes
2. Activate virtual environment
3. Install requirements
4. Run migrations
5. Collect static files
6. Restart Gunicorn
7. Verify API availability

---

## Security Considerations

* Environment variables are not included in public repositories.
* Credentials are stored securely on the server.
* Database access is restricted.
* HTTPS is enabled.
* Sensitive configuration files remain private.

## Monitoring

Deployment verification includes:

* API availability checks
* Frontend accessibility
* Database connectivity
* Nginx status
* Gunicorn status

## Domain

Production Website:

https://hermanprimo.dev
