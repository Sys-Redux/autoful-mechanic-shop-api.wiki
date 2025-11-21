# 🗄️ Database Schema

Complete documentation of the Autoful database structure, relationships, and design decisions.

---

## 📊 Entity Relationship Diagram

<div align="center">

![Database Schema](../images/database.png)

**5 models with normalized 3NF structure and 2 many-to-many relationships**

</div>

---

## 🎯 Database Overview

### Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Database** | MySQL 8.0 | ACID-compliant relational storage |
| **ORM** | SQLAlchemy 2.0 | Object-relational mapping with type hints |
| **Migrations** | SQLAlchemy DDL | Automatic table creation |
| **Character Set** | utf8mb4 | Full Unicode support (emojis, international characters) |

### Design Principles

- ✅ **3NF Normalization** - Eliminates redundancy, ensures data integrity
- ✅ **Foreign Key Constraints** - Enforces referential integrity
- ✅ **Cascade Rules** - Automatic cleanup of related records
- ✅ **Unique Constraints** - Prevents duplicate emails
- ✅ **Junction Tables** - Proper many-to-many relationships
- ✅ **Descriptive Naming** - Clear, self-documenting column names

---

## 📋 Table Schemas

### 1. Customer Table

**Purpose:** Store customer account information and contact details

```sql
CREATE TABLE customer (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15),
    password VARCHAR(255) NOT NULL,
    INDEX idx_customer_email (email)
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique customer identifier |
| `name` | VARCHAR(100) | NOT NULL | Full customer name |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE | Login email (indexed) |
| `phone` | VARCHAR(15) | NULLABLE | Contact phone number |
| `password` | VARCHAR(255) | NOT NULL | bcrypt hashed password |

**Relationships:**
- One-to-Many with `service_ticket` (a customer can have many service tickets)

**Indexes:**
- `PRIMARY KEY (id)` - Fast lookups by customer ID
- `UNIQUE KEY (email)` - Enforces unique emails, fast login queries

**Business Rules:**
- Email must be unique across all customers
- Password stored as bcrypt hash (60-character string)
- Deleting customer cascades to all their service tickets

**Example Record:**
```sql
INSERT INTO customer (name, email, phone, password) VALUES
('John Doe', 'john@example.com', '555-0100', '$2b$12$AbC123...XyZ789');
```

---

### 2. Mechanic Table

**Purpose:** Store mechanic account information and salary data

```sql
CREATE TABLE mechanic (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15),
    salary DECIMAL(10, 2) NOT NULL,
    password VARCHAR(255) NOT NULL,
    INDEX idx_mechanic_email (email)
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique mechanic identifier |
| `name` | VARCHAR(100) | NOT NULL | Full mechanic name |
| `email` | VARCHAR(100) | NOT NULL, UNIQUE | Login email (indexed) |
| `phone` | VARCHAR(15) | NULLABLE | Contact phone number |
| `salary` | DECIMAL(10, 2) | NOT NULL | Annual salary (e.g., 65000.00) |
| `password` | VARCHAR(255) | NOT NULL | bcrypt hashed password |

**Relationships:**
- Many-to-Many with `service_ticket` via `service_mechanics` junction table

**Indexes:**
- `PRIMARY KEY (id)` - Fast lookups by mechanic ID
- `UNIQUE KEY (email)` - Enforces unique emails, fast login queries

**Business Rules:**
- Email must be unique across all mechanics
- Salary stored with 2 decimal precision (cents)
- Cannot delete mechanic if assigned to any service tickets (foreign key constraint)

**Example Record:**
```sql
INSERT INTO mechanic (name, email, phone, salary, password) VALUES
('Mike Chen', 'mike@shop.com', '555-0200', 65000.00, '$2b$12$AbC123...XyZ789');
```

---

### 3. Service Ticket Table

**Purpose:** Store service work orders with customer and vehicle information

