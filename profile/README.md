# 🛵 RelayEats

**A food delivery platform built as a microservices system connecting 3 service layers: customers, restaurants, and drivers through independent, deployable services.**

RelayEats is a project i built for my portfolio, exploring real world backend architecture: distributed services, JWTbased auth, and inter service communication all deployed to the cloud.
The naming of the project comes from a clever idea that the word relay is defined as "to pass along or transmit something—such as information, a message, or a signal—from one person, place, or device to another"
this then means that the Customer orders food from a restaurant and the food is relayed by a driver to the customer then the orded food is called the "eats"

-----

## Architecture

RelayEats is a **polyrepo microservices** system. Each service lives in its own repository and is independently deployed.

|Service                                                            |Description                                                           |Status       |
|-------------------------------------------------------------------|----------------------------------------------------------------------|-------------|
|[`relay-auth`](https://github.com/RelayEats/relay-auth)            |Authentication & JWT issuance single source of truth for credentials|✅ Deployed   |
|[`relay-customer`](https://github.com/RelayEats/relay-customer)    |Customer profiles, addresses, and order history                       |✅ Deployed   |
|[`relay-restaurant`](https://github.com/RelayEats/relay-restaurant)|Restaurant profiles, menus, and order management                      |✅ Deployed   |
|[`relay-driver`](https://github.com/RelayEats/relay-driver)        |Driver profiles and delivery assignment                               |🔧 In progress|
|[`relay-admin`](https://github.com/RelayEats/relay-admin)          |Platform administration and oversight                                 |🔧 In progress|

-----

## How It Works

```
Client Request
     │
     ▼
 Any Service  ──── POST /auth/validate ────▶  Auth Service
     │                                              │
     │◀──────────── User context returned ──────────┘
     │
     ▼
 Business logic executes
```

- **JWT tokens** are issued exclusively by the auth service layer
- **No service validates tokens locally** — all validation goes through `POST /auth/validate` via REST
- **Shared database** — TiDB Cloud (MySQL-compatible), with each service owning its own tables
- **Address data** is embedded per service to avoid cross-service table ownership conflicts

-----

## Tech Stack

- **Runtime:** Java 21
- **Framework:** Spring Boot 4.x
- **Security:** Spring Security + JJWT 0.12.6
- **Database:** TiDB Cloud (MySQL-compatible) via Spring Data JPA
- **HTTP Client:** Spring WebClient (inter-service calls)
- **Deployment:** Render
- **API Testing:** Bruno

-----

## Repositories

|Repo                                                             |Purpose           |
|-----------------------------------------------------------------|------------------|
|[relay-auth](https://github.com/RelayEats/relay-auth)            |Auth service      |
|[relay-customer](https://github.com/RelayEats/relay-customer)    |Customer service  |
|[relay-restaurant](https://github.com/RelayEats/relay-restaurant)|Restaurant service|
|[relay-driver](https://github.com/RelayEats/relay-driver)        |Driver service    |
|[relay-admin](https://github.com/RelayEats/relay-admin)          |Admin service     |

-----

## Status

> 🚧 **Active development.** Auth, customer, and restaurant services are deployed. Driver and admin services are in progress.

-----

*Built by [@muthelophindulo](https://github.com/muthelophindulo)*
