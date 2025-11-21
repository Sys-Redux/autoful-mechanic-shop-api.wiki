# 📦 Installation Guide

Complete setup instructions for the Autoful API in development and production environments.

---

## 🎯 Prerequisites

Before you begin, ensure you have the following installed:

| Software | Version | Purpose |
|----------|---------|---------|
| **Python** | 3.10+ | Application runtime |
| **MySQL** | 8.0+ | Database server |
| **pip** | Latest | Python package manager |
| **Git** | Latest | Version control |

### Verify Prerequisites

```bash
# Check Python version
python --version  # Should be 3.10 or higher

# Check MySQL version
mysql --version  # Should be 8.0 or higher

# Check pip
pip --version

# Check Git
git --version
```

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Clone Repository

```bash
git clone https://github.com/Sys-Redux/autoful-mechanic-shop-api.git
cd autoful-mechanic-shop-api
```

### Step 2: Create Virtual Environment

**Linux/Mac:**
```bash
python -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Expected output:**
```
Successfully installed Flask-3.1.2 SQLAlchemy-2.0.36 marshmallow-3.23.2 ...
```

### Step 4: Configure Database

#### Create MySQL Database

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE autoful CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Create user (optional, recommended for production)
CREATE USER 'autoful_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON autoful.* TO 'autoful_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Update Configuration File

Edit `config.py` with your MySQL credentials:

```python
class Config:
    # Development database
    SQLALCHEMY_DATABASE_URI = 'mysql+mysqlconnector://root:your_password@localhost/autoful'

    # Or use dedicated user
    SQLALCHEMY_DATABASE_URI = 'mysql+mysqlconnector://autoful_user:your_secure_password@localhost/autoful'

    SQLALCHEMY_TRACK_MODIFICATIONS = False

    # JWT Secret Key (change in production!)
    SECRET_KEY = 'your-secret-key-here-change-in-production'
```

**⚠️ Security Warning:** Never commit real credentials to Git. Use environment variables in production.

### Step 5: Initialize Database

```bash
python app.py
```

**Expected output:**
```
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment.
 * Running on http://127.0.0.1:5000
```

The application will automatically create all database tables on first run.

### Step 6: Verify Installation

Open a new terminal and test the API:

```bash
# Test health endpoint
curl http://localhost:5000/

# Expected response: API connection successful
```

**🎉 Success!** Your API is now running at `http://localhost:5000`

---

## 📋 Complete Dependency List

Here's what gets installed from `requirements.txt`:

| Package | Version | Purpose |
|---------|---------|---------|
| `Flask` | 3.1.2 | Web framework |
| `SQLAlchemy` | 2.0.36 | ORM |
| `marshmallow` | 3.23.2 | Validation |
| `marshmallow-sqlalchemy` | 1.1.0 | SQLAlchemy integration |
| `mysql-connector-python` | 9.1.0 | MySQL driver |
| `python-jose` | 3.3.0 | JWT tokens |
| `bcrypt` | 4.2.1 | Password hashing |
| `Flask-Limiter` | 3.8.0 | Rate limiting |
| `Flask-Caching` | 2.3.0 | Response caching |

**Total:** 33 packages (including dependencies)

---

## 🔧 Configuration Options

### Environment Variables (Recommended for Production)

Create a `.env` file in the project root:

```bash
# Database
DATABASE_URL=mysql+mysqlconnector://user:pass@localhost/autoful

# Security
SECRET_KEY=your-super-secret-jwt-key-min-32-chars
JWT_EXPIRATION_HOURS=1

# Flask
FLASK_ENV=production
FLASK_DEBUG=False

# Rate Limiting
RATELIMIT_STORAGE_URL=redis://localhost:6379
```

Update `config.py` to use environment variables:

```python
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    SQLALCHEMY_DATABASE_URI = os.getenv('DATABASE_URL')
    SECRET_KEY = os.getenv('SECRET_KEY')
    # ... other settings
```

Install `python-dotenv`:
```bash
pip install python-dotenv
```

