# FullBoutique Full-Stack

Inventory and sales system for an American clothing store. 
A real business problem: inventory is kept in a notebook or Excel, so the store doesn't know what sold, what ran out, or how much it earned.

This project solves it with a backend that controls stock automatically and a frontend that makes it usable.

**Status:** In progress - Week 1: Backend CRUD

## What it does

- Products CRUD with validation (name, size, price, stock)
- Sales that auto-deduct stock in a transaction
- Low-stock alert when stock <= 5
- Roles: ADMIN / SELLER with JWT
- Sales report: total sold per day

## Tech Stack

- **Backend:** Java 17, Spring Boot 3, Spring Data JPA, MySQL, Maven, Validation, JWT
- **Frontend:** Vue 3 + Vite, Axios, Vue Router
- **Tools:** Git, GitHub, Postman

## Project Structure

fullboutique-fullstack/
├── backend/  -> Spring Boot API
└── frontend/ -> Vue.js app

## How to run - Backend

1. Create database `fullboutique_db` in MySQL
2. Configure `src/main/resources/application.properties` with your user/password
3. Run: `./mvnw spring-boot:run`
4. API runs at: `http://localhost:8080`

## API Endpoints - Week 1

- `GET /api/products` - List all products
- `GET /api/products/{id}` - Get product by id
- `POST /api/products` - Create product
- `PUT /api/products/{id}` - Update product
- `DELETE /api/products/{id}` - Delete product

## Author

Irving Uriel Luna Sánchez - IT Engineering student, UPVM
Related project: [NEXO - Agentforce FTTH](https://github.com/IrvingLunaDev/nexo-agentforce-ftth)