```sql
CREATE TABLE service_ticket (
    id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    VIN VARCHAR(17) NOT NULL,
    service_desc TEXT NOT NULL,
    service_date DATE NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(id) ON DELETE CASCADE,
    INDEX idx_service_ticket_customer (customer_id),
    INDEX idx_service_ticket_vin (VIN)
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique ticket identifier |
| `customer_id` | INT | NOT NULL, FOREIGN KEY | References `customer.id` |
| `VIN` | VARCHAR(17) | NOT NULL | Vehicle Identification Number |
| `service_desc` | TEXT | NOT NULL | Description of work performed |
| `service_date` | DATE | NOT NULL | Date service was/will be performed |

**Relationships:**
- Many-to-One with `customer` (many tickets belong to one customer)
- Many-to-Many with `mechanic` via `service_mechanics` junction table
- One-to-Many with `service_inventories` (a ticket can use many parts)

**Indexes:**
- `PRIMARY KEY (id)` - Fast lookups by ticket ID
- `INDEX (customer_id)` - Fast queries for customer's tickets
- `INDEX (VIN)` - Fast vehicle history lookups

**Business Rules:**
- Must reference valid customer (foreign key enforced)
- VIN is 17 characters (standard format)
- Deleting ticket removes all mechanic assignments (cascade via junction table)
- Deleting ticket restores stock for all parts used (handled by application logic)

**Example Record:**
```sql
INSERT INTO service_ticket (customer_id, VIN, service_desc, service_date) VALUES
(5, '1HGBH41JXMN109186', 'Oil change and tire rotation', '2024-03-15');
```

---

### 4. Service Mechanics Junction Table (Many-to-Many)

**Purpose:** Link mechanics to service tickets (a ticket can have multiple mechanics, a mechanic can work multiple tickets)

```sql
CREATE TABLE service_mechanics (
    service_ticket_id INT NOT NULL,
    mechanic_id INT NOT NULL,
    PRIMARY KEY (service_ticket_id, mechanic_id),
    FOREIGN KEY (service_ticket_id) REFERENCES service_ticket(id) ON DELETE CASCADE,
    FOREIGN KEY (mechanic_id) REFERENCES mechanic(id) ON DELETE CASCADE
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `service_ticket_id` | INT | PRIMARY KEY (composite), FOREIGN KEY | References `service_ticket.id` |
| `mechanic_id` | INT | PRIMARY KEY (composite), FOREIGN KEY | References `mechanic.id` |

**Relationships:**
- Many-to-Many bridge between `service_ticket` and `mechanic`

**Composite Primary Key:**
- `(service_ticket_id, mechanic_id)` - Prevents duplicate assignments

**Business Rules:**
- Composite PK prevents same mechanic assigned twice to same ticket
- Deleting service ticket removes all mechanic assignments (CASCADE)
- Deleting mechanic removes all their assignments (CASCADE)

**Example Records:**
```sql
-- Ticket #10 assigned to mechanics #3 and #7
INSERT INTO service_mechanics (service_ticket_id, mechanic_id) VALUES
(10, 3),
(10, 7);
```

---

### 5. Inventory Table

**Purpose:** Store parts catalog with pricing and stock levels

```sql
CREATE TABLE inventory (
    id INT AUTO_INCREMENT PRIMARY KEY,
    part_name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity_in_stock INT NOT NULL DEFAULT 0,
    INDEX idx_inventory_part_name (part_name)
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique part identifier |
| `part_name` | VARCHAR(100) | NOT NULL | Descriptive part name |
| `price` | DECIMAL(10, 2) | NOT NULL | Unit price (e.g., 45.99) |
| `quantity_in_stock` | INT | NOT NULL, DEFAULT 0 | Current stock level |

**Relationships:**
- One-to-Many with `service_inventories` (a part can be used on many tickets)

**Indexes:**
- `PRIMARY KEY (id)` - Fast lookups by part ID
- `INDEX (part_name)` - Fast search queries

**Business Rules:**
- Stock is automatically reduced when part added to ticket
- Stock is automatically restored when part removed from ticket
- Cannot delete part if it has usage history (foreign key constraint)
- Negative stock prevented by application validation

**Example Record:**
```sql
INSERT INTO inventory (part_name, price, quantity_in_stock) VALUES
('Brake Pad Set', 45.99, 50);
```

---

### 6. Service Inventories Junction Table (Many-to-Many)

**Purpose:** Link parts to service tickets with quantity tracking (a ticket can use multiple parts, a part can be used on multiple tickets)

```sql
CREATE TABLE service_inventories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    service_ticket_id INT NOT NULL,
    inventory_id INT NOT NULL,
    quantity_used INT NOT NULL DEFAULT 1,
    FOREIGN KEY (service_ticket_id) REFERENCES service_ticket(id) ON DELETE CASCADE,
    FOREIGN KEY (inventory_id) REFERENCES inventory(id) ON DELETE CASCADE,
    INDEX idx_service_inventories_ticket (service_ticket_id),
    INDEX idx_service_inventories_part (inventory_id)
);
```

**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique usage record identifier |
| `service_ticket_id` | INT | NOT NULL, FOREIGN KEY | References `service_ticket.id` |
| `inventory_id` | INT | NOT NULL, FOREIGN KEY | References `inventory.id` |
| `quantity_used` | INT | NOT NULL, DEFAULT 1 | Number of units used on this ticket |

**Relationships:**
- Many-to-Many bridge between `service_ticket` and `inventory`

**Indexes:**
- `PRIMARY KEY (id)` - Fast lookups by usage record
- `INDEX (service_ticket_id)` - Fast queries for ticket's parts
- `INDEX (inventory_id)` - Fast queries for part usage history

**Business Rules:**
- Same part can be added multiple times to same ticket (separate records)
- Adding part deducts `quantity_used` from `inventory.quantity_in_stock`
- Removing part restores `quantity_used` to `inventory.quantity_in_stock`
- Deleting ticket restores stock for all parts (handled by application logic)

**Example Records:**
```sql
-- Ticket #10 used 2x Brake Pads (#7) and 1x Oil Filter (#12)
INSERT INTO service_inventories (service_ticket_id, inventory_id, quantity_used) VALUES
(10, 7, 2),
(10, 12, 1);
```

---

## 🔗 Relationship Details

### One-to-Many: Customer → Service Tickets

```
customer (1) ────< (∞) service_ticket
     ↓                        ↓
   id (PK)            customer_id (FK)
