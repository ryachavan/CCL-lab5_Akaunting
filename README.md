# CCL 5 - AWS RDS and DynamoDB Implementation

## Overview
This repository documents two related deliverables for Cloud Computing Lab 5:

Assignment 1: Migrated the Akaunting accounting application (deployed on AWS EC2 in Lab 4) from a local MariaDB database to a managed AWS RDS (MySQL) instance.

Assignment 2: Implemented a standalone Flask CRUD application on the same EC2 instance, using AWS DynamoDB (NoSQL), the opposite database type from Assignment 1.

---

# Assignment 1: AWS RDS Migration for Akaunting

## Architecture
Browser to EC2 Instance (Ubuntu 24.04, t3.small) to Nginx (reverse proxy, port 80) to PHP-FPM 8.2 (Unix socket) to Akaunting (Laravel app, /opt/akaunting/app) to AWS RDS MySQL (db.t3.micro), same VPC as EC2, public access disabled, inbound port 3306 restricted to EC2 Security Group only.

## RDS Configuration
Engine: MySQL (Free Tier)
Instance class: db.t3.micro
Storage: 20 GB (gp2)
Multi-AZ: No
Public access: No
VPC: Same VPC as EC2 instance
Endpoint: akaunting-db.c5e0m8i8klbn.ap-south-1.rds.amazonaws.com
Database name: akaunting
App DB user: akaunting_app

## Migration Steps

### 1. Dump existing local database
mysqldump -u akaunting_app -p --no-create-db akaunting > akaunting_backup.sql

### 2. Create RDS instance
Engine MySQL, Free tier template, same VPC as EC2, public access disabled. Security group created for RDS with inbound MySQL/Aurora (3306) restricted to the EC2 instance's security group.

### 3. Create database and app user on RDS
CREATE DATABASE akaunting;
CREATE USER 'akaunting_app'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON akaunting.* TO 'akaunting_app'@'%';
FLUSH PRIVILEGES;

### 4. Import data into RDS
mysql -h akaunting-db.c5e0m8i8klbn.ap-south-1.rds.amazonaws.com -u akaunting_app -p akaunting < akaunting_backup.sql

### 5. Update Akaunting's .env
DB_CONNECTION=mysql
DB_HOST=akaunting-db.c5e0m8i8klbn.ap-south-1.rds.amazonaws.com
DB_PORT=3306
DB_DATABASE=akaunting
DB_USERNAME=akaunting_app
DB_PASSWORD=<redacted>
DB_PREFIX=nox_

### 6. Clear Laravel caches and restart services
cd /opt/akaunting/app
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
sudo systemctl restart php8.2-fpm
sudo systemctl restart nginx

### 7. Verify RDS dependency
Confirmed the app functions correctly against RDS, then stopped the local MariaDB service. The application continued to function normally, confirming it runs fully on RDS.

## Security Configuration
RDS Public Access: Disabled
RDS Inbound Rule: MySQL/Aurora (port 3306), source restricted to the EC2 instance's Security Group ID only
No hardcoded credentials: .env file excluded from version control
EC2 Security Group: HTTP (80) open for app access, SSH (22) restricted to admin IP

## CRUD Demonstration
CRUD operations were demonstrated against the live RDS database using Laravel's Eloquent ORM (php artisan tinker), using the same application code and database connection as the deployed EC2 app.

CREATE: New Contact record created with company_id, type, name, email, currency_code, and enabled fields, then saved.

READ: Contact::withoutGlobalScopes()->where('type', 'customer')->get() used to fetch customer records.

UPDATE: Fetched the customer record by ID, updated the name field, saved.

DELETE: Called delete() on the customer record.

All operations were verified through Eloquent's return values and by querying the nox_contacts table directly on RDS.

---

# Assignment 2: DynamoDB CRUD Application

## Architecture
Browser or curl client to EC2 Instance (Ubuntu 24.04, t3.small) to Flask application (Python, port 5000) to AWS DynamoDB table "Products", accessed via an IAM role attached to the EC2 instance, no hardcoded AWS credentials.

## DynamoDB Configuration
Table name: Products
Partition key: id (String)
Capacity mode: On-demand
Region: ap-south-1

## IAM Configuration
Role name: EC2-DynamoDB-Role
Attached policy: AmazonDynamoDBFullAccess
Attached to: EC2 instance (Lab 4 instance)
Credentials are retrieved automatically via the EC2 instance metadata service through boto3. No AWS access keys are hardcoded anywhere in the application code.

## Application Setup

### 1. Install dependencies
python3 -m venv ~/dynamo-app/venv
source ~/dynamo-app/venv/bin/activate
pip install flask boto3

### 2. Application code
The Flask app (app.py) exposes REST endpoints for Create, Read, Update, and Delete operations on the Products table using boto3's DynamoDB resource interface.

### 3. Run the application
cd ~/dynamo-app
source venv/bin/activate
python3 app.py

The app runs on 0.0.0.0:5000.

## API Endpoints
POST /products - Create a new product
GET /products - List all products
GET /products/<id> - Get a single product
PUT /products/<id> - Update a product's price and stock status
DELETE /products/<id> - Delete a product

## CRUD Demonstration

### Create
curl -X POST http://localhost:5000/products -H "Content-Type: application/json" -d '{"name":"Laptop","price":55000,"in_stock":true,"tags":["electronics","office"],"details":{"brand":"Dell","warranty_years":2}}'

### Read
curl http://localhost:5000/products
curl http://localhost:5000/products/<id>

### Update
curl -X PUT http://localhost:5000/products/<id> -H "Content-Type: application/json" -d '{"price":52000,"in_stock":false}'

### Delete
curl -X DELETE http://localhost:5000/products/<id>

All operations were verified through the API responses and independently confirmed in the DynamoDB console under Explore table items.

## Datatype Requirement
Each product item stores at least 5 different DynamoDB attribute types:
String (S): name, id
Number (N): price, warranty_years
Boolean (BOOL): in_stock
List (L): tags
Map (M): details

Verified via the DynamoDB console JSON view for a created item, showing each attribute with its corresponding type.

## Security
Access to DynamoDB is granted exclusively through the EC2 instance's attached IAM role (EC2-DynamoDB-Role). No AWS access key ID or secret access key appears anywhere in the application code or configuration files.
