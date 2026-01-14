# Diagram Examples

Ejemplos completos de cada tipo de diagrama con su YAML y representación ASCII.

## 1. Sequence Diagram (Secuencia)

### Ejemplo: Flujo de Autenticación

**YAML:**
```yaml
meta:
  name: "Authentication Flow"
  type: sequence
  created: 2026-01-14T10:00:00Z
  version: 1
  description: "User login with JWT token generation"

nodes:
  - id: user
    label: "User"
    type: actor

  - id: frontend
    label: "Frontend"
    type: component

  - id: auth-service
    label: "Auth Service"
    type: service

  - id: db
    label: "Users DB"
    type: database

  - id: jwt-service
    label: "JWT Service"
    type: service

edges:
  - from: user
    to: frontend
    label: "1. Login (email, password)"
    type: sync
    order: 1

  - from: frontend
    to: auth-service
    label: "2. Validate credentials"
    type: sync
    order: 2

  - from: auth-service
    to: db
    label: "3. Query user"
    type: sync
    order: 3

  - from: db
    to: auth-service
    label: "4. User data"
    type: return
    order: 4

  - from: auth-service
    to: jwt-service
    label: "5. Generate token"
    type: sync
    order: 5

  - from: jwt-service
    to: auth-service
    label: "6. Signed JWT"
    type: return
    order: 6

  - from: auth-service
    to: frontend
    label: "7. Auth response"
    type: return
    order: 7

  - from: frontend
    to: user
    label: "8. Login success"
    type: return
    order: 8

notes:
  - target: auth-service
    text: "Rate limit: 100/min"
```

**ASCII (Estilo Detallado):**
```
┌──────┐      ┌──────────┐      ┌──────────────┐      ┌──────────┐      ┌─────────────┐
│ User │      │ Frontend │      │ Auth Service │      │ Users DB │      │ JWT Service │
└──┬───┘      └────┬─────┘      └──────┬───────┘      └────┬─────┘      └──────┬──────┘
   │               │                   │                   │                   │
   │ 1. Login      │                   │                   │                   │
   │──────────────▶│                   │                   │                   │
   │               │                   │                   │                   │
   │               │ 2. Validate       │                   │                   │
   │               │──────────────────▶│                   │                   │
   │               │                   │                   │                   │
   │               │                   │ 3. Query user     │                   │
   │               │                   │──────────────────▶│                   │
   │               │                   │                   │                   │
   │               │                   │ 4. User data      │                   │
   │               │                   │◀──────────────────│                   │
   │               │                   │                   │                   │
   │               │                   │ 5. Generate token │                   │
   │               │                   │──────────────────────────────────────▶│
   │               │                   │                   │                   │
   │               │                   │ 6. Signed JWT     │                   │
   │               │                   │◀──────────────────────────────────────│
   │               │                   │                   │                   │
   │               │ 7. Auth response  │                   │                   │
   │               │◀──────────────────│                   │                   │
   │               │                   │                   │                   │
   │ 8. Success    │                   │                   │                   │
   │◀──────────────│                   │                   │                   │
   │               │                   │                   │                   │
```

---

## 2. Flowchart (Flujo)

### Ejemplo: Proceso de Checkout

**YAML:**
```yaml
meta:
  name: "Checkout Process"
  type: flowchart
  created: 2026-01-14T10:00:00Z
  version: 1
  description: "E-commerce checkout flow"

nodes:
  - id: start
    label: "Start Checkout"
    type: process

  - id: check-cart
    label: "Cart Empty?"
    type: decision

  - id: show-error
    label: "Show Error"
    type: process

  - id: check-stock
    label: "Check Stock"
    type: process

  - id: in-stock
    label: "In Stock?"
    type: decision

  - id: show-unavailable
    label: "Show Unavailable"
    type: process

  - id: collect-payment
    label: "Collect Payment"
    type: process

  - id: payment-ok
    label: "Payment OK?"
    type: decision

  - id: show-payment-error
    label: "Payment Failed"
    type: process

  - id: create-order
    label: "Create Order"
    type: process

  - id: send-confirmation
    label: "Send Confirmation"
    type: process

  - id: end
    label: "End"
    type: process

edges:
  - from: start
    to: check-cart
    type: sync

  - from: check-cart
    to: show-error
    label: "Yes"
    type: sync

  - from: check-cart
    to: check-stock
    label: "No"
    type: sync

  - from: check-stock
    to: in-stock
    type: sync

  - from: in-stock
    to: show-unavailable
    label: "No"
    type: sync

  - from: in-stock
    to: collect-payment
    label: "Yes"
    type: sync

  - from: collect-payment
    to: payment-ok
    type: sync

  - from: payment-ok
    to: show-payment-error
    label: "No"
    type: sync

  - from: show-payment-error
    to: collect-payment
    label: "Retry"
    type: sync

  - from: payment-ok
    to: create-order
    label: "Yes"
    type: sync

  - from: create-order
    to: send-confirmation
    type: sync

  - from: send-confirmation
    to: end
    type: sync
```

