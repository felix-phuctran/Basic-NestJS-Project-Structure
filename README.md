# Building Materials Management API

A backend API for managing building materials, inventory, suppliers, customers, projects, equipment, expenses, and reports.

The system is built with **NestJS**, **PostgreSQL**, **Prisma**, and **Docker**, following a modular and scalable architecture.

---

## 🚀 Tech Stack

- **NestJS** – Backend framework
- **TypeScript** – Programming language
- **PostgreSQL 17** – Relational database
- **Prisma 7** – ORM and database toolkit
- **Docker** – PostgreSQL containerization
- **Swagger** – API documentation
- **class-validator** – Request validation
- **class-transformer** – Data transformation

---

## 📁 Project Structure

```text
building-materials-api/
│
├── prisma/
│   └── schema.prisma
│
├── src/
│   ├── common/
│   │   ├── decorators/       # Custom decorators
│   │   ├── filters/          # Exception handling
│   │   ├── guards/           # Authentication and authorization
│   │   ├── interceptors/     # Request/response interceptors
│   │   ├── pipes/            # Validation and transformation
│   │   └── constants/        # Shared constants
│   │
│   ├── config/               # Application configuration
│   │   ├── app.config.ts
│   │   └── database.config.ts
│   │
│   ├── database/             # Database layer
│   │   ├── database.module.ts
│   │   └── prisma.service.ts
│   │
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── products/
│   │   ├── inventory/
│   │   ├── suppliers/
│   │   ├── customers/
│   │   ├── projects/
│   │   ├── equipment/
│   │   ├── expenses/
│   │   └── reports/
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── .env
├── .env.example
├── .gitignore
├── docker-compose.yml
├── package.json
├── tsconfig.json
└── nest-cli.json
```

---

## ⚙️ Installation

### 1. Install NestJS CLI

If NestJS CLI is not installed:

```bash
npm install -g @nestjs/cli
```

### 2. Create the project

```bash
nest new building-materials-api
```

Select:

```text
npm
```

Then:

```bash
cd building-materials-api
```

Run the development server:

```bash
npm run start:dev
```

The application will run at:

```text
http://localhost:3000
```

---

## 📦 Install Dependencies

### Prisma

```bash
npm install prisma @prisma/client
```

```bash
npm install @prisma/adapter-pg pg
```

Initialize Prisma:

```bash
npx prisma init
```

### Configuration and Validation

```bash
npm install @nestjs/config class-validator class-transformer
```

### Swagger

```bash
npm install @nestjs/swagger
```

---

## 🐘 PostgreSQL with Docker

PostgreSQL is running inside Docker to avoid installing PostgreSQL directly on the host machine.

Create a `docker-compose.yml` file:

```yaml
services:
  postgres:
    image: postgres:17
    container_name: building-materials-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: building_materials
    ports:
      - '5432:5432'
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Start PostgreSQL:

```bash
docker compose up -d
```

Check the running container:

```bash
docker ps
```

PostgreSQL will be available at:

```text
Host: localhost
Port: 5432
Database: building_materials
Username: postgres
Password: postgres
```

---

## 🔐 Environment Variables

Create a `.env` file:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/building_materials?schema=public"

PORT=3000
NODE_ENV=development
```

### `.env.example`

```env
DATABASE_URL=
PORT=3000
NODE_ENV=development
```

Never commit `.env` to Git.

Recommended `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

---

## 🗄️ Prisma Configuration

### Prisma Schema

The database schema is located at:

```text
prisma/schema.prisma
```

Example:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String?
  password  String

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

Create the initial migration:

```bash
npx prisma migrate dev --name init
```

Generate Prisma Client:

```bash
npx prisma generate
```

---

## 🔌 Database Layer

The database layer is located in:

```text
src/database/
├── database.module.ts
└── prisma.service.ts
```

### Prisma Service

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

### Database Module

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class DatabaseModule {}
```

Using `@Global()` allows other modules to use `PrismaService` without importing `DatabaseModule` everywhere.

---

## 🏗️ Application Architecture

The project follows a **modular architecture**, where each business domain is separated into an independent module.

Main modules:

- **Auth** – Authentication and authorization
- **Users** – User management
- **Products** – Building material and product management
- **Inventory** – Inventory and stock management
- **Suppliers** – Supplier management
- **Customers** – Customer management
- **Projects** – Construction project management
- **Equipment** – Equipment management
- **Expenses** – Expense management
- **Reports** – Business and inventory reports
- **Health** – Application health checks

---

## 🧩 Generate Modules

NestJS CLI can be used to generate modules quickly.

### Products

```bash
nest g module modules/products
nest g controller modules/products
nest g service modules/products
```

### Inventory

```bash
nest g module modules/inventory
nest g controller modules/inventory
nest g service modules/inventory
```

### Suppliers

```bash
nest g module modules/suppliers
nest g controller modules/suppliers
nest g service modules/suppliers
```

### Customers

```bash
nest g module modules/customers
nest g controller modules/customers
nest g service modules/customers
```

### Projects

```bash
nest g module modules/projects
nest g controller modules/projects
nest g service modules/projects
```

---

## 🌐 API Configuration

The application uses a global API prefix:

```text
/api
```

Example:

```text
http://localhost:3000/api
```

### Validation

Global validation is configured using `ValidationPipe`:

```ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
    forbidNonWhitelisted: true,
  }),
);
```

This provides:

- Request validation
- Automatic data transformation
- Removal of unexpected properties
- Protection against non-whitelisted fields

---

## 📚 Swagger

Swagger is configured for API documentation.

Swagger UI:

```text
http://localhost:3000/docs
```

API base URL:

```text
http://localhost:3000/api
```

---

## 📦 Products Module Example

### Service

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '@/database/prisma.service';

@Injectable()
export class ProductsService {
  constructor(private readonly prisma: PrismaService) {}

  async findAll() {
    return this.prisma.product.findMany();
  }
}
```

### Controller

```ts
import { Controller, Get } from '@nestjs/common';

import { ProductsService } from './products.service';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  @Get()
  findAll() {
    return this.productsService.findAll();
  }
}
```

Endpoint:

```http
GET /api/products
```

---

## 📊 Inventory Management

Inventory should be managed using transaction records instead of storing only the current quantity on a product.

For example:

```text
InventoryTransaction
├── IN
├── OUT
└── ADJUSTMENT
```

Example:

```text
Product: Cement PCB40

08/08
IN  +100

09/08
OUT -20

10/08
OUT -30

Current Stock: 50
```

This approach makes it possible to implement:

- Stock history
- Import/export tracking
- Inventory reports
- Audit logs
- Stock adjustments
- User activity tracking
- Inventory traceability

---

## 🗃️ Main Data Relationships

The system is designed around the following business entities:

```text
User
 │
 ├── Product
 │
 ├── Supplier
 │
 ├── Customer
 │
 ├── Project
 │
 ├── InventoryTransaction
 │
 ├── Equipment
 │
 └── Expense
```

The database schema will be expanded gradually as new business requirements are implemented.

---

## 🛠️ Common Prisma Commands

Create a migration after modifying `schema.prisma`:

```bash
npx prisma migrate dev --name add_products
```

Check migration status:

```bash
npx prisma migrate status
```

Generate Prisma Client:

```bash
npx prisma generate
```

Open Prisma Studio:

```bash
npx prisma studio
```

---

## ▶️ Running the Application

### Start PostgreSQL

```bash
docker compose up -d
```

### Start the development server

```bash
npm run start:dev
```

### Stop PostgreSQL

```bash
docker compose down
```

---

## 🔗 Development URLs

| Service    | URL                          |
| ---------- | ---------------------------- |
| API        | `http://localhost:3000/api`  |
| Swagger    | `http://localhost:3000/docs` |
| PostgreSQL | `localhost:5432`             |

---

## 📌 Development Roadmap

- [ ] Authentication & Authorization
- [ ] User Management
- [ ] Product Management
- [ ] Supplier Management
- [ ] Customer Management
- [ ] Inventory Management
- [ ] Construction Project Management
- [ ] Equipment Management
- [ ] Expense Management
- [ ] Reports & Analytics
- [ ] Audit Logging
- [ ] Health Check
- [ ] API Documentation

---

## 👨‍💻 Development

The project is under active development and will be gradually expanded as business requirements are implemented.

**Environment:** Development
**Backend:** NestJS + TypeScript
**Database:** PostgreSQL
**ORM:** Prisma
**Infrastructure:** Docker
