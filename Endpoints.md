# API Documentation

This document provides the details of API endpoints available for managing users, companies, and projects through `usermanager`, `companymanager`, and `projectmanager` services. Each section contains information on how to perform `POST`, `PUT`, `DELETE`, and `GET` requests for users, companies, and projects.

## 1. User Management

### 1.1 Create User

**Endpoint**: `POST /usermanager/api/users/`  
Creates a new user.

**Request Example**:
```bash
curl -X POST '127.0.0.1:8000/usermanager/api/users/' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "username": "vga",
    "password": "vga",
    "email": "example@gmail.com"
  }'
```

### 1.2 Update User

**Endpoint**: `PUT /usermanager/api/users/`  
Updates an existing user's details.

**Request Example**:
```bash
curl -X PUT '127.0.0.1:8000/usermanager/api/users/' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "username": "vga",
    "password": "tutu",
    "email": "example@gmail.com"
  }'
```

### 1.3 Delete User

**Endpoint**: `DELETE /usermanager/api/users/`  
Deletes a user account.

**Request Example**:
```bash
curl -X DELETE '127.0.0.1:8000/usermanager/api/users/' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "username": "vga",
    "password": "vga",
    "email": "example@gmail.comm"
  }'
```

## 2. Company Management

### 2.1 Create Company

**Endpoint**: `POST /companymanager/api/companies`  
Creates a new company.

**Request Example**:
```bash
curl -X POST '127.0.0.1:8000/companymanager/api/companies' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "companyName": "companyName"
  }'
```

### 2.2 Add Employee to Company

**Endpoint**: `POST /companymanager/api/companies/employees?companyId=<companyUUID>&userId=<userUUID>`  
Adds an employee to a company.

**Request Example**:
```bash
curl -X POST '127.0.0.1:8000/companymanager/api/companies/employees?companyId=<companyUUID>&userId=<userUUID>' \
  --header 'Accept: */*'
```

### 2.3 Get Companies by User

**Endpoint**: `GET /companymanager/api/companies?userId=<uuid>`  
Fetches a list of companies associated with a user.

**Request Example**:
```bash
curl -X GET '127.0.0.1:8000/companymanager/api/companies?userId=<userUUID>'
```

### 2.4 Update Company

**Endpoint**: `PUT /companymanager/api/companies`  
Updates company details.

**Request Example**:
```bash
curl -X PUT '127.0.0.1:8000/companymanager/api/companies' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "companyName": "companyName"
  }'
```

### 2.5 Remove Employee from Company

**Endpoint**: `DELETE /companymanager/api/companies/employees?companyId=<companyUUID>&userId=<userUUID>`  
Removes an employee from a company.

**Request Example**:
```bash
curl -X DELETE '127.0.0.1:8000/companymanager/api/companies/employees?companyId=<companyUUID>'
```

### 2.6 Delete Company

**Endpoint**: `DELETE /companymanager/api/companies?companyId=<companyUUID>`  
Deletes a company.

**Request Example**:
```bash
curl -X DELETE '127.0.0.1:8000/companymanager/api/companies?companyId=<companyUUID>'
```

## 3. Project Management

### 3.1 Create Project

**Endpoint**: `POST /projectmanager/api/projects`  
Creates a new project.

**Request Example**:
```bash
curl -X POST '127.0.0.1:8000/projectmanager/api/projects' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "name": "name",
    "company_id": <companyUUID>,
    "summary": "summary"
  }'
```

### 3.2 Get Projects by Company

**Endpoint**: `GET /projectmanager/api/projects?companyId=<companyUUID>`  
Fetches a list of projects associated with a company.

**Request Example**:
```bash
curl -X GET '127.0.0.1:8000/projectmanager/api/projects?companyId=<companyUUID>'
```

### 3.3 Update Project

**Endpoint**: `PUT /projectmanager/api/projects`  
Updates project details.

**Request Example**:
```bash
curl -X PUT '127.0.0.1:8000/projectmanager/api/projects' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "name": "name",
    "company_id": <companyUUID>,
    "summary": "summary"
  }'
```

### 3.4 Delete Project

**Endpoint**: `DELETE /projectmanager/api/projects?projectId=<uuid>`  
Deletes a project.

**Request Example**:
```bash
curl -X DELETE '127.0.0.1:8000/projectmanager/api/projects?projectId=<projectUUID>'
```

### 3.5 Get Project Boards

**Endpoint**: `GET /projectmanager/api/projects/boards?projectId=<projectUUID>`  
Fetches boards associated with a project.

**Request Example**:
```bash
curl -X GET '127.0.0.1:8000/projectmanager/api/projects/boards?projectId=<projectUUID>'
```

### 3.6 Create Project Board

**Endpoint**: `POST /projectmanager/api/projects/boards`  
Creates a new board for a project.

**Request Example**:
```bash
curl -X POST '127.0.0.1:8000/projectmanager/api/projects/boards' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "name": "name",
    "type": "type",
    "project_id": <projectUUID>
  }'
```

### 3.7 Update Project Board

**Endpoint**: `PUT /projectmanager/api/projects/boards`  
Updates a project board.

**Request Example**:
```bash
curl -X PUT '127.0.0.1:8000/projectmanager/api/projects/boards' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "name": "name",
    "type": "type",
    "project_id": <projectUUID>
  }'
```

### 3.8 Delete Project Board

**Endpoint**: `DELETE /projectmanager/api/projects/boards?boardId=<boardUUID>`  
Deletes a board from a project.

**Request Example**:
```bash
curl -X DELETE '127.0.0.1:8000/projectmanager/api/projects/boards?boardId=<boardUUID>'
```