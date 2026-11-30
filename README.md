# Online Store: Product Service

A RESTful product catalog service built with Spring Boot. It started from a
Spring Boot course project (Java 11, Spring Boot 2.2), which I migrated to
**Java 17 and Spring Boot 4.1.1** and extended with improvements around
concurrency, validation, and error handling.

## Tech stack

- Java 17
- Spring Boot 4.1.1 (Spring Web, Spring Data JPA, Bean Validation)
- Hibernate
- H2 (in-memory database)
- Gradle
- springdoc-openapi 3.2.1 (OpenAPI / Swagger UI)

## Features

- Create products linked to a category
- Update product stock with a delta (positive to add, negative to remove)
- Input validation with Bean Validation and clear per-field error messages
- Optimistic locking (`@Version`) to prevent lost updates on concurrent stock changes
- Centralized error handling with `@RestControllerAdvice`
- Product status modeled as an enum
- Interactive API documentation with Swagger UI (springdoc-openapi)

## Getting started

### Prerequisites

- JDK 17+

### Run

```bash
git clone https://github.com/HachaMan/online-store
cd online-store/product-service
./gradlew bootRun
```

The app starts on `http://localhost:8091` and loads sample data from
`data.sql` into an in-memory H2 database.

Once the app is running:

- **Swagger UI:** http://localhost:8091/swagger-ui/index.html
- **OpenAPI spec (JSON):** http://localhost:8091/v3/api-docs
- **H2 console:** http://localhost:8091/h2-console
  - **JDBC URL:** `jdbc:h2:mem:productDB`

### Run tests

```bash
cd online-store/product-service
./gradlew test
```

## API

| Method | Endpoint                          | Description                  |
|--------|------------------------------------|-------------------------------------------|
| GET| `/products`| List products (optional ?categoryId=)|
| GET| `/products/{id}`| Get one product|
| GET| `/products/category/{categoryName}`| List products by category name|
| POST| `/products`| Create a product|
| PUT| `/products/{id}`| Update name, description, price, category |
| DELETE| `/products/{id}`| Soft-delete a product|
| PATCH| `/products/update-stock/{id}`| Add or remove stock|


### Create a product

```http
POST /products
Content-Type: application/json

{
  "name": "Running shoes",
  "description": "Lightweight and breathable",
  "stock": 10,
  "price": 59.99,
  "categoryId": 1
}
```

Response: `201 Created` with the created product.

### Update stock

```http
PATCH /products/update-stock/1
Content-Type: application/json

{ "quantity": -3 }
```

Response: `200 OK` with the updated product.

### Error responses

| Status | When|
|--------|----------------------------------------------------------------|
| 400    | Validation failed, or the update would leave stock below zero|
| 404    | Product not found|
| 409    | The product was modified concurrently, so re-read it and retry|

Validation errors are returned per field:

```json
{
  "name": "Name is required",
  "price": "Price must be greater than zero"
}
```

## Design notes

- **Transactions:** write operations are `@Transactional`, so multi-step changes
  commit or roll back together, and entity changes are persisted through
  Hibernate's dirty checking.
- **Optimistic locking:** `Product` has a `@Version` field. If two requests modify
  the same product at the same time, the second commit fails and the API
  returns `409 Conflict` instead of silently overwriting data.
- **Two kinds of validation:** input rules (required fields, positive price) are
  declared on the request DTO with `@Valid`. Rules that depend on current state
  (insufficient stock) live in the service layer.
- **Layering:** controllers call services, services call repositories, and DTOs
  (records) keep entities out of the API. The service throws domain exceptions
  (`ResourceNotFoundException`) and the global handler maps them to HTTP responses.

## Screenshots

### Swagger UI
![Swagger UI showing the product endpoints](docs/images/swagger-ui.png)

### Optimistic locking in action (409 Conflict)

A stale update to the same product is rejected instead of silently overwriting data.

To reproduce it, I ran the app in debug mode with a breakpoint in `updateStock`,
sent one request from Swagger UI and another from Postman, and resumed the second
request's thread first. It commits first, so the first request fails with
`409 Conflict`.

**1. Request**

![Swagger UI: PATCH update-stock request](docs/images/409-request.png)

**2. Response: 409 Conflict**

![Swagger UI: 409 Conflict response](docs/images/409-response.png)

### H2 console
![H2 console with the sample data](docs/images/h2-console.png)

## Possible next steps

- [ ] Add more unit and integration tests
- [ ] Switch H2 to PostgreSQL with Flyway migrations

## Credits

Based on a [Spring Boot course project](https://github.com/digitallab-academy/ms-course-youtube/tree/01-REST);
migrated and extended by [Javier García](https://github.com/HachaMan).