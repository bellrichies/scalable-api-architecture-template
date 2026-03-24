# Scalable API Architecture Template

A production-grade reusable backend template for building secure, modular, scalable REST APIs with PHP using MVC architecture, service layers, middleware, RBAC, validation, centralized exception handling, and API versioning.

## Overview

This project provides a strong backend foundation for building production-ready APIs. It is designed to help developers start new backend systems faster without repeatedly rebuilding core infrastructure such as authentication, authorization, routing, validation, middleware, and versioning.

It follows clean architecture principles with thin controllers, service-layer business logic, modular routing, and reusable middleware.

## Core Features

- Modular MVC structure
- Service layer abstraction
- Middleware pipeline
- Authentication and authorization (RBAC)
- Centralized validation and error handling
- API versioning support
- Standardized JSON API responses
- Pagination, filtering, and sorting support
- Environment-based configuration
- Reusable base classes and utilities
- Database migrations and seeders
- Health check and system endpoints

## Tech Stack

- PHP 8.2+
- MySQL 8+
- Composer
- PSR-4 autoloading
- vlucas/phpdotenv

## Architecture

```text
Client
  ↓
public/index.php
  ↓
Bootstrap / App Kernel
  ↓
Router
  ↓
Global Middleware
  ↓
Route Middleware
  ↓
Controller
  ↓
Service Layer
  ↓
Repository / Model
  ↓
Database
```

## Project Stucture

```text
scalable-api-architecture-template/
├── app/
│   ├── Core/
│   ├── Exceptions/
│   ├── Middleware/
│   ├── Services/
│   ├── Repositories/
│   ├── Models/
│   ├── Http/
│   │   ├── Controllers/Api/V1/
│   │   ├── Controllers/Api/V2/
│   │   ├── Requests/
│   │   └── Resources/
│   └── Support/
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── routes/
├── storage/
├── tests/
├── public/
├── docs/
├── .env.example
├── composer.json
└── README.md
```

**Installation**
1. Clone the repository
   
```bash
git clone https://github.com/yourname/scalable-api-architecture-template.git
cd scalable-api-architecture-template
```

3. Install dependencies

```bash
composer install
```

4. Create environment file

```bash
cp .env.example .env
```

Update your database credentials and application settings in .env.

4. Generate application key
Set APP_KEY manually or via your own helper script.

5. Create database
Create a MySQL database, for example:
```bash
CREATE DATABASE scalable_api_template;
```

6. Run migrations
Execute SQL migration files in order from database/migrations/.

7. Seed the database
Run your seeders to create:

```text
default roles
default permissions
super admin user
```

8. Start local server
```bash
composer run serve
```

The API will now be available at:
http://localhost:8000
Environment Variables

Example .env values:
```text
APP_NAME="Scalable API Architecture Template"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scalable_api_template
DB_USERNAME=root
DB_PASSWORD=

AUTH_TOKEN_EXPIRES_IN=60
REFRESH_TOKEN_EXPIRES_IN=10080
```

## API Versioning
This template supports URI-based versioning:
```text
/api/v1
/api/v2
```

This makes it easy to evolve the API without breaking existing clients.
```text
Core Modules

Auth
Register
Login
Logout
Refresh token
Forgot/reset password
Current user endpoint
Change password


Users
User CRUD
Profile management
Status updates
Role assignment

Roles
Role CRUD
Assign permissions to roles


Permissions
Permission CRUD

System
Health check
API version info
Authentication

```
The template uses bearer token authentication.
Best practices implemented:
```text
hashed token storage
token expiration
token revocation
request-level authenticated user resolution
```

## Authorization

RBAC is built in.

```text
A user can have one or more roles.
A role can have one or more permissions.


Examples:
users.view
users.create
roles.update
permissions.delete
```

Middleware examples:
```bash
auth
role:super-admin
permission:users.create
Standard API Response Format
```
```bash
Success
{
  "status": "success",
  "message": "Request successful",
  "data": {},
  "meta": {},
  "errors": null
}
```

```bash
Error
{
  "status": "error",
  "message": "Validation failed",
  "data": null,
  "meta": null,
  "errors": {
    "email": ["The email field is required."]
  }
}
```
Main Endpoints
```text

Health
GET /api/v1/health
GET /api/v1/version

Auth
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
GET /api/v1/auth/me
POST /api/v1/auth/forgot-password
POST /api/v1/auth/reset-password
POST /api/v1/auth/change-password

Users
GET /api/v1/users
POST /api/v1/users
GET /api/v1/users/{id}
PUT /api/v1/users/{id}
PATCH /api/v1/users/{id}
DELETE /api/v1/users/{id}
PATCH /api/v1/users/{id}/status
POST /api/v1/users/{id}/roles
DELETE /api/v1/users/{id}/roles/{roleId}

Profile
GET /api/v1/profile
PATCH /api/v1/profile

Roles
GET /api/v1/roles
POST /api/v1/roles
GET /api/v1/roles/{id}
PUT /api/v1/roles/{id}
DELETE /api/v1/roles/{id}
POST /api/v1/roles/{id}/permissions
DELETE /api/v1/roles/{id}/permissions/{permissionId}

Permissions
GET /api/v1/permissions
POST /api/v1/permissions
GET /api/v1/permissions/{id}
PUT /api/v1/permissions/{id}
DELETE /api/v1/permissions/{id}
```

## Database Schema

```text
Core tables:
users
roles
permissions
user_roles
role_permissions
auth_tokens
password_resets
api_logs
failed_jobs
Development Principles
Thin controllers
Business logic in services
Reusable middleware
Consistent validation
Standard response contract
Centralized exception handling
Explicit versioning
Secure defaults
Security Practices
Password hashing
Prepared statements
Token hashing
Route protection with middleware
Role and permission checks
Input validation
Centralized error handling
Production-safe exception output
Request logging and traceability
Rate limiting on sensitive endpoints
```

## Example Use Cases

This template can serve as the base for:
```text
SaaS backends
Admin dashboards
CRM systems
Booking systems
Fintech tools
Internal company APIs
Marketplace platforms
Mobile app backends
```

## Testing

Suggested test structure:
```text
tests/
├── Feature/
├── Unit/
└── TestCase.php
```

## Recommended test coverage:
```text
auth flow
middleware enforcement
RBAC checks
validation errors
CRUD endpoints
pagination/filter behavior
exception responses
```
## Roadmap
```text
OpenAPI / Swagger docs
Queue system support
Event dispatcher
Email notification module
File upload module
Multi-tenancy support
Webhook support
Audit trail enhancements
```

