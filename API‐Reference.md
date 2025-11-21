# 📡 API Reference

Complete documentation for all 31 API endpoints in the Autoful system.

---

## 🔗 Base URL

```
http://localhost:5000
```

**Production:** Replace with your deployed domain (e.g., `https://api.autoful.com`)

---

## 📋 Table of Contents

- [Authentication](#authentication)
- [Customer Endpoints](#customer-endpoints-8-routes)
- [Mechanic Endpoints](#mechanic-endpoints-7-routes)
- [Service Ticket Endpoints](#service-ticket-endpoints-9-routes)
- [Inventory Endpoints](#inventory-endpoints-7-routes)
- [Error Responses](#error-responses)
- [Rate Limits](#rate-limits)

---

## 🔐 Authentication

Most endpoints require JWT authentication. Include the token in the `Authorization` header:

```
Authorization: Bearer <your_jwt_token>
```

**Token Format:** `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

**Token Lifetime:** 1 hour

See **[Authentication Guide](./Authentication-Guide.md)** for detailed JWT flow.

---

## 👥 Customer Endpoints (8 Routes)

### 1. Customer Login

```http
POST /customers/login
```

**Purpose:** Authenticate customer and receive JWT token

**Auth:** None required

**Rate Limit:** 5 requests/minute

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securepass123"
}
```

**Success Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Login successful",
  "role": "customer"
}
```

**Error Responses:**
- `400` - Missing email or password
- `401` - Invalid credentials
- `429` - Too many login attempts

---

### 2. Create Customer

```http
POST /customers/
```

**Purpose:** Register new customer account

**Auth:** None required

**Rate Limit:** 5 requests/hour

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-0100",
  "password": "securepass123"
}
```

**Success Response (201):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-0100"
}
```

**Notes:**
- Password is hashed with bcrypt (never stored in plaintext)
- Email must be unique
- Password never returned in responses

---

### 3. Get All Customers

```http
GET /customers/?page=1&per_page=10
```

**Purpose:** List all customers (paginated)

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Caching:** 60 seconds

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 10 | Items per page |

**Success Response (200):**
```json
{
  "customers": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "555-0100"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total_pages": 5,
    "total_items": 47
  }
}
```

---

### 4. Get Single Customer

```http
GET /customers/<id>
```

**Purpose:** Get customer details with nested service tickets

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-0100",
  "service_tickets": [
    {
      "id": 5,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Oil change",
      "service_date": "2024-03-15"
    }
  ]
}
```

**Error Response:**
- `404` - Customer not found

---

### 5. Get My Tickets (Customer Portal)

```http
GET /customers/my-tickets
```

**Purpose:** Customer views only their own service tickets

**Auth:** Customer JWT required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "tickets": [
    {
      "id": 12,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Brake pad replacement",
      "service_date": "2024-03-10",
      "mechanics": ["Mike Chen", "Lisa Ray"],
      "parts_used": [
        {"part_name": "Brake Pad Set", "quantity": 2}
      ]
    }
  ]
}
```

**Notes:**
- JWT token determines which customer's tickets to return
- Other customers' tickets are never exposed

---

### 6. Update Customer

```http
PUT /customers/<id>
```

**Purpose:** Update customer profile

**Auth:** Customer JWT required (self-service only)

**Rate Limit:** 50 requests/hour

**Request Body (all fields optional):**
```json
{
  "name": "John Smith",
  "email": "johnsmith@example.com",
  "phone": "555-0199",
  "password": "newPassword456"
}
```

**Success Response (200):**
```json
{
  "id": 1,
  "name": "John Smith",
  "email": "johnsmith@example.com",
  "phone": "555-0199"
}
```

**Error Responses:**
- `401` - Not authenticated
- `403` - Cannot update other customers' accounts
- `404` - Customer not found

---

### 7. Delete Customer

```http
DELETE /customers/<id>
```

**Purpose:** Delete customer account

**Auth:** Customer JWT required (self-service only)

**Rate Limit:** 5 requests/hour

**Success Response (200):**
```json
{
  "message": "Customer deleted successfully"
}
```

**Notes:**
- Cascade deletes all associated service tickets
- Cannot be undone

---

### 8. Top Customers

```http
GET /customers/top
```

**Purpose:** Get top 3 customers by service ticket count

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "top_customers": [
    {
      "id": 5,
      "name": "Sarah Johnson",
      "ticket_count": 23
    },
    {
      "id": 12,
      "name": "Mike Williams",
      "ticket_count": 18
    }
  ]
}
```

---

## 🔧 Mechanic Endpoints (7 Routes)

### 1. Mechanic Login

```http
POST /mechanics/login
```

**Purpose:** Authenticate mechanic and receive JWT token

**Auth:** None required

**Rate Limit:** 5 requests/minute

**Request Body:**
```json
{
  "email": "mike@shop.com",
  "password": "mechanicpass123"
}
```

**Success Response (200):**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Login successful",
  "role": "mechanic"
}
```

---

### 2. Create Mechanic

```http
POST /mechanics/
```

**Purpose:** Register new mechanic account

**Auth:** None required

**Rate Limit:** 5 requests/hour

**Request Body:**
```json
{
  "name": "Mike Chen",
  "email": "mike@shop.com",
  "phone": "555-0200",
  "salary": 65000.00,
  "password": "mechanicpass123"
}
```

**Success Response (201):**
```json
{
  "id": 1,
  "name": "Mike Chen",
  "email": "mike@shop.com",
  "phone": "555-0200",
  "salary": 65000.0
}
```

---

### 3. Get All Mechanics

```http
GET /mechanics/?page=1&per_page=10
```

**Purpose:** List all mechanics (paginated)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Caching:** 60 seconds

**Success Response (200):**
```json
{
  "mechanics": [
    {
      "id": 1,
      "name": "Mike Chen",
      "email": "mike@shop.com",
      "phone": "555-0200",
      "salary": 65000.0
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total_pages": 2,
    "total_items": 15
  }
}
```

---

### 4. Get Single Mechanic

```http
GET /mechanics/<id>
```

**Purpose:** Get mechanic profile with assigned tickets

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "id": 1,
  "name": "Mike Chen",
  "email": "mike@shop.com",
  "phone": "555-0200",
  "salary": 65000.0,
  "assigned_tickets": [
    {
      "id": 8,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Transmission repair"
    }
  ]
}
```

---

### 5. Top Mechanics

```http
GET /mechanics/top
```

**Purpose:** Get top 3 mechanics by workload (assigned tickets)

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "top_mechanics": [
    {
      "id": 3,
      "name": "Mike Chen",
      "ticket_count": 34
    }
  ]
}
```

---

### 6. Update Mechanic

```http
PUT /mechanics/<id>
```

**Purpose:** Update mechanic profile

**Auth:** Mechanic JWT required (self-service only)

**Rate Limit:** 50 requests/hour

**Request Body (all fields optional):**
```json
{
  "name": "Michael Chen",
  "salary": 70000.00,
  "phone": "555-0299"
}
```

---

### 7. Delete Mechanic

```http
DELETE /mechanics/<id>
```

**Purpose:** Delete mechanic account

**Auth:** Mechanic JWT required (self-service only)

**Rate Limit:** 5 requests/hour

**Success Response (200):**
```json
{
  "message": "Mechanic deleted successfully"
}
```

---

## 🎫 Service Ticket Endpoints (9 Routes)

### 1. Create Service Ticket

```http
POST /service_tickets/
```

**Purpose:** Create new service ticket

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Request Body:**
```json
{
  "customer_id": 5,
  "VIN": "1HGBH41JXMN109186",
  "service_desc": "Oil change and tire rotation",
  "service_date": "2024-03-15"
}
```

**Success Response (201):**
```json
{
  "id": 10,
  "customer_id": 5,
  "VIN": "1HGBH41JXMN109186",
  "service_desc": "Oil change and tire rotation",
  "service_date": "2024-03-15"
}
```

---

### 2. Get All Service Tickets

```http
GET /service_tickets/?page=1&per_page=10
```

**Purpose:** List all service tickets (paginated)

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Caching:** 60 seconds

**Success Response (200):**
```json
{
  "service_tickets": [
    {
      "id": 10,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Oil change",
      "service_date": "2024-03-15",
      "customer": {
        "id": 5,
        "name": "John Doe"
      },
      "mechanics": [
        {"id": 3, "name": "Mike Chen"}
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total_pages": 8,
    "total_items": 73
  }
}
```

---

### 3. Get Single Service Ticket

```http
GET /service_tickets/<id>
```

**Purpose:** Get full ticket details including parts used

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "id": 10,
  "VIN": "1HGBH41JXMN109186",
  "service_desc": "Brake replacement",
  "service_date": "2024-03-15",
  "customer": {
    "id": 5,
    "name": "John Doe",
    "phone": "555-0100"
  },
  "mechanics": [
    {"id": 3, "name": "Mike Chen"}
  ],
  "parts_used": [
    {
      "id": 12,
      "part_name": "Brake Pad Set",
      "quantity_used": 2,
      "price_per_unit": 45.99
    }
  ]
}
```

---

### 4. Assign Mechanic to Ticket

```http
PUT /service_tickets/<id>/assign-mechanic/<mechanic_id>
```

**Purpose:** Assign mechanic to service ticket

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "message": "Mechanic Mike Chen assigned to service ticket 10"
}
```

**Notes:**
- Prevents duplicate assignments
- Many-to-many relationship (ticket can have multiple mechanics)

---

### 5. Remove Mechanic from Ticket

```http
PUT /service_tickets/<id>/remove-mechanic/<mechanic_id>
```

**Purpose:** Unassign mechanic from service ticket

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "message": "Mechanic Mike Chen removed from service ticket 10"
}
```

---

### 6. Bulk Edit Mechanics

```http
PUT /service_tickets/<id>/edit-mechanics
```

**Purpose:** Add/remove multiple mechanics atomically

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Request Body:**
```json
{
  "mechanic_ids": [3, 7, 11]
}
```

**Success Response (200):**
```json
{
  "message": "Mechanics updated for service ticket 10",
  "mechanics": [
    {"id": 3, "name": "Mike Chen"},
    {"id": 7, "name": "Lisa Ray"},
    {"id": 11, "name": "Tom Smith"}
  ]
}
```

**Notes:**
- Replaces entire mechanic list (not additive)
- Prevents duplicate assignments

---

### 7. Add Inventory to Ticket

```http
POST /service_tickets/<id>/add-inventory
```

**Purpose:** Add part to ticket (automatically deducts stock)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Request Body:**
```json
{
  "inventory_id": 7,
  "quantity_used": 2
}
```

**Success Response (200):**
```json
{
  "message": "Added 2x Brake Pad Set to service ticket 10",
  "part": "Brake Pad Set",
  "quantity_used": 2,
  "stock_remaining": 48
}
```

**Error Responses:**
- `400` - Insufficient stock
- `404` - Part not found

---

### 8. Remove Inventory from Ticket

```http
PUT /service_tickets/<id>/remove-inventory/<service_inventory_id>
```

**Purpose:** Remove part from ticket (restores stock)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "message": "Removed Brake Pad Set from service ticket 10",
  "stock_restored": 2
}
```

---

### 9. Delete Service Ticket

```http
DELETE /service_tickets/<id>
```

**Purpose:** Delete service ticket

**Auth:** Mechanic JWT required

**Rate Limit:** 5 requests/hour

**Success Response (200):**
```json
{
  "message": "Service ticket deleted successfully"
}
```

**Notes:**
- Cascade deletes all mechanic assignments
- Restores stock for all parts used

---

## 📦 Inventory Endpoints (7 Routes)

### 1. Create Inventory Item

```http
POST /inventory/
```

**Purpose:** Add new part to catalog

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Request Body:**
```json
{
  "part_name": "Brake Pad Set",
  "price": 45.99,
  "quantity_in_stock": 50
}
```

**Success Response (201):**
```json
{
  "id": 7,
  "part_name": "Brake Pad Set",
  "price": 45.99,
  "quantity_in_stock": 50
}
```

---

### 2. Get All Inventory

```http
GET /inventory/?page=1&per_page=10
```

**Purpose:** List all parts with stock levels

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "inventory": [
    {
      "id": 7,
      "part_name": "Brake Pad Set",
      "price": 45.99,
      "quantity_in_stock": 48
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total_pages": 3,
    "total_items": 27
  }
}
```

---

### 3. Get Single Inventory Item

```http
GET /inventory/<id>
```

**Purpose:** Get part details

**Auth:** None required

**Rate Limit:** 50 requests/hour

**Success Response (200):**
```json
{
  "id": 7,
  "part_name": "Brake Pad Set",
  "price": 45.99,
  "quantity_in_stock": 48
}
```

---

### 4. Search Inventory

```http
GET /inventory/search?part_name=brake
```

**Purpose:** Search parts by name (case-insensitive)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `part_name` | string | Yes | Search term |

**Success Response (200):**
```json
{
  "results": [
    {
      "id": 7,
      "part_name": "Brake Pad Set",
      "price": 45.99,
      "quantity_in_stock": 48
    },
    {
      "id": 12,
      "part_name": "Brake Rotor",
      "price": 89.99,
      "quantity_in_stock": 15
    }
  ]
}
```

---

### 5. Low Stock Alerts

```http
GET /inventory/low-stock?threshold=10
```

**Purpose:** Get parts below stock threshold (reorder alerts)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `threshold` | integer | 10 | Stock level threshold |

**Success Response (200):**
```json
{
  "threshold": 10,
  "count": 3,
  "parts": [
    {
      "id": 7,
      "part_name": "Brake Pad Set",
      "quantity_in_stock": 8,
      "price": 45.99
    }
  ]
}
```

---

### 6. Update Inventory

```http
PUT /inventory/<id>
```

**Purpose:** Update part (price, restock)

**Auth:** Mechanic JWT required

**Rate Limit:** 50 requests/hour

**Request Body (all fields optional):**
```json
{
  "part_name": "Premium Brake Pad Set",
  "price": 49.99,
  "quantity_in_stock": 75
}
```

**Success Response (200):**
```json
{
  "id": 7,
  "part_name": "Premium Brake Pad Set",
  "price": 49.99,
  "quantity_in_stock": 75
}
```

---

### 7. Delete Inventory Item

```http
DELETE /inventory/<id>
```

**Purpose:** Delete part from catalog

**Auth:** Mechanic JWT required

**Rate Limit:** 10 requests/hour

**Success Response (200):**
```json
{
  "message": "Inventory item deleted successfully"
}
```

**Error Response:**
- `400` - Cannot delete part with usage history (data integrity)

---

## ❌ Error Responses

All endpoints return consistent error formats:

```json
{
  "error": "Customer not found",
  "status": 404
}
```

**Common Status Codes:**
| Code | Meaning | Example |
|------|---------|---------|
| `400` | Bad Request | Missing required field |
| `401` | Unauthorized | Invalid/missing JWT token |
| `403` | Forbidden | Insufficient permissions |
| `404` | Not Found | Resource doesn't exist |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Server Error | Database connection failed |

---

## ⚡ Rate Limits

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| **Login** | 5 requests | 1 minute |
| **Create** | 5 requests | 1 hour |
| **Delete** | 5 requests | 1 hour |
| **List/Read** | 50 requests | 1 hour |
| **Update** | 50 requests | 1 hour |
| **Global Default** | 200 requests | 1 day |

**Rate Limit Headers:**
```
X-RateLimit-Limit: 50
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1679854800
```

---

## 📚 Related Documentation

- **[Authentication Guide](./Authentication-Guide.md)** - JWT flow and security
- **[Code Examples](./Code-Examples.md)** - Real-world usage patterns
- **[Database Schema](./Database-Schema.md)** - Data model details

---

**[← Back to README](../README.md)**