```

**Example:**
- Customer "John Doe" (id=5) has 3 service tickets (ids: 10, 15, 22)

**Query:**
```sql
-- Get all tickets for customer #5
SELECT * FROM service_ticket WHERE customer_id = 5;
```

**Cascade Behavior:**
```sql
-- Deleting customer #5 automatically deletes their 3 tickets
DELETE FROM customer WHERE id = 5;
-- Result: service_ticket records 10, 15, 22 also deleted
```

---

### Many-to-Many: Service Tickets ↔ Mechanics

```
service_ticket (∞) ────< service_mechanics >──── (∞) mechanic
       ↓                         ↓                        ↓
     id (PK)          service_ticket_id (FK)         id (PK)
                      mechanic_id (FK)
```

**Example:**
- Service ticket #10 assigned to mechanics #3 and #7
- Mechanic #3 is also assigned to tickets #10, #15, and #22

**Query:**
```sql
-- Get all mechanics for ticket #10
SELECT m.* FROM mechanic m
JOIN service_mechanics sm ON m.id = sm.mechanic_id
WHERE sm.service_ticket_id = 10;

-- Get all tickets for mechanic #3
SELECT st.* FROM service_ticket st
JOIN service_mechanics sm ON st.id = sm.service_ticket_id
WHERE sm.mechanic_id = 3;
```

**Cascade Behavior:**
```sql
-- Deleting ticket #10 removes junction records
DELETE FROM service_ticket WHERE id = 10;
-- Result: service_mechanics records (10, 3) and (10, 7) also deleted
-- BUT: mechanic records #3 and #7 remain (only junction deleted)
```

---

### Many-to-Many: Service Tickets ↔ Inventory

```
service_ticket (∞) ────< service_inventories >──── (∞) inventory
       ↓                         ↓                          ↓
     id (PK)          service_ticket_id (FK)           id (PK)
                      inventory_id (FK)
                      quantity_used