**ASCII (Estilo Detallado):**
```
                    ┌────────────────┐
                    │ Start Checkout │
                    └───────┬────────┘
                            │
                            ▼
                      ◇───────────◇
                     ╱ Cart Empty? ╲
                    ◇───────────────◇
                   Yes│           │No
                      ▼           ▼
              ┌────────────┐  ┌─────────────┐
              │ Show Error │  │ Check Stock │
              └────────────┘  └──────┬──────┘
                                     │
                                     ▼
                               ◇───────────◇
                              ╱ In Stock?   ╲
                             ◇───────────────◇
                            No│           │Yes
                              ▼           ▼
                    ┌──────────────┐  ┌─────────────────┐
                    │Show Unavail. │  │ Collect Payment │◀──┐
                    └──────────────┘  └────────┬────────┘   │
                                               │            │
                                               ▼            │
                                         ◇───────────◇      │
                                        ╱ Payment OK? ╲     │
                                       ◇───────────────◇    │
                                      No│           │Yes    │
                                        ▼           │       │
                              ┌────────────────┐    │       │
                              │ Payment Failed │────┘ Retry │
                              └────────────────┘            │
                                               │            │
                                               ▼
                                      ┌──────────────┐
                                      │ Create Order │
                                      └───────┬──────┘
                                              │
                                              ▼
                                   ┌───────────────────┐
                                   │ Send Confirmation │
                                   └─────────┬─────────┘
                                             │
                                             ▼
                                        ┌─────────┐
                                        │   End   │
                                        └─────────┘
```

---

## 3. Architecture Diagram (Arquitectura)

### Ejemplo: Microservicios E-commerce

**YAML:**
```yaml
meta:
  name: "E-commerce Architecture"
  type: architecture
  created: 2026-01-14T10:00:00Z
  version: 1
  description: "Microservices architecture for e-commerce platform"

nodes:
  - id: web-app
    label: "Web App"
    type: component
    group: frontend

  - id: mobile-app
    label: "Mobile App"
    type: component
    group: frontend

  - id: api-gateway
    label: "API Gateway"
    type: service

  - id: auth-service
    label: "Auth Service"
    type: service
    group: backend

  - id: product-service
    label: "Product Service"
    type: service
    group: backend

  - id: order-service
    label: "Order Service"
    type: service
    group: backend

  - id: payment-service
    label: "Payment Service"
    type: service
    group: backend

  - id: users-db
    label: "Users DB"
    type: database
    group: data

  - id: products-db
    label: "Products DB"
    type: database
    group: data

  - id: orders-db
    label: "Orders DB"
    type: database
    group: data

  - id: redis
    label: "Redis Cache"
    type: database
    group: data

  - id: message-queue
    label: "Message Queue"
    type: queue

  - id: stripe
    label: "Stripe"
    type: external

edges:
  - from: web-app
    to: api-gateway
    type: sync

  - from: mobile-app
    to: api-gateway
    type: sync

  - from: api-gateway
    to: redis
    label: "cache"
    type: sync

  - from: api-gateway
    to: auth-service
    type: sync

  - from: api-gateway
    to: product-service
    type: sync

  - from: api-gateway
    to: order-service
    type: sync

  - from: auth-service
    to: users-db
    type: sync

  - from: product-service
    to: products-db
    type: sync

  - from: order-service
    to: orders-db
    type: sync

  - from: order-service
    to: message-queue
    type: async

  - from: message-queue
    to: payment-service
    type: async

  - from: payment-service
    to: stripe
    type: sync

groups:
  - id: frontend
    label: "Frontend"
    nodes: [web-app, mobile-app]

  - id: backend
    label: "Backend Services"
    nodes: [auth-service, product-service, order-service, payment-service]

  - id: data
    label: "Data Layer"
    nodes: [users-db, products-db, orders-db, redis]

notes:
  - target: redis
    text: "TTL: 5min"

  - target: stripe
    text: "PCI compliant"
```

**ASCII (Estilo Detallado):**
```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ Frontend                                                                            │
│  ┌───────────┐     ┌────────────┐                                                   │
│  │  Web App  │     │ Mobile App │                                                   │
│  └─────┬─────┘     └──────┬─────┘                                                   │
└────────┼──────────────────┼─────────────────────────────────────────────────────────┘
         │                  │
         └────────┬─────────┘
                  ▼
           ┌─────────────┐        ┌─────────────┐
           │ API Gateway │───────▶│ Redis Cache │ (TTL: 5min)
           └──────┬──────┘        └─────────────┘
                  │
    ┌─────────────┼─────────────┬─────────────┐
    ▼             ▼             ▼             │
┌─────────────────────────────────────────────┼─────────────────────────────────────┐
│ Backend Services                            │                                     │
│ ┌──────────────┐ ┌─────────────────┐ ┌──────┴───────┐                             │
│ │ Auth Service │ │ Product Service │ │ Order Service│                             │
│ └───────┬──────┘ └────────┬────────┘ └───────┬──────┘                             │
└─────────┼─────────────────┼──────────────────┼────────────────────────────────────┘
          │                 │                  │
          ▼                 ▼                  ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ Data Layer                                                                          │
│  ╭──────────╮      ╭─────────────╮      ╭───────────╮                               │
│  │ Users DB │      │ Products DB │      │ Orders DB │                               │
│  ╰──────────╯      ╰─────────────╯      ╰───────────╯                               │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                               │
                                               │ async
                                               ▼
                                        ≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋
                                        ≋ Message Queue ≋
                                        ≋≋≋≋≋≋≋≋≋≋≋≋≋≋≋
                                               │
                                               │ async
                                               ▼
                                      ┌─────────────────┐
                                      │ Payment Service │
                                      └────────┬────────┘
                                               │
                                               ▼
                                      ┌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┐
                                      ╎    Stripe     ╎ (PCI compliant)
                                      └╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┘
```

