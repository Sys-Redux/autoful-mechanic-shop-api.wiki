# 🔐 Authentication Guide

Complete guide to JWT authentication, role-based access control, and security features in Autoful.

---

## 🎯 Authentication Overview

Autoful uses **JWT (JSON Web Tokens)** for stateless authentication with **role-based access control (RBAC)**.

### Key Features

- ✅ **Stateless:** No server-side session storage required
- ✅ **Role-Based:** Separate permissions for customers and mechanics
- ✅ **Secure:** bcrypt password hashing + HS256 token signing
- ✅ **Time-Limited:** 1-hour token expiration
- ✅ **Tamper-Proof:** Cryptographically signed tokens

---

## 🔑 JWT Token Structure

### Example Token

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1LCJyb2xlIjoibWVjaGFuaWMiLCJleHAiOjE3MDk4NTQ4MDB9.7Q2K5L8M9N0P1R3S4T6U7V8W9X0Y1Z2
```

### Decoded Structure

**Header:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload:**
```json
{
  "user_id": 5,
  "role": "mechanic",
  "exp": 1709854800
}
```

**Signature:**
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  SECRET_KEY
)
```

---

## 🚪 Authentication Flow

### Customer Login Flow

```mermaid
sequenceDiagram
    Customer->>API: POST /customers/login
    API->>Database: Verify email exists
    Database-->>API: Customer record
    API->>API: bcrypt.checkpw(password, hashed)
    API-->>Customer: JWT token (role: customer)
    Customer->>API: GET /customers/my-tickets
    Note over Customer,API: Authorization: Bearer <token>
    API->>API: Verify token signature
    API->>API: Check role = customer
    API->>Database: Fetch tickets for user_id
    Database-->>API: Tickets
    API-->>Customer: Customer's tickets
```

### Mechanic Login Flow

```mermaid
sequenceDiagram
    Mechanic->>API: POST /mechanics/login
    API->>Database: Verify email exists
    Database-->>API: Mechanic record
    API->>API: bcrypt.checkpw(password, hashed)
    API-->>Mechanic: JWT token (role: mechanic)
    Mechanic->>API: POST /service_tickets/
    Note over Mechanic,API: Authorization: Bearer <token>
    API->>API: Verify token signature
    API->>API: Check role = mechanic
    API->>Database: Create ticket
    Database-->>API: New ticket
    API-->>Mechanic: Ticket created
```

---

## 📝 Step-by-Step: Customer Authentication

### Step 1: Register Account

```bash
curl -X POST http://localhost:5000/customers/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Johnson",
    "email": "sarah@example.com",
    "phone": "555-0199",
    "password": "mySecurePass123!"
  }'
```

**Response:**
```json
{
  "id": 10,
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0199"
}
```

**What Happens:**
1. API validates all required fields present
2. Password hashed with `bcrypt.hashpw(password, bcrypt.gensalt())`
3. Customer record saved to database
4. Password never stored in plaintext or returned in responses

---

### Step 2: Login

```bash
curl -X POST http://localhost:5000/customers/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah@example.com",
    "password": "mySecurePass123!"
  }'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMCwicm9sZSI6ImN1c3RvbWVyIiwiZXhwIjoxNzA5ODU0ODAwfQ.7Q2K5L8M9N0P1R3S4T6U7V8W9X0Y1Z2",
  "message": "Login successful",
  "role": "customer"
}
```

**What Happens:**
1. API fetches customer by email
2. `bcrypt.checkpw(provided_password, stored_hash)` verifies match
3. JWT created with payload: `{"user_id": 10, "role": "customer", "exp": <1 hour from now>}`
4. Token signed with `SECRET_KEY` from config.py
5. Token returned to client

---

### Step 3: Use Token for Authenticated Requests

```bash
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X GET http://localhost:5000/customers/my-tickets \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**
```json
{
  "tickets": [
    {
      "id": 15,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Oil change",
      "service_date": "2024-03-15"
    }
  ]
}
```

**What Happens:**
1. API extracts token from `Authorization` header
2. Token signature verified using `SECRET_KEY`
3. Token expiration checked (`exp` claim)
4. `user_id` and `role` extracted from payload
5. Decorator verifies `role == "customer"`
6. Request proceeds with `user_id` injected into route function

---

## 🔧 Step-by-Step: Mechanic Authentication

### Step 1: Register Mechanic

```bash
curl -X POST http://localhost:5000/mechanics/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mike Chen",
    "email": "mike@shop.com",
    "phone": "555-0200",
    "salary": 65000.00,
    "password": "mechanicPass456!"
  }'
