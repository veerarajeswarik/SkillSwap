# SkillSwap

SkillSwap is a full-stack skill-exchange application. Members can offer skills, request learning sessions, and exchange time credits instead of money. The current version is a local-development MVP with a Spring Boot REST API, a MySQL database, and a plain HTML/CSS/JavaScript frontend.

## Problem statement

People have skills they can teach and skills they want to learn, but arranging informal exchanges can be difficult when money is the only way to value time. SkillSwap models an exchange using credits: a member earns credits by teaching and spends credits when learning from another member.

## Implemented features

- Register members, each starting with five credits.
- Create skill offers and browse or search active offers.
- Request a session for another member's offer.
- Let a provider confirm a pending session with the hours actually delivered, or reject it.
- Transfer credits only when a session is confirmed; update the offer's remaining hours and record debit and credit ledger entries together.
- View a member dashboard, session requests, credit balance, and transaction history.
- Validate API inputs and return centralized API error responses.

## Technology stack

- **Backend:** Java 17, Spring Boot, Spring Web MVC, Spring Data JPA, Hibernate, Jakarta Bean Validation
- **Database:** MySQL (the application configuration documents MySQL 8.4)
- **Frontend:** HTML, CSS, and vanilla JavaScript; no frontend package manager or build step
- **Build and tests:** Maven Wrapper, JUnit 5, Spring Boot test dependencies

## Architecture

```mermaid
flowchart LR
    Browser["Browser UI<br/>HTML, CSS, JavaScript"] -->|"HTTP / JSON"| API["Spring MVC<br/>REST controllers"]
    API --> DTO["Request DTOs<br/>input validation"]
    API --> Service["Services<br/>business rules and transactions"]
    Service --> Repo["Spring Data JPA<br/>repositories"]
    Repo --> DB[("MySQL")]
    Service --> Errors["Global exception handler"]
    Errors -->|"HTTP error response"| Browser
```

### How to explain it

The browser displays the pages and sends JSON requests to the backend. Controllers are the API entry points: they accept those requests and call the appropriate service. Services contain the rules—for example, a learner cannot request their own offer, and credits are not moved until a provider confirms a session. Repositories use JPA to read and write the MySQL records.

Confirming a session updates the learner's and provider's balances, the skill's available hours, the session status, and both credit-ledger entries inside one database transaction. If part of that operation fails, the transaction is rolled back so the records do not show a partial transfer. Request DTOs validate incoming data, while the global exception handler formats API errors for the frontend.

The frontend is a separate static page rather than a JavaScript framework application. It calls the API at `http://localhost:8080/api` and remembers the selected demo member in browser storage.

## Project structure

```text
.
├── backend/
│   ├── .mvn/wrapper/                 Maven Wrapper configuration
│   ├── pom.xml                       Java dependencies and build configuration
│   └── src/
│       ├── main/java/com/example/backend/
│       │   ├── controller/           REST endpoints
│       │   ├── dto/                  API request objects and validation
│       │   ├── entity/               JPA database entities
│       │   ├── exception/            API error handling and exceptions
│       │   ├── repository/           Spring Data JPA repositories
│       │   ├── service/              Application rules and transactions
│       │   ├── CorsConfig.java        Local browser access configuration
│       │   └── SkillSwapApplication.java
│       ├── main/resources/
│       │   └── application.properties
│       └── test/                     Unit, controller, and integration tests
└── frontend/
    ├── index.html
    ├── script.js
    └── style.css
```

## Prerequisites

- JDK 17
- MySQL 8.4 (or a compatible MySQL server) running locally
- Python 3 to serve the frontend locally, or another static HTTP server
- A shell: Bash, macOS Terminal, or PowerShell

The Maven Wrapper is included, so a separate Maven installation is not required.

## Installation and setup

1. Clone the repository and enter it:

   ```sh
   git clone https://github.com/veerarajeswarik/SkillSwap.git
   cd SkillSwap
   ```

2. Create the application database in MySQL:

   ```sh
   mysql -u root -p -e "CREATE DATABASE skillswap_db;"
   ```

   The application configuration uses the MySQL account `root` by default. Ensure that account can access the database. Hibernate creates or updates the application's tables when the backend starts.

3. Set `DB_PASSWORD` in the same shell where you will run the backend. This variable must contain the password for the configured MySQL account; do not put it in source control.

   Bash or macOS Terminal:

   ```sh
   export DB_PASSWORD="<your-local-mysql-password>"
   ```

   PowerShell:

   ```powershell
   $env:DB_PASSWORD = "<your-local-mysql-password>"
   ```

## Run the application

1. Start the backend from the `backend` directory, in the shell where `DB_PASSWORD` is set:

   ```sh
   cd backend
   sh ./mvnw spring-boot:run
   ```

   On Windows, use `mvnw.cmd spring-boot:run`. The API listens on port `8080`; `http://localhost:8080/` returns a simple backend status message.

2. In a separate terminal, from the repository root, serve the frontend:

   ```sh
   python3 -m http.server 5500 --directory frontend
   ```

   On Windows, `python -m http.server 5500 --directory frontend` may be used if Python is installed as `python`. Open `http://localhost:5500` in a browser. Keep the backend and MySQL server running while using the app.

3. Select an existing member from the **Acting as** menu or register one. This selector is for demonstration only; it is not authentication.

To run the backend tests, configure `DB_PASSWORD` and run `sh ./mvnw test` from `backend` (or `mvnw.cmd test` on Windows). The test configuration uses a separate `skillswap_test_db` database and attempts to create it if needed; the MySQL account must have permission to create or access it.

## Environment variables

| Variable | Required for | Purpose |
| --- | --- | --- |
| `DB_PASSWORD` | Backend and tests | MySQL password; there is no password value committed in the application configuration. |
| `DB_USERNAME` | Tests only, optional | Test database username; defaults to `root`. The main application configuration currently specifies `root` directly. |

Do not commit passwords, `.env` files, or other credentials. Use a dedicated local database account rather than a privileged account for any non-demo deployment.

## Development status

The repository contains an implemented MVP: member registration, skill listings, session requests, credit transfers, ledger history, and a browser UI are present. Automated tests cover controllers, validation, service behavior, and database-backed credit-transfer behavior. There is no documented production deployment or release configuration.

## Known limitations

- There is no login or authorization. The frontend lets a user select any registered member as the active demo identity.
- Registration currently stores passwords as plain text. Passwords are excluded from JSON responses, but this is not sufficient protection; do not use real credentials or deploy this version for real users.
- The frontend API address is fixed to `http://localhost:8080/api`, and CORS is configured for local development.
- The backend uses the MySQL `root` username by default, and Hibernate is configured to update the schema automatically.
- The project has no documented production deployment, production configuration, or frontend build pipeline.

## Future improvements

These are planned ideas, not implemented features:

- Add authentication, authorization, and securely hashed passwords.
- Make database connection settings configurable and provide production-safe schema migrations.
- Add automated database provisioning for development and CI.
- Make the frontend API URL configurable and add production CORS settings.
- Add session cancellation and richer search, filtering, and account-management workflows.
- Add deployment documentation and operational health checks.

## Contributors and credits

The commit history attributes commits to `veerarajeswarik` and `Prabhu`. The repository does not document individual roles or a more detailed contribution breakdown.
