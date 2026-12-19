# 🏦 Bank Management System — REST API

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.3-6DB33F?logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![REST API](https://img.shields.io/badge/API-REST-blue)

A backend **REST API for a Bank Management System** built with **Java 21** and **Spring Boot**. It manages banks, their addresses, and customer accounts — supporting account creation, deposits, withdrawals, money transfers, pagination, sorting, and advanced search, all with centralized validation and exception handling.

The project follows a clean **layered architecture** (`Controller → Service → Repository → Entity`) and returns every response in a consistent generic wrapper (`ResponseStructure<T>`).

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Database Design](#-database-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
- [Sample Requests](#-sample-requests)
- [Business Rules & Validation](#-business-rules--validation)
- [Error Handling](#-error-handling)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## ✨ Features

- 🏛️ **Bank Management** — create, fetch, search (by ID, IFSC, city, address, contact number), paginate, and delete bank branches.
- 👤 **Account Management** — open accounts at a bank, fetch by ID, search by bank, account type, or balance threshold, paginate, and delete.
- 💰 **Banking Operations** — deposit, withdraw, and transfer money between accounts with strict balance rules.
- 🔒 **Business Rule Enforcement** — minimum balance checks per account type, unique IFSC/contact constraints, and validations for PIN code and phone number.
- 🔁 **Atomic Transfers** — money transfer is wrapped in `@Transactional` so the operation is all-or-nothing.
- 🌐 **Address Management** — update and search addresses by city, street, PIN code, or bank.
- 📄 **Pagination & Sorting** — page-based listing with dynamic sorting for banks and accounts.
- 🧱 **Consistent API Responses** — every endpoint returns a unified `ResponseStructure<T>` (`statusCode`, `message`, `data`).
- ⚠️ **Global Exception Handling** — centralized `@RestControllerAdvice` maps custom exceptions to proper HTTP status codes.
- 🗄️ **PostgreSQL + Hibernate ORM** — relational mapping with `OneToOne`, `OneToMany`, and `ManyToOne` relationships.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Language** | Java 21 |
| **Framework** | Spring Boot 4.1.3 (Spring Web MVC) |
| **Data Access** | Spring Data JPA, Hibernate ORM |
| **Database** | PostgreSQL |
| **Build Tool** | Apache Maven (Maven Wrapper included) |
| **Boilerplate Reduction** | Lombok |
| **Developer Tooling** | Spring Boot DevTools |
| **API Testing** | Postman / cURL |
| **Architecture** | Layered — Controller, Service, Repository, Entity |
| **Response Format** | Generic `ResponseStructure<T>` wrapper |

---

## 🏗️ Architecture

```text
Client (Postman / cURL / Frontend)
               │
               ▼
      Controller Layer             @RestController
      BankController / AccountController / AddressController
               │
               ▼
        Service Layer              Business rules & validations
      BankService / AccountService / AddressService
               │
               ▼
       Repository Layer            Spring Data JPA
      BankRepository / AccountRepository / AddressRepository
               │
               ▼
       PostgreSQL Database
```

**Cross-cutting concerns**

- **`ResponseStructure<T>`** — generic response envelope used by every controller: `{ "statusCode", "message", "data" }`.
- **`MyException`** — `@RestControllerAdvice` global exception handler that converts custom exceptions into structured error responses with appropriate HTTP status codes.
- **Constructor Injection** — all controllers and services use constructor-based dependency injection.

---

## 🗄️ Database Design

```mermaid
erDiagram
    BANK ||--|| ADDRESS : "has"
    BANK ||--o{ ACCOUNT : "holds"

    BANK {
        int bankId PK
        string bankName
        string ifscCode UK
        string branchName
        string contactNumber UK
    }

    ADDRESS {
        int addressId PK
        string street
        string city
        string state
        string pincode
    }

    ACCOUNT {
        int accountId PK
        long accountNumber UK
        string accountHolderName
        string accountType
        decimal balance
        int bankId FK
    }
```

| Entity | Key Fields | Constraints |
|---|---|---|
| **Bank** | `bankId`, `bankName`, `ifscCode`, `branchName`, `contactNumber`, `address`, `accounts` | IFSC unique & not null, contact number unique, 10 digits, not null |
| **Address** | `addressId`, `street`, `city`, `state`, `pincode`, `bank` | All fields not null, PIN code length = 6 |
| **Account** | `accountId`, `accountNumber`, `accountHolderName`, `accountType`, `balance`, `bank` | Account number unique & not null, balance `DECIMAL(19,2)` |

**Relationships**

- `Bank ↔ Address` — **One-to-One** (a bank has one address; cascade `ALL`).
- `Bank → Account` — **One-to-Many** (a bank can have many accounts; cascade `ALL`).
- `Account → Bank` — **Many-to-One** (`@JsonIgnore` prevents cyclic serialization).
- `AccountType` enum — `SAVING`, `CURRENT`, `FIXED_DEPOSIT`.

> Tables are auto-generated/updated by Hibernate (`spring.jpa.hibernate.ddl-auto=update`).

---

## 📁 Project Structure

```text
Bank-Management-System/
├── .mvn/
│   └── wrapper/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/bank/
    │   │   ├── BankManagementSystemApplication.java
    │   │   ├── controller/
    │   │   │   ├── AccountController.java
    │   │   │   ├── AddressController.java
    │   │   │   └── BankController.java
    │   │   ├── entity/
    │   │   │   ├── Account.java
    │   │   │   ├── AccountType.java
    │   │   │   ├── Address.java
    │   │   │   └── Bank.java
    │   │   ├── exception/
    │   │   │   ├── MyException.java              # Global exception handler
    │   │   │   ├── AccountNotFoundException.java
    │   │   │   ├── AccountNumberAlreadyExistException.java
    │   │   │   ├── BankNotFoundException.java
    │   │   │   ├── CityNotFoundException.java
    │   │   │   ├── IdNotFoundException.java
    │   │   │   ├── MinimumBalanceException.java
    │   │   │   ├── NoRecordAvailableException.java
    │   │   │   ├── RecordAlreadyExistException.java
    │   │   │   └── RuleValidationException.java
    │   │   ├── repository/
    │   │   │   ├── AccountRepository.java
    │   │   │   ├── AddressRepository.java
    │   │   │   └── BankRepository.java
    │   │   ├── service/
    │   │   │   ├── AccountService.java
    │   │   │   ├── AddressService.java
    │   │   │   └── BankService.java
    │   │   └── util/
    │   │       └── ResponseStructure.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/bank/
            └── BankManagementSystemApplicationTests.java
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 21** (JDK)
- **PostgreSQL** (running locally or on a server)
- **Maven** — optional, because the project includes Maven Wrapper (`mvnw` / `mvnw.cmd`)

### 1. Clone the repository

```bash
git clone https://github.com/AKXY006/Bank-Management-System.git
cd Bank-Management-System
```

### 2. Create the database

```sql
CREATE DATABASE bankdb;
```

> Optional — run PostgreSQL quickly with Docker if you don't have it installed:

```bash
docker run --name bank-postgres \
  -e POSTGRES_USER=bankuser \
  -e POSTGRES_PASSWORD=bankpass \
  -e POSTGRES_DB=bankdb \
  -p 5432:5432 \
  -d postgres:16
```

### 3. Configure environment variables

The application reads database credentials from environment variables (see `src/main/resources/application.properties`):

| Variable | Description | Example |
|---|---|---|
| `PGHOST` | PostgreSQL host | `localhost` |
| `PGPORT` | PostgreSQL port | `5432` |
| `PGDATABASE` | Database name | `bankdb` |
| `PGUSER` | Database username | `bankuser` |
| `PGPASSWORD` | Database password | `bankpass` |
| `PORT` | Application port (optional) | `8080` |

**Windows PowerShell**

```powershell
$env:PGHOST="localhost"
$env:PGPORT="5432"
$env:PGDATABASE="bankdb"
$env:PGUSER="bankuser"
$env:PGPASSWORD="bankpass"
```

**Linux / macOS**

```bash
export PGHOST=localhost
export PGPORT=5432
export PGDATABASE=bankdb
export PGUSER=bankuser
export PGPASSWORD=bankpass
```

### 4. Run the application

**Windows**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
./mvnw spring-boot:run
```

The API will be available at 👉 **http://localhost:8080**

### 5. Build a JAR (optional)

```powershell
.\mvnw.cmd clean package
java -jar target/Bank-Management-System-0.0.1-SNAPSHOT.jar
```

---

## 📡 API Reference

**Base URL:** `http://localhost:8080`

### 🏦 Bank Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/bank` | Create a new bank branch with address |
| `GET` | `/bank` | Get all banks |
| `GET` | `/bank/{id}` | Get bank by ID |
| `DELETE` | `/bank/{id}` | Delete a bank (only if it has no accounts) |
| `GET` | `/bank/pagination?pn=0&ps=5&field=bankName` | Get banks with pagination & sorting |
| `GET` | `/bank/ifscCode/{ifscCode}` | Find bank by IFSC code |
| `GET` | `/bank/address/{addressId}` | Find bank by address ID |
| `GET` | `/bank/city/{city}` | Find banks in a city |
| `GET` | `/bank/contactnumber/{contactNumber}` | Find bank by contact number |

### 💳 Account Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/account/{bankId}` | Open a new account at the given bank |
| `GET` | `/account` | Get all accounts |
| `GET` | `/account/{accountId}` | Get account by ID |
| `DELETE` | `/account/{accountId}` | Delete account by ID |
| `PATCH` | `/account/deposit/{accountNumber}/{amount}` | Deposit money into an account |
| `PATCH` | `/account/withdraw/{accountNumber}/{amount}` | Withdraw money from an account |
| `PATCH` | `/account/transfer/{senderAN}/{receiverAN}/{amount}` | Transfer money between two accounts |
| `GET` | `/account/bank/{bankId}` | Get all accounts of a bank |
| `GET` | `/account/type/{accountType}` | Get accounts by type (`SAVING`, `CURRENT`, `FIXED_DEPOSIT`) |
| `GET` | `/account/balancegreaterthan/{balance}` | Get accounts with balance greater than a value |
| `GET` | `/account/pagination?pn=0&ps=5&field=balance` | Get accounts with pagination & sorting |

> **Pagination note:** `pn` = page number (**zero-based**), `ps` = page size, `field` = entity field name to sort by.

### 📍 Address Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/address/{addressId}` | Get address by ID |
| `PUT` | `/address/{addressId}` | Update an existing address |
| `GET` | `/address/bankid/{bankId}` | Get the address of a bank |
| `GET` | `/address/city/{city}` | Get addresses in a city |
| `GET` | `/address/city/{city}/street/{street}` | Get addresses by city and street |
| `GET` | `/address/pincode/{pincode}` | Get addresses by PIN code |

---

## 🧪 Sample Requests

> On Windows PowerShell, use `curl.exe` instead of `curl`. You can also import these into Postman with `Content-Type: application/json`.

### 1. Create a bank

```bash
curl -X POST http://localhost:8080/bank \
  -H "Content-Type: application/json" \
  -d '{
    "bankName": "State Bank of India",
    "ifscCode": "SBIN0001234",
    "branchName": "Gaya Main Branch",
    "contactNumber": "0612223344",
    "address": {
      "street": "Station Road",
      "city": "Gaya",
      "state": "Bihar",
      "pincode": "823001"
    }
  }'
```

**Response `201 Created`**

```json
{
  "statusCode": 201,
  "message": "Bank Created Successfully",
  "data": {
    "bankId": 1,
    "bankName": "State Bank of India",
    "ifscCode": "SBIN0001234",
    "branchName": "Gaya Main Branch",
    "contactNumber": "0612223344",
    "address": {
      "addressId": 1,
      "street": "Station Road",
      "city": "Gaya",
      "state": "Bihar",
      "pincode": "823001"
    },
    "accounts": []
  }
}
```

### 2. Open an account

```bash
curl -X POST http://localhost:8080/account/1 \
  -H "Content-Type: application/json" \
  -d '{
    "accountNumber": 1000000001,
    "accountHolderName": "Akshay Kumar",
    "accountType": "SAVING",
    "balance": 5000
  }'
```

**Response `201 Created`**

```json
{
  "statusCode": 201,
  "message": "Account Created successful",
  "data": {
    "accountId": 1,
    "accountNumber": 1000000001,
    "accountHolderName": "Akshay Kumar",
    "accountType": "SAVING",
    "balance": 5000.00
  }
}
```

### 3. Deposit money

```bash
curl -X PATCH http://localhost:8080/account/deposit/1000000001/2000
```

### 4. Withdraw money

```bash
curl -X PATCH http://localhost:8080/account/withdraw/1000000001/1000
```

### 5. Transfer money

```bash
curl -X PATCH http://localhost:8080/account/transfer/1000000001/1000000002/500
```

### 6. Search & pagination

```bash
# Banks in a city
curl http://localhost:8080/bank/city/Gaya

# Bank by IFSC
curl http://localhost:8080/bank/ifscCode/SBIN0001234

# Paginated + sorted banks (page 0, size 5, sorted by bankName)
curl "http://localhost:8080/bank/pagination?pn=0&ps=5&field=bankName"

# Savings accounts with balance greater than 10000
curl http://localhost:8080/account/balancegreaterthan/10000
```

---

## 📏 Business Rules & Validation

| Rule | Description |
|---|---|
| **Unique IFSC** | Duplicate IFSC codes are rejected with `409 Conflict`. |
| **Unique contact number** | Duplicate bank contact numbers are rejected with `409 Conflict`. |
| **Contact number format** | Must be exactly **10 digits**, otherwise `400 Bad Request`. |
| **Address mandatory** | A bank cannot be created without an address. |
| **PIN code format** | Must be exactly **6 digits**, otherwise `400 Bad Request`. |
| **Safe bank deletion** | A bank with active accounts cannot be deleted. |
| **Unique account number** | Duplicate account numbers are rejected. |
| **Required account fields** | `accountType` and `balance` are mandatory. |
| **Minimum opening balance** | `SAVING` ₹1,000 · `CURRENT` ₹5,000 · `FIXED_DEPOSIT` ₹10,000 |
| **Deposit** | Amount must be greater than `0`. |
| **Withdrawal** | Amount must be greater than `0`, sufficient balance required, and minimum balance must be maintained after withdrawal. |
| **Transfer** | Sender and receiver accounts must exist; amount must be greater than `0`; sufficient balance and minimum balance rules apply; executed atomically via `@Transactional`. |

---

## ⚠️ Error Handling

All exceptions are handled globally by `MyException` (`@RestControllerAdvice`) and returned in the same `ResponseStructure` format.

| Exception | HTTP Status | Example `data` |
|---|---|---|
| `RuleValidationException` | `400 Bad Request` | `"Minimum balance for Savings Account is 1000"` |
| `AccountNumberAlreadyExistException` | `400 Bad Request` | `"Account number already exists"` |
| `RecordAlreadyExistException` | `409 Conflict` | `"Bank with IFSC already exists."` |
| `IdNotFoundException` | `404 Not Found` | `"Id Not Found"` |
| `NoRecordAvailableException` | `404 Not Found` | `"No Record"` |
| `CityNotFoundException` | `404 Not Found` | `"City Not Found"` |
| `AccountNotFoundException` | `404 Not Found` | `"Invalid account number"` |
| `BankNotFoundException` | `404 Not Found` | `"Bank does not exist"` |

**Conflict example (`409`)**

```json
{
  "statusCode": 409,
  "message": "Record Already Present",
  "data": "Bank with IFSC already exists."
}
```

**Not Found example (`404`)**

```json
{
  "statusCode": 404,
  "message": "Failed",
  "data": "Id Not Found"
}
```

---

## 🗺️ Roadmap

- [ ] Add **Spring Security + JWT** authentication and role-based authorization
- [ ] Add **Bean Validation** (Jakarta Validation) on request payloads
- [ ] Write **unit & integration tests** using JUnit 5, Mockito, and Testcontainers
- [ ] Add **Swagger / OpenAPI** documentation with springdoc-openapi
- [ ] Add **Dockerfile** and **docker-compose** for one-command setup
- [ ] Add **Flyway / Liquibase** for versioned database migrations
- [ ] Add transaction history / account statement module
- [ ] Introduce DTOs and MapStruct mappers to separate API models from entities

---

## 👨‍💻 Author

**Akshay Kumar**

- GitHub: [@AKXY006](https://github.com/AKXY006)
- LinkedIn: [Akshay Kumar](https://www.linkedin.com/in/akshay-kumar-4396a8361/)
- Email: [ak144336@gmail.com](mailto:ak144336@gmail.com)

---

⭐ If you find this project useful, consider giving it a star!