```

---

### Step 2: Login as Mechanic

```bash
curl -X POST http://localhost:5000/mechanics/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "mike@shop.com",
    "password": "mechanicPass456!"
  }'
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjozLCJyb2xlIjoibWVjaGFuaWMiLCJleHAiOjE3MDk4NTQ4MDB9.XYZ123...",
  "message": "Login successful",
  "role": "mechanic"
}
```

---

### Step 3: Perform Mechanic-Only Operations

```bash
MECHANIC_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# Create service ticket (mechanic-only)
curl -X POST http://localhost:5000/service_tickets/ \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 10,
    "VIN": "1HGBH41JXMN109186",
    "service_desc": "Transmission repair",
    "service_date": "2024-03-20"
  }'

# Add inventory to ticket (mechanic-only)
curl -X POST http://localhost:5000/service_tickets/15/add-inventory \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "inventory_id": 7,
    "quantity_used": 2
  }'
```

---

## 🛡️ Role-Based Access Control (RBAC)

### Three Authorization Levels

| Decorator | Required Role | Used On | Example Endpoints |
|-----------|---------------|---------|-------------------|
| `@token_required` | Any (customer or mechanic) | Generic auth | *Currently unused* |
| `@customer_token_required` | `customer` | Customer-only | `PUT /customers/<id>`, `GET /customers/my-tickets` |
| `@mechanic_token_required` | `mechanic` | Mechanic-only | `POST /service_tickets/`, `POST /inventory/` |

### Permission Matrix

| Action | Customer | Mechanic | Public |
|--------|----------|----------|--------|
| **Register account** | ✅ | ✅ | ✅ |
| **Login** | ✅ | ✅ | ✅ |
| **View all customers** | ❌ | ❌ | ✅ |
| **View own profile** | ✅ | ✅ | ❌ |
| **Update own profile** | ✅ | ✅ | ❌ |
| **Delete own account** | ✅ | ✅ | ❌ |
| **View own tickets** | ✅ | ❌ | ❌ |
| **Create service ticket** | ❌ | ✅ | ❌ |
| **Assign mechanics** | ❌ | ✅ | ❌ |
| **Manage inventory** | ❌ | ✅ | ❌ |
| **Add parts to ticket** | ❌ | ✅ | ❌ |

---

## 🔒 Security Implementation Details

### Password Hashing (bcrypt)

**Registration:**
```python
import bcrypt

# When customer registers
plain_password = "mySecurePass123!"
hashed = bcrypt.hashpw(plain_password.encode('utf-8'), bcrypt.gensalt())
# Stored in database: $2b$12$AbC123...XyZ789
```

**Login:**
```python
# When customer logs in
provided_password = "mySecurePass123!"
stored_hash = customer.password  # From database

if bcrypt.checkpw(provided_password.encode('utf-8'), stored_hash.encode('utf-8')):
    # Password correct, generate JWT
    token = create_jwt(user_id=customer.id, role="customer")
else:
    # Password incorrect
    return {"error": "Invalid credentials"}, 401
```

**Why bcrypt?**
- ✅ One-way hashing (can't reverse to get plaintext)
- ✅ Adaptive complexity (can increase rounds as CPUs get faster)
- ✅ Built-in salt (unique hash per password, prevents rainbow tables)
- ✅ Industry standard (OWASP recommended)

---

### JWT Token Creation

**Code Implementation:**
```python
from jose import jwt
from datetime import datetime, timedelta
from config import Config

def create_jwt(user_id, role):
    payload = {
        "user_id": user_id,
        "role": role,  # "customer" or "mechanic"
        "exp": datetime.utcnow() + timedelta(hours=1)
    }
    token = jwt.encode(payload, Config.SECRET_KEY, algorithm="HS256")
    return token
```

**Token Verification:**
```python
from jose import jwt, JWTError
from config import Config

def verify_jwt(token):
    try:
        payload = jwt.decode(token, Config.SECRET_KEY, algorithms=["HS256"])
        return payload  # {"user_id": 5, "role": "mechanic", "exp": 1709854800}
    except JWTError:
        return None  # Invalid or expired token
```

---

### Decorator Implementation

**Customer Decorator:**
```python
from functools import wraps
from flask import request, jsonify