---

## 4. ERD (Entidad-Relación)

### Ejemplo: Sistema de Blog

**YAML:**
```yaml
meta:
  name: "Blog Data Model"
  type: erd
  created: 2026-01-14T10:00:00Z
  version: 1
  description: "Entity relationship diagram for blog system"

nodes:
  - id: users
    label: "Users"
    type: entity
    properties:
      attributes:
        - name: id
          type: uuid
          primary: true
        - name: email
          type: varchar(255)
          unique: true
        - name: username
          type: varchar(100)
          unique: true
        - name: password_hash
          type: varchar(255)
        - name: created_at
          type: timestamp

  - id: posts
    label: "Posts"
    type: entity
    properties:
      attributes:
        - name: id
          type: uuid
          primary: true
        - name: title
          type: varchar(255)
        - name: content
          type: text
        - name: status
          type: enum
        - name: author_id
          type: uuid
          foreign: users.id
        - name: published_at
          type: timestamp

  - id: comments
    label: "Comments"
    type: entity
    properties:
      attributes:
        - name: id
          type: uuid
          primary: true
        - name: content
          type: text
        - name: post_id
          type: uuid
          foreign: posts.id
        - name: author_id
          type: uuid
          foreign: users.id
        - name: created_at
          type: timestamp

  - id: tags
    label: "Tags"
    type: entity
    properties:
      attributes:
        - name: id
          type: uuid
          primary: true
        - name: name
          type: varchar(50)
          unique: true

  - id: post_tags
    label: "Post_Tags"
    type: entity
    properties:
      attributes:
        - name: post_id
          type: uuid
          foreign: posts.id
        - name: tag_id
          type: uuid
          foreign: tags.id

edges:
  - from: users
    to: posts
    type: association
    properties:
      cardinality: "1:N"
      label: "writes"

  - from: users
    to: comments
    type: association
    properties:
      cardinality: "1:N"
      label: "writes"

  - from: posts
    to: comments
    type: association
    properties:
      cardinality: "1:N"
      label: "has"

  - from: posts
    to: post_tags
    type: association
    properties:
      cardinality: "1:N"

  - from: tags
    to: post_tags
    type: association
    properties:
      cardinality: "1:N"
```

**ASCII (Estilo Detallado):**
```
┌─────────────────────┐           ┌─────────────────────┐
│       Users         │           │        Posts        │
├─────────────────────┤           ├─────────────────────┤
│ * id          uuid  │           │ * id          uuid  │
│   email    varchar  │──writes──▶│   title    varchar  │
│   username varchar  │    1:N    │   content     text  │
│   password varchar  │           │   status      enum  │
│   created_at  time  │           │   author_id   uuid  │◀─┐
└─────────────────────┘           │   published   time  │  │
         │                        └──────────┬──────────┘  │
         │                                   │             │
         │ writes                       has  │             │
         │  1:N                         1:N  │             │
         │                                   │             │
         ▼                                   ▼             │
┌─────────────────────┐           ┌─────────────────────┐  │
│      Comments       │           │     Post_Tags       │  │
├─────────────────────┤           ├─────────────────────┤  │
│ * id          uuid  │           │   post_id     uuid  │──┘
│   content     text  │           │   tag_id      uuid  │──┐
│   post_id     uuid  │◀──────────│                     │  │
│   author_id   uuid  │◀──────┐   └─────────────────────┘  │
│   created_at  time  │       │             ▲              │
└─────────────────────┘       │             │              │
                              │             │ 1:N          │
                              │             │              │
                              │   ┌─────────┴───────────┐  │
                              │   │        Tags         │  │
                              │   ├─────────────────────┤  │
                              │   │ * id          uuid  │  │
                              │   │   name     varchar  │◀─┘
                              │   └─────────────────────┘
                              │
                              └──(from Users.id)
```

---

## Convenciones ASCII por Tipo

| Elemento | ASCII |
|----------|-------|
| Box estándar | `┌──┐ │ │ └──┘` |
| Database | `╭──╮ │ │ ╰──╯` |
| Decision | `◇───◇` |
| Queue | `≋≋≋≋≋` |
| External | `┌╌╌┐ ╎ ╎ └╌╌┘` |
| Flecha sync | `───▶` |
| Flecha async | `- - ▶` |
| Flecha return | `◀───` |
| Primary key | `*` prefix |
| Foreign key | `→` suffix |
