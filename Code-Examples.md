# 💻 Code Examples

Real-world usage patterns and implementation examples for the Autoful API.

---

## 📋 Table of Contents

- [Complete Customer Workflow](#complete-customer-workflow)
- [Complete Mechanic Workflow](#complete-mechanic-workflow)
- [Inventory Management Examples](#inventory-management-examples)
- [Complex Queries](#complex-queries)
- [Error Handling](#error-handling)
- [Python Client Examples](#python-client-examples)
- [JavaScript Client Examples](#javascript-client-examples)

---

## 👤 Complete Customer Workflow

### Scenario: Customer Registers, Logs In, Views Their Tickets

```bash
# Step 1: Register new customer account
curl -X POST http://localhost:5000/customers/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Johnson",
    "email": "sarah@example.com",
    "phone": "555-0199",
    "password": "mySecurePass123!"
  }'

# Response:
{
  "id": 10,
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0199"
}

# Step 2: Login to get JWT token
curl -X POST http://localhost:5000/customers/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah@example.com",
    "password": "mySecurePass123!"
  }'

# Response:
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMCwicm9sZSI6ImN1c3RvbWVyIiwiZXhwIjoxNzA5ODU0ODAwfQ.7Q2K5L8M9N0P1R3S4T6U7V8W9X0Y1Z2",
  "message": "Login successful",
  "role": "customer"
}

# Step 3: View own service tickets (using token)
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X GET http://localhost:5000/customers/my-tickets \
  -H "Authorization: Bearer $TOKEN"

# Response:
{
  "tickets": [
    {
      "id": 15,
      "VIN": "1HGBH41JXMN109186",
      "service_desc": "Oil change and tire rotation",
      "service_date": "2024-03-15",
      "mechanics": ["Mike Chen", "Lisa Ray"],
      "parts_used": [
        {"part_name": "Oil Filter", "quantity": 1, "price": 12.99},
        {"part_name": "5W-30 Oil", "quantity": 5, "price": 8.99}
      ]
    }
  ]
}

# Step 4: Update profile (self-service)
curl -X PUT http://localhost:5000/customers/10 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "555-0299"
  }'

# Response:
{
  "id": 10,
  "name": "Sarah Johnson",
  "email": "sarah@example.com",
  "phone": "555-0299"
}
```

---

## 🔧 Complete Mechanic Workflow

### Scenario: Mechanic Registers, Creates Ticket, Assigns Self, Adds Parts

```bash
# Step 1: Register mechanic account
curl -X POST http://localhost:5000/mechanics/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mike Chen",
    "email": "mike@shop.com",
    "phone": "555-0200",
    "salary": 65000.00,
    "password": "mechanicPass456!"
  }'

# Response:
{
  "id": 3,
  "name": "Mike Chen",
  "email": "mike@shop.com",
  "phone": "555-0200",
  "salary": 65000.0
}

# Step 2: Login as mechanic
curl -X POST http://localhost:5000/mechanics/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "mike@shop.com",
    "password": "mechanicPass456!"
  }'

# Response:
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjozLCJyb2xlIjoibWVjaGFuaWMiLCJleHAiOjE3MDk4NTQ4MDB9.XYZ123...",
  "message": "Login successful",
  "role": "mechanic"
}

# Step 3: Create service ticket
MECHANIC_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X POST http://localhost:5000/service_tickets/ \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 10,
    "VIN": "1HGBH41JXMN109186",
    "service_desc": "Brake pad replacement",
    "service_date": "2024-03-20"
  }'

# Response:
{
  "id": 25,
  "customer_id": 10,
  "VIN": "1HGBH41JXMN109186",
  "service_desc": "Brake pad replacement",
  "service_date": "2024-03-20"
}

# Step 4: Assign self to ticket
curl -X PUT http://localhost:5000/service_tickets/25/assign-mechanic/3 \
  -H "Authorization: Bearer $MECHANIC_TOKEN"

# Response:
{
  "message": "Mechanic Mike Chen assigned to service ticket 25"
}

# Step 5: Add parts to ticket (auto-deducts stock)
curl -X POST http://localhost:5000/service_tickets/25/add-inventory \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "inventory_id": 7,
    "quantity_used": 2
  }'

# Response:
{
  "message": "Added 2x Brake Pad Set to service ticket 25",
  "part": "Brake Pad Set",
  "quantity_used": 2,
  "stock_remaining": 48
}

# Step 6: View completed ticket with all details
curl -X GET http://localhost:5000/service_tickets/25

# Response:
{
  "id": 25,
  "VIN": "1HGBH41JXMN109186",
  "service_desc": "Brake pad replacement",
  "service_date": "2024-03-20",
  "customer": {
    "id": 10,
    "name": "Sarah Johnson",
    "phone": "555-0299"
  },
  "mechanics": [
    {"id": 3, "name": "Mike Chen"}
  ],
  "parts_used": [
    {
      "id": 12,
      "part_name": "Brake Pad Set",
      "quantity_used": 2,
      "price_per_unit": 45.99,
      "total_cost": 91.98
    }
  ]
}
```

---

## 📦 Inventory Management Examples

### Scenario 1: Add New Part to Catalog

```bash
MECHANIC_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X POST http://localhost:5000/inventory/ \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "part_name": "Premium Brake Pad Set",
    "price": 49.99,
    "quantity_in_stock": 75
  }'

# Response:
{
  "id": 15,
  "part_name": "Premium Brake Pad Set",
  "price": 49.99,
  "quantity_in_stock": 75
}
```

---

### Scenario 2: Restock Existing Part

```bash
# Update quantity_in_stock (receiving shipment)
curl -X PUT http://localhost:5000/inventory/15 \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "quantity_in_stock": 150
  }'

# Response:
{
  "id": 15,
  "part_name": "Premium Brake Pad Set",
  "price": 49.99,
  "quantity_in_stock": 150
}
```

---

### Scenario 3: Search for Parts

```bash
# Search by part name (case-insensitive)
curl -X GET "http://localhost:5000/inventory/search?part_name=brake" \
  -H "Authorization: Bearer $MECHANIC_TOKEN"

# Response:
{
  "results": [
    {
      "id": 7,
      "part_name": "Brake Pad Set",
      "price": 45.99,
      "quantity_in_stock": 48
    },
    {
      "id": 15,
      "part_name": "Premium Brake Pad Set",
      "price": 49.99,
      "quantity_in_stock": 150
    },
    {
      "id": 22,
      "part_name": "Brake Rotor",
      "price": 89.99,
      "quantity_in_stock": 20
    }
  ]
}
```

---

### Scenario 4: Low-Stock Alerts (Reorder Notifications)

```bash
# Get parts with stock below threshold
curl -X GET "http://localhost:5000/inventory/low-stock?threshold=10" \
  -H "Authorization: Bearer $MECHANIC_TOKEN"

# Response:
{
  "threshold": 10,
  "count": 3,
  "parts": [
    {
      "id": 12,
      "part_name": "Oil Filter",
      "quantity_in_stock": 5,
      "price": 12.99
    },
    {
      "id": 18,
      "part_name": "Spark Plug Set",
      "quantity_in_stock": 8,
      "price": 24.99
    },
    {
      "id": 24,
      "part_name": "Air Filter",
      "quantity_in_stock": 3,
      "price": 18.99
    }
  ]
}
```

---

### Scenario 5: Remove Part from Ticket (Restores Stock)

```bash
# Get service_inventory_id first
curl -X GET http://localhost:5000/service_tickets/25

# Response shows:
{
  "parts_used": [
    {
      "service_inventory_id": 50,  # This is the ID we need
      "part_name": "Brake Pad Set",
      "quantity_used": 2
    }
  ]
}

# Remove part (restores 2 units to stock)
curl -X PUT http://localhost:5000/service_tickets/25/remove-inventory/50 \
  -H "Authorization: Bearer $MECHANIC_TOKEN"

# Response:
{
  "message": "Removed Brake Pad Set from service ticket 25",
  "part": "Brake Pad Set",
  "stock_restored": 2,
  "new_stock": 50
}
```

---

## 🔍 Complex Queries

### Scenario 1: Get Top 3 Customers by Service Ticket Count

```bash
curl -X GET http://localhost:5000/customers/top

# Response:
{
  "top_customers": [
    {
      "id": 5,
      "name": "Sarah Johnson",
      "email": "sarah@example.com",
      "ticket_count": 23
    },
    {
      "id": 12,
      "name": "Mike Williams",
      "email": "mike@example.com",
      "ticket_count": 18
    },
    {
      "id": 8,
      "name": "Emily Davis",
      "email": "emily@example.com",
      "ticket_count": 15
    }
  ]
}
```

---

### Scenario 2: Get Top 3 Mechanics by Workload

```bash
curl -X GET http://localhost:5000/mechanics/top

# Response:
{
  "top_mechanics": [
    {
      "id": 3,
      "name": "Mike Chen",
      "email": "mike@shop.com",
      "ticket_count": 34
    },
    {
      "id": 7,
      "name": "Lisa Ray",
      "email": "lisa@shop.com",
      "ticket_count": 28
    },
    {
      "id": 11,
      "name": "Tom Smith",
      "email": "tom@shop.com",
      "ticket_count": 22
    }
  ]
}
```

---

### Scenario 3: Bulk Mechanic Assignment

```bash
# Assign 3 mechanics to complex repair job
curl -X PUT http://localhost:5000/service_tickets/25/edit-mechanics \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mechanic_ids": [3, 7, 11]
  }'

# Response:
{
  "message": "Mechanics updated for service ticket 25",
  "mechanics": [
    {"id": 3, "name": "Mike Chen"},
    {"id": 7, "name": "Lisa Ray"},
    {"id": 11, "name": "Tom Smith"}
  ]
}
```

---

### Scenario 4: Paginated Customer List with Nested Tickets

```bash
# Get page 2, 5 customers per page
curl -X GET "http://localhost:5000/customers/?page=2&per_page=5"

# Response:
{
  "customers": [
    {
      "id": 6,
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "555-0100",
      "service_tickets": [
        {
          "id": 10,
          "VIN": "1HGBH41JXMN109186",
          "service_desc": "Oil change"
        }
      ]
    },
    # ... 4 more customers
  ],
  "pagination": {
    "page": 2,
    "per_page": 5,
    "total_pages": 10,
    "total_items": 47
  }
}
```

---

## ❌ Error Handling

### Example 1: Insufficient Stock

```bash
# Attempt to add more parts than available
curl -X POST http://localhost:5000/service_tickets/25/add-inventory \
  -H "Authorization: Bearer $MECHANIC_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "inventory_id": 7,
    "quantity_used": 100
  }'

# Response (400 Bad Request):
{
  "error": "Insufficient stock. Only 48 available",
  "part": "Brake Pad Set",
  "requested": 100,
  "available": 48
}
```

---

### Example 2: Invalid Token

```bash
curl -X GET http://localhost:5000/customers/my-tickets \
  -H "Authorization: Bearer invalid_token_here"

# Response (401 Unauthorized):
{
  "error": "Invalid token",
  "status": 401
}
```

---

### Example 3: Wrong Role

```bash
# Customer token used on mechanic endpoint
curl -X POST http://localhost:5000/service_tickets/ \
  -H "Authorization: Bearer $CUSTOMER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 10,
    "VIN": "123",
    "service_desc": "test"
  }'

# Response (403 Forbidden):
{
  "error": "Mechanic access required",
  "status": 403
}
```

---

### Example 4: Rate Limit Exceeded

```bash
# After 5 login attempts in 1 minute
curl -X POST http://localhost:5000/customers/login \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "test"}'

# Response (429 Too Many Requests):
{
  "error": "Rate limit exceeded. Try again in 60 seconds",
  "retry_after": 60
}
```

---

## 🐍 Python Client Examples

### Complete Customer Workflow (Python)

```python
import requests
from typing import Optional

BASE_URL = "http://localhost:5000"

class AutofulCustomerClient:
    def __init__(self):
        self.token: Optional[str] = None
        self.user_id: Optional[int] = None

    def register(self, name: str, email: str, phone: str, password: str):
        """Register new customer account"""
        response = requests.post(
            f"{BASE_URL}/customers/",
            json={
                "name": name,
                "email": email,
                "phone": phone,
                "password": password
            }
        )
        response.raise_for_status()
        data = response.json()
        self.user_id = data['id']
        return data

    def login(self, email: str, password: str):
        """Login and store JWT token"""
        response = requests.post(
            f"{BASE_URL}/customers/login",
            json={"email": email, "password": password}
        )
        response.raise_for_status()
        data = response.json()
        self.token = data['token']
        return data

    def get_my_tickets(self):
        """Get own service tickets (requires login)"""
        if not self.token:
            raise ValueError("Must login first")

        response = requests.get(
            f"{BASE_URL}/customers/my-tickets",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        response.raise_for_status()
        return response.json()

    def update_profile(self, **fields):
        """Update profile fields (requires login)"""
        if not self.token or not self.user_id:
            raise ValueError("Must login first")

        response = requests.put(
            f"{BASE_URL}/customers/{self.user_id}",
            headers={"Authorization": f"Bearer {self.token}"},
            json=fields
        )
        response.raise_for_status()
        return response.json()

# Usage
client = AutofulCustomerClient()

# Register
customer = client.register(
    name="Sarah Johnson",
    email="sarah@example.com",
    phone="555-0199",
    password="mySecurePass123!"
)
print(f"Registered customer: {customer['name']} (ID: {customer['id']})")

# Login
login_data = client.login(
    email="sarah@example.com",
    password="mySecurePass123!"
)
print(f"Logged in successfully. Token: {login_data['token'][:50]}...")

# Get tickets
tickets = client.get_my_tickets()
print(f"Found {len(tickets['tickets'])} service tickets")

# Update profile
updated = client.update_profile(phone="555-0299")
print(f"Updated phone to: {updated['phone']}")
```

---

### Complete Mechanic Workflow (Python)

```python
import requests
from typing import Optional

BASE_URL = "http://localhost:5000"

class AutofulMechanicClient:
    def __init__(self):
        self.token: Optional[str] = None
        self.user_id: Optional[int] = None

    def register(self, name: str, email: str, phone: str, salary: float, password: str):
        """Register new mechanic account"""
        response = requests.post(
            f"{BASE_URL}/mechanics/",
            json={
                "name": name,
                "email": email,
                "phone": phone,
                "salary": salary,
                "password": password
            }
        )
        response.raise_for_status()
        data = response.json()
        self.user_id = data['id']
        return data

    def login(self, email: str, password: str):
        """Login and store JWT token"""
        response = requests.post(
            f"{BASE_URL}/mechanics/login",
            json={"email": email, "password": password}
        )
        response.raise_for_status()
        data = response.json()
        self.token = data['token']
        return data

    def create_ticket(self, customer_id: int, vin: str, service_desc: str, service_date: str):
        """Create service ticket (requires login)"""
        if not self.token:
            raise ValueError("Must login first")

        response = requests.post(
            f"{BASE_URL}/service_tickets/",
            headers={"Authorization": f"Bearer {self.token}"},
            json={
                "customer_id": customer_id,
                "VIN": vin,
                "service_desc": service_desc,
                "service_date": service_date
            }
        )
        response.raise_for_status()
        return response.json()

    def assign_to_ticket(self, ticket_id: int):
        """Assign self to service ticket (requires login)"""
        if not self.token or not self.user_id:
            raise ValueError("Must login first")

        response = requests.put(
            f"{BASE_URL}/service_tickets/{ticket_id}/assign-mechanic/{self.user_id}",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        response.raise_for_status()
        return response.json()

    def add_part_to_ticket(self, ticket_id: int, inventory_id: int, quantity: int = 1):
        """Add part to ticket (auto-deducts stock)"""
        if not self.token:
            raise ValueError("Must login first")

        response = requests.post(
            f"{BASE_URL}/service_tickets/{ticket_id}/add-inventory",
            headers={"Authorization": f"Bearer {self.token}"},
            json={
                "inventory_id": inventory_id,
                "quantity_used": quantity
            }
        )
        response.raise_for_status()
        return response.json()

    def search_parts(self, part_name: str):
        """Search inventory by part name"""
        if not self.token:
            raise ValueError("Must login first")

        response = requests.get(
            f"{BASE_URL}/inventory/search",
            params={"part_name": part_name},
            headers={"Authorization": f"Bearer {self.token}"}
        )
        response.raise_for_status()
        return response.json()

    def check_low_stock(self, threshold: int = 10):
        """Get low-stock alerts"""
        if not self.token:
            raise ValueError("Must login first")

        response = requests.get(
            f"{BASE_URL}/inventory/low-stock",
            params={"threshold": threshold},
            headers={"Authorization": f"Bearer {self.token}"}
        )
        response.raise_for_status()
        return response.json()

# Usage
mechanic = AutofulMechanicClient()

# Register
mechanic_data = mechanic.register(
    name="Mike Chen",
    email="mike@shop.com",
    phone="555-0200",
    salary=65000.00,
    password="mechanicPass456!"
)
print(f"Registered mechanic: {mechanic_data['name']} (ID: {mechanic_data['id']})")

# Login
mechanic.login(email="mike@shop.com", password="mechanicPass456!")
print("Logged in successfully")

# Create ticket
ticket = mechanic.create_ticket(
    customer_id=10,
    vin="1HGBH41JXMN109186",
    service_desc="Brake pad replacement",
    service_date="2024-03-20"
)
print(f"Created ticket #{ticket['id']}")

# Assign self to ticket
mechanic.assign_to_ticket(ticket['id'])
print(f"Assigned to ticket #{ticket['id']}")

# Search for brake pads
parts = mechanic.search_parts("brake")
print(f"Found {len(parts['results'])} brake parts")

# Add part to ticket
if parts['results']:
    part = parts['results'][0]
    result = mechanic.add_part_to_ticket(
        ticket_id=ticket['id'],
        inventory_id=part['id'],
        quantity=2
    )
    print(f"Added {result['quantity_used']}x {result['part']} to ticket")
    print(f"Stock remaining: {result['stock_remaining']}")

# Check low stock
low_stock = mechanic.check_low_stock(threshold=10)
print(f"Found {low_stock['count']} parts below threshold")
for part in low_stock['parts']:
    print(f"  - {part['part_name']}: {part['quantity_in_stock']} in stock")
```

---

## 🌐 JavaScript Client Examples

### Fetch API (Modern JavaScript)

```javascript
const BASE_URL = 'http://localhost:5000';

class AutofulClient {
  constructor() {
    this.token = null;
    this.userId = null;
  }

  async registerCustomer(name, email, phone, password) {
    const response = await fetch(`${BASE_URL}/customers/`, {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({name, email, phone, password})
    });

    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const data = await response.json();
    this.userId = data.id;
    return data;
  }

  async loginCustomer(email, password) {
    const response = await fetch(`${BASE_URL}/customers/login`, {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({email, password})
    });

    if (!response.ok) throw new Error(`HTTP ${response.status}`);

    const data = await response.json();
    this.token = data.token;
    return data;
  }

  async getMyTickets() {
    if (!this.token) throw new Error('Must login first');

    const response = await fetch(`${BASE_URL}/customers/my-tickets`, {
      headers: {'Authorization': `Bearer ${this.token}`}
    });

    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  }

  async updateProfile(fields) {
    if (!this.token || !this.userId) throw new Error('Must login first');

    const response = await fetch(`${BASE_URL}/customers/${this.userId}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.token}`
      },
      body: JSON.stringify(fields)
    });

    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  }
}

// Usage
const client = new AutofulClient();

(async () => {
  try {
    // Register
    const customer = await client.registerCustomer(
      'Sarah Johnson',
      'sarah@example.com',
      '555-0199',
      'mySecurePass123!'
    );
    console.log('Registered:', customer);

    // Login
    const loginData = await client.loginCustomer(
      'sarah@example.com',
      'mySecurePass123!'
    );
    console.log('Logged in. Token:', loginData.token.substring(0, 50) + '...');

    // Get tickets
    const tickets = await client.getMyTickets();
    console.log(`Found ${tickets.tickets.length} tickets`);

    // Update profile
    const updated = await client.updateProfile({phone: '555-0299'});
    console.log('Updated phone:', updated.phone);

  } catch (error) {
    console.error('Error:', error.message);
  }
})();
```

---

## 📚 Related Documentation

- **[API Reference](./API-Reference)** - Complete endpoint documentation
- **[Authentication Guide](./Authentication-Guide)** - JWT flow and security
- **[Database Schema](./Database-Schema)** - Data model details

---

**[← Back to README](../README)**