---

## 🧪 Testing Installation

### Import Postman Collection

1. Open Postman
2. Click **Import**
3. Select `MechanicShop.postman_collection.json`
4. Collection includes 31 pre-configured requests

### Manual Testing

#### 1. Create a Customer

```bash
curl -X POST http://localhost:5000/customers/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "555-0100",
    "password": "securepass123"
  }'
```

**Expected response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-0100"
}
```

#### 2. Create a Mechanic

```bash
curl -X POST http://localhost:5000/mechanics/ \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mike Chen",
    "email": "mike@shop.com",
    "phone": "555-0200",
    "salary": 65000.00,
    "password": "mechanicpass123"
  }'
```

#### 3. Login as Mechanic

```bash
curl -X POST http://localhost:5000/mechanics/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "mike@shop.com",
    "password": "mechanicpass123"
  }'
```

**Expected response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "message": "Login successful",
  "role": "mechanic"
}
```

#### 4. Create Service Ticket (Requires JWT)

```bash
# Save token from previous step
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

curl -X POST http://localhost:5000/service_tickets/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 1,
    "VIN": "1HGBH41JXMN109186",
    "service_desc": "Oil change and tire rotation",
    "service_date": "2024-03-15"
  }'
```

---

## 🐳 Docker Installation (Optional)

### Using Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: autoful
      MYSQL_USER: autoful_user
      MYSQL_PASSWORD: autoful_pass
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  api:
    build: .
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: mysql+mysqlconnector://autoful_user:autoful_pass@mysql/autoful
      SECRET_KEY: docker-secret-key-change-in-production
    depends_on:
      - mysql

volumes:
  mysql_data:
```

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

**Run with Docker:**

```bash
docker-compose up --build
```

---

## 🚨 Troubleshooting

### Common Issues

#### 1. "ModuleNotFoundError: No module named 'flask'"

**Solution:** Virtual environment not activated

```bash
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

#### 2. "Access denied for user 'root'@'localhost'"

**Solution:** Incorrect MySQL credentials in `config.py`

- Verify username and password
- Check MySQL is running: `sudo systemctl status mysql`

#### 3. "Can't connect to MySQL server on 'localhost'"

**Solution:** MySQL not running

```bash
# Linux
sudo systemctl start mysql

# Mac
brew services start mysql

# Windows
net start MySQL80
```

#### 4. "Port 5000 already in use"

**Solution:** Another process using port 5000

```bash
# Find process
lsof -i :5000  # Linux/Mac
netstat -ano | findstr :5000  # Windows

# Kill process or change port in app.py
app.run(port=8080)
```

#### 5. "JWT token invalid or expired"

**Solution:** Token expired (1-hour lifetime)

- Generate new token by logging in again
- Check system clock is correct

---

## 🔐 Security Checklist

Before deploying to production:

- [ ] Change `SECRET_KEY` to random 32+ character string
- [ ] Use environment variables for sensitive data
- [ ] Create dedicated MySQL user (not root)
- [ ] Enable MySQL SSL connections
- [ ] Set `FLASK_DEBUG=False`
- [ ] Configure HTTPS/TLS
- [ ] Set up firewall rules (allow only port 443)
- [ ] Enable MySQL binary logging for backups
- [ ] Implement log rotation
- [ ] Set up monitoring (error tracking, performance)

---

## 📚 Next Steps

Now that installation is complete:

1. **[API Reference](./API-Reference.md)** - Learn all available endpoints
2. **[Authentication Guide](./Authentication-Guide.md)** - Understand JWT flow
3. **[Database Schema](./Database-Schema.md)** - See complete data model
4. **[Code Examples](./Code-Examples.md)** - Real-world usage patterns

---

## 💬 Need Help?

- **Email:** edge.t.xyz@gmail.com
- **Discord:** sys_redux
- **GitHub Issues:** [Report a bug](https://github.com/Sys-Redux/autoful-mechanic-shop-api/issues)

---

**[← Back to README](../README2.md)**
