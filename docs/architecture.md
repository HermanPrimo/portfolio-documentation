# System Architecture

## Overview

The project follows a decoupled architecture where the frontend and backend operate independently and communicate through a REST API.

## Architecture Diagram

```text
User
  │
  ▼
Nginx
  │
  ▼
Next.js Frontend
  │
  ▼
Django REST API
  │
  ▼
MariaDB
```

## Components

### Frontend Layer

The frontend is responsible for:

* Rendering the user interface
* Displaying projects and blog content
* SEO optimization
* Responsive design
* Consuming backend APIs

Technology:

* Next.js
* TypeScript
* Tailwind CSS

---

### Backend Layer

The backend is responsible for:

* Managing business logic
* Serving API endpoints
* Managing projects and blog content
* Handling administration tasks
* Managing uploaded media

Technology:

* Django
* Django REST Framework

---

### Database Layer

The database stores:

* Projects
* Blog posts
* Categories
* Images
* Metadata

Technology:

* MariaDB

---

## Design Principles

* Separation of concerns
* Scalability
* Maintainability
* Security
* Performance optimization

## Benefits

* Independent frontend and backend deployment
* Easier maintenance
* Better scalability
* Improved development workflow