```

**Example:**
- Service ticket #10 used 2x "Brake Pad Set" (#7) and 1x "Oil Filter" (#12)
- "Brake Pad Set" (#7) has been used on 15 different tickets

**Query:**
```sql
-- Get all parts used on ticket #10
SELECT i.part_name, si.quantity_used, i.price
FROM inventory i
JOIN service_inventories si ON i.id = si.inventory_id
WHERE si.service_ticket_id = 10;

-- Get usage history for "Brake Pad Set" (#7)
SELECT st.id, st.service_date, si.quantity_used
FROM service_ticket st
JOIN service_inventories si ON st.id = si.service_ticket_id
WHERE si.inventory_id = 7;
```

**Stock Management:**
```sql
-- When adding 2x Brake Pads to ticket #10:
-- 1. Create junction record
INSERT INTO service_inventories (service_ticket_id, inventory_id, quantity_used)
VALUES (10, 7, 2);

-- 2. Deduct from stock (application logic)
UPDATE inventory SET quantity_in_stock = quantity_in_stock - 2 WHERE id = 7;

-- When removing part from ticket:
-- 1. Delete junction record
DELETE FROM service_inventories WHERE id = 50;

-- 2. Restore stock (application logic)
UPDATE inventory SET quantity_in_stock = quantity_in_stock + 2 WHERE id = 7;
```

---

## 📐 Normalization Analysis

### First Normal Form (1NF)

✅ **All attributes are atomic (no repeating groups)**

**Bad Design (violates 1NF):**
```sql
CREATE TABLE service_ticket (
    id INT,
    mechanics VARCHAR(255),  -- "Mike Chen, Lisa Ray, Tom Smith"
    parts_used VARCHAR(255)  -- "Brake Pads, Oil Filter"
);
```

**Good Design (our implementation):**
- Mechanics stored in separate `mechanic` table
- Junction table `service_mechanics` links tickets to mechanics
- Each row represents one relationship (atomic)

---

### Second Normal Form (2NF)

✅ **All non-key attributes fully depend on primary key (no partial dependencies)**

**Bad Design (violates 2NF):**
```sql
CREATE TABLE service_mechanics (
    service_ticket_id INT,
    mechanic_id INT,
    mechanic_name VARCHAR(100),  -- Depends only on mechanic_id, not full PK
    PRIMARY KEY (service_ticket_id, mechanic_id)
);
```

**Good Design (our implementation):**
- `mechanic_name` stored in `mechanic` table, not junction table
- Junction table only stores relationship (ticket + mechanic IDs)

---

### Third Normal Form (3NF)

✅ **No transitive dependencies (non-key attributes don't depend on other non-key attributes)**

**Bad Design (violates 3NF):**
```sql
CREATE TABLE service_ticket (
    id INT,
    customer_id INT,
    customer_name VARCHAR(100),  -- Depends on customer_id (transitive)
    customer_email VARCHAR(100)  -- Depends on customer_id (transitive)
);
```

**Good Design (our implementation):**
- Customer details stored in `customer` table
- Service ticket only stores `customer_id` (foreign key)
- To get customer name, join to `customer` table

---

## 🔧 SQLAlchemy Model Definitions

### Customer Model

```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import relationship
from app.extensions import db

class Customer(db.Model):
    __tablename__ = 'customer'

    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(100), nullable=False, unique=True)
    phone = Column(String(15))
    password = Column(String(255), nullable=False)

    # Relationships
    service_tickets = relationship(
        'ServiceTicket',
        back_populates='customer',
        cascade='all, delete-orphan'
    )
```

---

### Mechanic Model

```python
from sqlalchemy import Column, Integer, String, Numeric
from sqlalchemy.orm import relationship
from app.extensions import db

class Mechanic(db.Model):
    __tablename__ = 'mechanic'

    id = Column(Integer, primary_key=True)
    name = Column(String(100), nullable=False)
    email = Column(String(100), nullable=False, unique=True)
    phone = Column(String(15))
    salary = Column(Numeric(10, 2), nullable=False)
    password = Column(String(255), nullable=False)

    # Relationships
    service_tickets = relationship(
        'ServiceTicket',
        secondary='service_mechanics',
        back_populates='mechanics'
    )