def customer_token_required(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        token = request.headers.get('Authorization')

        if not token:
            return jsonify({"error": "Token missing"}), 401

        # Remove "Bearer " prefix
        token = token.replace("Bearer ", "")

        payload = verify_jwt(token)
        if not payload:
            return jsonify({"error": "Invalid token"}), 401

        # Check role
        if payload.get("role") != "customer":
            return jsonify({"error": "Customer access required"}), 403

        # Inject user_id into route function
        return f(user_id=payload['user_id'], *args, **kwargs)

    return decorated_function
```

**Usage:**
```python
@customers_bp.route('/my-tickets', methods=['GET'])
@customer_token_required
def get_my_tickets(user_id):  # user_id injected by decorator
    tickets = ServiceTicket.query.filter_by(customer_id=user_id).all()
    return jsonify({"tickets": ticket_schema.dump(tickets, many=True)})
```

---

## ⚠️ Common Authentication Errors

### 1. Missing Token

**Request:**
```bash
curl -X GET http://localhost:5000/customers/my-tickets
```

**Response:**
```json
{
  "error": "Token missing",
  "status": 401
}
```

**Fix:** Include `Authorization` header

---

### 2. Malformed Token

**Request:**
```bash
curl -X GET http://localhost:5000/customers/my-tickets \
  -H "Authorization: InvalidTokenFormat"
```

**Response:**
```json
{
  "error": "Invalid token",
  "status": 401
}
```

**Fix:** Use format `Bearer <token>`

---

### 3. Expired Token

**Request:**
```bash
curl -X GET http://localhost:5000/customers/my-tickets \
  -H "Authorization: Bearer <expired_token>"
```

**Response:**
```json
{
  "error": "Invalid token",
  "status": 401
}
```

**Fix:** Login again to get new token (tokens expire after 1 hour)

---

### 4. Wrong Role

**Request (customer token used on mechanic endpoint):**
```bash
curl -X POST http://localhost:5000/service_tickets/ \
  -H "Authorization: Bearer <customer_token>" \
  -H "Content-Type: application/json" \
  -d '{"customer_id": 5, "VIN": "123", "service_desc": "test"}'
```

**Response:**
```json
{
  "error": "Mechanic access required",
  "status": 403
}
```

**Fix:** Login as mechanic to get mechanic token

---

### 5. Invalid Credentials

**Request:**
```bash
curl -X POST http://localhost:5000/customers/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah@example.com",
    "password": "wrongPassword"
  }'
```

**Response:**
```json
{
  "error": "Invalid credentials",
  "status": 401
}
```

**Fix:** Verify email and password are correct

---

## 🧪 Testing Authentication

### Test Suite Example (Python)

```python
import requests

BASE_URL = "http://localhost:5000"

def test_customer_flow():
    # 1. Register
    register_response = requests.post(
        f"{BASE_URL}/customers/",
        json={
            "name": "Test Customer",
            "email": "test@example.com",
            "phone": "555-0100",
            "password": "testpass123"
        }
    )
    assert register_response.status_code == 201
    customer_id = register_response.json()['id']

    # 2. Login
    login_response = requests.post(
        f"{BASE_URL}/customers/login",
        json={
            "email": "test@example.com",
            "password": "testpass123"
        }
    )
    assert login_response.status_code == 200
    token = login_response.json()['token']

    # 3. Use token
    tickets_response = requests.get(
        f"{BASE_URL}/customers/my-tickets",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert tickets_response.status_code == 200

    # 4. Verify customer can't access mechanic endpoints
    service_ticket_response = requests.post(
        f"{BASE_URL}/service_tickets/",
        headers={"Authorization": f"Bearer {token}"},
        json={"customer_id": customer_id, "VIN": "123", "service_desc": "test"}
    )
    assert service_ticket_response.status_code == 403  # Forbidden
```

---

## 🔐 Security Best Practices

### ✅ Implemented in Autoful

- [x] **Passwords hashed with bcrypt** (one-way, salted)
- [x] **Passwords never returned in API responses** (load_only schema fields)
- [x] **JWT tokens expire after 1 hour** (prevents indefinite access)
- [x] **Rate limiting on login endpoints** (5 attempts/minute prevents brute force)
- [x] **Role-based access control** (customers can't access mechanic functions)
- [x] **Self-service enforcement** (customers can only edit own profile)
- [x] **Token signature verification** (prevents tampering)
- [x] **SQL injection prevention** (SQLAlchemy parameterization)

### 🚀 Production Recommendations

- [ ] **Use environment variables for SECRET_KEY** (not hardcoded)
- [ ] **Implement refresh tokens** (long-lived, can be revoked)
- [ ] **Add token blacklist** (revoke tokens before expiration)
- [ ] **Enable HTTPS** (encrypt tokens in transit)
- [ ] **Add MFA (Multi-Factor Auth)** (SMS, TOTP, email codes)
- [ ] **Log failed login attempts** (detect brute force attacks)
- [ ] **Implement CORS properly** (restrict allowed origins)
- [ ] **Add CSRF protection** (for cookie-based sessions)
- [ ] **Use Redis for rate limiting** (distributed rate limiting)
- [ ] **Rotate SECRET_KEY periodically** (invalidates all tokens)

---

## 📚 Related Documentation

- **[API Reference](./API-Reference.md)** - All endpoints and authentication requirements
- **[Code Examples](./Code-Examples.md)** - Real-world authentication flows
- **[Installation Guide](./Installation-Guide.md)** - Setup SECRET_KEY and config

---

## 💬 Questions?

- **Email:** edge.t.xyz@gmail.com
- **Discord:** sys_redux
- **GitHub Issues:** [Report security concerns](https://github.com/Sys-Redux/autoful-mechanic-shop-api/issues)

---

**[← Back to README](../README.md)**
