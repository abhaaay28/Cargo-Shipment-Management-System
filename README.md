
# Cargo Shipment Management System

## 1. Project Overview

The Cargo Shipment Management System is a web-based application developed to manage cargo shipments efficiently.

The application allows users to create, view, update, delete, search, and track shipment records using an AWB (Air Waybill) number.

## 2. Technologies Used

**Backend**
- ASP.NET Core Web API
- C#
- ADO.NET

**Database**
- Microsoft SQL Server
- SQL Server Stored Procedures

**Frontend**
- HTML5
- CSS3
- Bootstrap 5
- JavaScript

**API Testing**
- Postman
- Swagger UI

**Development Environment**
- Visual Studio 2022
- SQL Server Management Studio (SSMS)

## 3. Features

- Add new shipments.
- View all shipment records.
- View shipment details by ID.
- Update existing shipment details.
- Delete shipment records.
- Search shipments using AWB number.
- Dashboard showing total shipments.
- Dashboard showing Booked, In Transit, and Delivered counts.
- Form validation and error handling.
- Duplicate AWB number prevention.
- Weight validation.

## 4. Database Structure

**Database Name:** CargoShipmentDB

**Table Name:** Shipments

| Column | Data Type |
|---|---|
| ShipmentId | INT (Primary Key, Identity) |
| AWBNumber | VARCHAR(50) |
| CustomerName | VARCHAR(100) |
| Origin | VARCHAR(100) |
| Destination | VARCHAR(100) |
| ShipmentDate | DATE |
| Weight | DECIMAL(10,2) |
| Status | VARCHAR(30) |

### Stored Procedures

1. sp_InsertShipment
2. sp_GetAllShipments
3. sp_GetShipmentById
4. sp_UpdateShipment
5. sp_DeleteShipment
6. sp_SearchShipmentByAWB

## 5. API Endpoints

Base URL: `/api/Shipments`

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/Shipments | Add shipment |
| GET | /api/Shipments | Get all shipments |
| GET | /api/Shipments/{id} | Get shipment by ID |
| PUT | /api/Shipments/{id} | Update shipment |
| DELETE | /api/Shipments/{id} | Delete shipment |
| GET | /api/Shipments/search/{awbNumber} | Search by AWB |

## 6. Project Setup

### Prerequisites

- Visual Studio 2022
- .NET 8 SDK
- SQL Server
- SQL Server Management Studio
- Postman

### Step 1: Create Database

1. Open SQL Server Management Studio.
2. Connect to your SQL Server instance.
3. Execute `01_Database_and_Table.sql`.
4. Execute `02_Stored_Procedures.sql`.

### Step 2: Configure Connection String

Open `appsettings.json` inside the API project.

Update the connection string according to your SQL Server instance:

`Server=YOUR_SERVER_NAME;Database=CargoShipmentDB;Trusted_Connection=True;TrustServerCertificate=True;`

### Step 3: Run the Application

1. Open `CargoShipmentManagement.sln` in Visual Studio.
2. Set `CargoShipmentManagement.API` as the startup project.
3. Build the solution.
4. Press F5 to run the application.
5. Open the application root URL to access the shipment dashboard.
6. Add `/swagger` to the URL to access Swagger UI.

### Step 4: Test APIs

Import the exported Postman collection into Postman and test the available API endpoints.

## 7. Shipment Status

The application supports three shipment statuses:

- Booked
- In Transit
- Delivered

## 8. Validation and Error Handling

- AWB number is mandatory and must be unique.
- Customer name, origin, and destination are required.
- Shipment weight must be greater than zero.
- Shipment status must be valid.
- Missing shipment records return appropriate not-found responses.
- Duplicate AWB numbers are rejected.

## 9. Project Objective

The objective of this project is to demonstrate practical implementation of ASP.NET Core Web API, C#, SQL Server, Stored Procedures, frontend development, REST API integration, and CRUD operations.

---

**Project:** Cargo Shipment Management System  
**Framework:** ASP.NET Core 8  
**Database:** SQL Server