```

---

### Service Ticket Model

```python
from sqlalchemy import Column, Integer, String, Text, Date, ForeignKey, Table
from sqlalchemy.orm import relationship
from app.extensions import db

# Junction table for many-to-many
service_mechanics = Table(
    'service_mechanics',
    db.Model.metadata,
    Column('service_ticket_id', Integer, ForeignKey('service_ticket.id'), primary_key=True),
    Column('mechanic_id', Integer, ForeignKey('mechanic.id'), primary_key=True)
)

class ServiceTicket(db.Model):
    __tablename__ = 'service_ticket'

    id = Column(Integer, primary_key=True)
    customer_id = Column(Integer, ForeignKey('customer.id'), nullable=False)
    VIN = Column(String(17), nullable=False)
    service_desc = Column(Text, nullable=False)
    service_date = Column(Date, nullable=False)

    # Relationships
    customer = relationship('Customer', back_populates='service_tickets')
    mechanics = relationship(
        'Mechanic',
        secondary=service_mechanics,
        back_populates='service_tickets'
    )
    service_inventories = relationship(
        'ServiceInventory',
        back_populates='service_ticket',
        cascade='all, delete-orphan'
    )
```

---

### Inventory Model

```python
from sqlalchemy import Column, Integer, String, Numeric
from sqlalchemy.orm import relationship
from app.extensions import db

class Inventory(db.Model):
    __tablename__ = 'inventory'

    id = Column(Integer, primary_key=True)
    part_name = Column(String(100), nullable=False)
    price = Column(Numeric(10, 2), nullable=False)
    quantity_in_stock = Column(Integer, nullable=False, default=0)

    # Relationships
    service_inventories = relationship(
        'ServiceInventory',
        back_populates='inventory'
    )
```

---

### Service Inventory Model

```python
from sqlalchemy import Column, Integer, ForeignKey
from sqlalchemy.orm import relationship
from app.extensions import db

class ServiceInventory(db.Model):
    __tablename__ = 'service_inventories'

    id = Column(Integer, primary_key=True)
    service_ticket_id = Column(Integer, ForeignKey('service_ticket.id'), nullable=False)
    inventory_id = Column(Integer, ForeignKey('inventory.id'), nullable=False)
    quantity_used = Column(Integer, nullable=False, default=1)

    # Relationships
    service_ticket = relationship('ServiceTicket', back_populates='service_inventories')
    inventory = relationship('Inventory', back_populates='service_inventories')
```

---

## 🧪 Sample Database Queries

### Complex Join Queries

**Get customer with all their tickets and assigned mechanics:**
```sql
SELECT
    c.name AS customer_name,
    st.id AS ticket_id,
    st.VIN,
    st.service_desc,
    GROUP_CONCAT(m.name) AS mechanics
FROM customer c
LEFT JOIN service_ticket st ON c.id = st.customer_id
LEFT JOIN service_mechanics sm ON st.id = sm.service_ticket_id
LEFT JOIN mechanic m ON sm.mechanic_id = m.id
WHERE c.id = 5
GROUP BY st.id;
```

**Get ticket with total parts cost:**
```sql
SELECT
    st.id,
    st.VIN,
    st.service_desc,
    SUM(si.quantity_used * i.price) AS total_parts_cost
FROM service_ticket st
LEFT JOIN service_inventories si ON st.id = si.service_ticket_id
LEFT JOIN inventory i ON si.inventory_id = i.id
WHERE st.id = 10
GROUP BY st.id;
```

**Find mechanics with workload over 20 tickets:**
```sql
SELECT
    m.name,
    COUNT(sm.service_ticket_id) AS ticket_count
FROM mechanic m
JOIN service_mechanics sm ON m.id = sm.mechanic_id
GROUP BY m.id
HAVING ticket_count > 20
ORDER BY ticket_count DESC;
```

---

## 📚 Related Documentation

- **[API Reference](./API-Reference)** - How to query this data via API
- **[Code Examples](./Code-Examples)** - SQLAlchemy query examples
- **[Installation Guide](./Installation-Guide)** - Database setup instructions

---

**[← Back to README](../README)**
