# File Manager Backend API

## Overview
Backend API for file operations using:
- Node.js (Express)
- MySQL
- Multer (file handling)
- Swagger (API documentation)

---

## Features
- Upload file
- List files
- Download file
- Delete file
- Swagger UI for API testing

---

## Setup

### 1. Install dependencies
npm install

### 2. Configure environment
Update `.env`

PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=filedb

---

### 3. Setup MySQL

CREATE DATABASE filedb;

USE filedb;

CREATE TABLE files (
    id INT AUTO_INCREMENT PRIMARY KEY,
    filename VARCHAR(255),
    filepath VARCHAR(255),
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

---

### 4. Run Server

npm start

Server runs on:
http://localhost:5000

Swagger UI:
http://localhost:5000/api-docs

---

## API Endpoints

### Upload File
POST /api/upload

Form Data:
file = <file>

---

### List Files
GET /api/files

---

### Download File
GET /api/download/{id}

---

### Delete File
DELETE /api/delete/{id}

---

## Testing

### Upload
curl -X POST http://localhost:5000/api/upload -F "file=@test.txt"

### List
curl http://localhost:5000/api/files

### Delete
curl -X DELETE http://localhost:5000/api/delete/1

---

## Notes

- Files stored in /uploads
- Metadata stored in MySQL
- Swagger UI available for easy testing
- Can be extended with authentication and cloud storage