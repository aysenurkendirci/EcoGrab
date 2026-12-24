# 🌱 EcoGrab

> **A full-stack food waste reduction platform connecting food businesses with customers through discounted surplus food.**

EcoGrab is a full-stack platform designed to help restaurants, cafés, and food businesses reduce food waste by selling unsold or near-expiry products at discounted prices.

The platform combines an **ASP.NET Core / .NET 9 backend**, **SQL Server**, and a **Flutter mobile application** to provide an end-to-end experience for customers and sellers.

---

## 🎥 Demo

The following video demonstrates the overall EcoGrab application, including the main customer and seller workflows.

https://github.com/user-attachments/assets/1bf80b75-97cb-4a51-87c7-4d701ef34d50

---

## 📱 Application Preview

Selected screens from the EcoGrab mobile application:

<p align="center">
  <img src="https://github.com/user-attachments/assets/8a389d95-1205-44af-b40e-a595971e98ca" width="160" />
  <img src="https://github.com/user-attachments/assets/c7df4d4f-960f-471c-afbd-e8ac8a0f278b" width="160" />
  <img src="https://github.com/user-attachments/assets/75df6b35-500f-43ae-b88d-9bca7036e909" width="160" />
  <img src="https://github.com/user-attachments/assets/2c217ac8-2102-402e-ae4c-7050d7a93fb2" width="160" />
  <img src="https://github.com/user-attachments/assets/992630aa-120c-457c-925b-43fd2507cdcb" width="160" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b740acef-db83-4742-a32c-360f8a461b7e" width="160" />
  <img src="https://github.com/user-attachments/assets/e8c3d710-8f4d-4ba7-a1e2-e9f80f652802" width="160" />
  <img src="https://github.com/user-attachments/assets/caeebcde-98f0-4e96-9f01-f5434a9808e2" width="160" />
  <img src="https://github.com/user-attachments/assets/56ac25c5-294f-438f-ad96-63e4d434b079" width="160" />
  <img src="https://github.com/user-attachments/assets/f0f655b9-16b0-473a-aae3-1ca2dcfe3488" width="160" />
</p>
> The screenshots showcase selected parts of the application. The complete workflow can be explored through the demo video above.
---

## 🎯 Overview

Food businesses often have surplus products that cannot be sold before they expire or reach the end of their sales period. This creates both **food waste and revenue loss**.

EcoGrab addresses this problem by creating a digital marketplace where businesses can offer surplus food at discounted prices while customers can discover and purchase it before it becomes waste.

### Main User Roles

| Role | Capabilities |
|------|--------------|
| 👤 **Customer** | Discover restaurants, browse products, place orders and track reservations |
| 🏪 **Seller** | Manage products, stock, pricing, expiry dates and incoming orders |
| 🛠️ **Admin** | Monitor platform activity and manage operational processes |

---

## 👥 Team Project

EcoGrab was developed as a **team-based full-stack project**, involving both backend and mobile development.

The development process required collaboration across API design, business logic, database operations, mobile interfaces, and communication between the backend and Flutter application.

---

## 👩‍💻 My Contribution

I contributed to both the **backend and mobile application**, working across different parts of the system and helping connect the two layers into a functional end-to-end workflow.

### Backend

- Developed and structured RESTful API endpoints
- Implemented service-layer business logic
- Worked with ASP.NET Core and .NET 9
- Worked with Entity Framework Core and SQL Server
- Contributed to authentication and authorization flows
- Implemented customer and seller-related backend operations
- Worked with product, order, reservation, and user workflows
- Contributed to validation and API response structures
- Worked with background and time-based business operations

### Mobile

- Contributed to Flutter/Dart application development
- Implemented and structured reusable UI components and screen layouts
- Integrated mobile screens with backend API endpoints
- Worked with authentication and API-based data flows
- Contributed to customer and seller workflows
- Worked with location-based features and application navigation
- Connected UI components with backend data and business operations

### Backend–Mobile Integration

A key part of my contribution was working across both layers to ensure that the mobile application and backend services worked together correctly.

```text
Flutter UI
    ↓
API Request / Response
    ↓
ASP.NET Core Endpoint
    ↓
Business Logic
    ↓
Database
    ↓
API Response
    ↓
Flutter UI
```

This provided practical experience in designing features from both the **API and client perspective**, rather than working on an isolated layer.

---

## ✨ Key Features

### Customer

- Registration and login
- Nearby restaurant discovery
- Discounted product browsing
- Product and restaurant details
- Category, price and distance filtering
- Map-based discovery
- Reservations and orders
- Order tracking
- Notifications
- Profile management
- Chatbot experience

### Seller

- Seller dashboard
- Product creation and management
- Product image upload
- Stock and price management
- Expiry date management
- Incoming order management
- Order approval
- Restaurant profile management

### Backend

- JWT authentication
- Refresh token management
- Role-based authorization
- RESTful APIs
- Entity Framework Core
- SQL Server integration
- Global exception handling
- Background services
- Product expiry management
- Reservation maintenance
- Swagger / OpenAPI

---

## 🏗️ Architecture

EcoGrab follows a layered backend architecture that separates the API, business logic, data access, and domain layers.

```text
┌──────────────────────────┐
│     Flutter Mobile       │
│       Application        │
└────────────┬─────────────┘
             │ REST API
             ▼
┌──────────────────────────┐
│      FoodWaste.API       │
│ Controllers / Middleware │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│    FoodWaste.Business    │
│     Services / Logic     │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│      FoodWaste.Data      │
│    EF Core / DbContext   │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│     SQL Server / Azure   │
└──────────────────────────┘
```

### Backend Projects

```text
backend/
├── FoodWaste.API/
├── FoodWaste.Business/
├── FoodWaste.Entities/
├── FoodWaste.Data/
├── FoodWaste.Tests/
└── database/
```

### Main Services

| Service | Responsibility |
|---------|----------------|
| `AuthService` | Authentication and token management |
| `CustomerService` | Customer operations, products and orders |
| `SellerService` | Product and seller operations |
| `AdminService` | Administrative operations |
| `NotificationService` | Notifications |
| `ProductStatusService` | Product lifecycle and expiry |
| `ReservationMaintenanceService` | Reservation maintenance |

---

## 📱 Mobile Application

The mobile application is developed with **Flutter and Dart** and communicates with the backend through REST APIs.

### Customer Flow

```text
Login / Register
       ↓
Discover Restaurants & Products
       ↓
Product / Restaurant Details
       ↓
Reservation / Order
       ↓
Order Tracking
```

### Seller Flow

```text
Seller Login
      ↓
Seller Dashboard
      ↓
Product Management
      ↓
Stock & Expiry Management
      ↓
Order Approval
```

---

## 🧩 Domain Model

The main business entities include:

```text
User
 ├── Customer
 ├── Seller
 └── Admin

Restaurant
 └── Product
      └── ProductImage

Order
 └── OrderItem

User
 ├── Notification
 └── RefreshToken
```

Core entities:

- `User`
- `Restaurant`
- `Product`
- `ProductImage`
- `Order`
- `OrderItem`
- `Notification`
- `RefreshToken`

---

## 🔐 Security

The backend provides:

- JWT access tokens
- Refresh tokens
- Role-based authorization
- Protected API endpoints
- Token validation
- CORS configuration
- Global exception handling
- Request validation

---

## 🛠️ Tech Stack

### Backend

- C#
- .NET 9
- ASP.NET Core
- Entity Framework Core
- REST API
- Swagger / OpenAPI
- JWT Authentication

### Database

- SQL Server
- Azure SQL compatible architecture

### Mobile

- Flutter
- Dart
- HTTP
- Google Maps
- Geolocator
- Geocoding
- Shared Preferences
- Image Picker
- Lottie

---

## 📂 Project Structure

```text
food_waste_platform/
│
├── README.md
├── food_waste_platform.sln
│
├── backend/
│   ├── FoodWaste.API/
│   ├── FoodWaste.Business/
│   ├── FoodWaste.Entities/
│   ├── FoodWaste.Data/
│   ├── FoodWaste.Tests/
│   └── database/
│
├── docs/
│   ├── screenshots/
│   ├── demo.mp4
│   └── foodwaste-er-diagram.mmd
│
├── mobile/
│   └── food_waste_app/
│       ├── lib/
│       ├── test/
│       ├── assets/
│       └── pubspec.yaml
│
└── .gitignore
```

---

## 🚀 Getting Started

### Requirements

- .NET 9 SDK
- SQL Server or Azure SQL
- Flutter SDK
- Android Studio / Xcode
- Android or iOS emulator or physical device

### Backend

```bash
git clone <repository-url>
cd food_waste_platform

dotnet restore

cd backend/FoodWaste.API
dotnet build
dotnet run
```

> Set the values in [Configuration](#configuration) before `dotnet run`.

Swagger:

```text
https://localhost:5001/swagger
```

> The port may vary depending on the local environment.

### Configuration

Secrets are not stored in the repository: the connection string, `Jwt:SecretKey` and `GeminiConfig:ApiKey` are empty in `appsettings.json`. For local development, set them with .NET user secrets in `backend/FoodWaste.API`:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=your-server;Database=FoodWasteDb;User Id=your-user;Password=your-password;"
dotnet user-secrets set "Jwt:SecretKey" "<at-least-32-random-characters>"
dotnet user-secrets set "GeminiConfig:ApiKey" "<your-gemini-api-key>"
```

User secrets are only read in the `Development` environment. On a server, use environment variables instead: `ConnectionStrings__DefaultConnection`, `Jwt__SecretKey` and `GeminiConfig__ApiKey`.

The API does not start without `Jwt:SecretKey`. Without `GeminiConfig:ApiKey` it runs, but the chatbot cannot answer.

### Database

The connection string is set in [Configuration](#configuration). The scripts in `backend/database` read the server and password from the `ECOGRAB_DB_SERVER` (host name only, e.g. `your-server.database.windows.net`) and `ECOGRAB_DB_PASSWORD` environment variables.

> Never commit production credentials or sensitive connection strings.

### Flutter

The map needs a Google Maps API key. Put it in `mobile/food_waste_app/android/local.properties`, which is git-ignored:

```properties
MAPS_API_KEY=<your-maps-api-key>
```

```bash
cd mobile/food_waste_app
flutter pub get
flutter run
```

> Restrict the key in Google Cloud Console to the Android app (package name and SHA-1 certificate fingerprint).

---

## 🔌 API

Example endpoints:

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### Customer

```text
GET /api/customer/products
GET /api/customer/restaurants
```

### Seller

```text
GET /api/seller/products
```

### System

```text
GET /
GET /health
GET /swagger
```

---

## 🧠 What I Learned

Working across both backend and mobile development provided practical experience in building and integrating a complete application rather than working on a single isolated layer.

Through this project, I strengthened my experience with:

- ASP.NET Core and REST API development
- Layered backend architecture
- Entity Framework Core and relational data
- JWT authentication and authorization
- Flutter and Dart
- API integration between mobile and backend
- Reusable UI components and application flows
- Connecting frontend interactions with backend business logic
- Real-world order, reservation, stock, and expiry workflows
- Collaboration in a multi-layer software project

---

## 🌱 Project Impact

EcoGrab aims to create value for both businesses and customers by:

- Reducing food waste
- Helping businesses recover revenue from surplus products
- Providing customers with affordable food options
- Improving visibility of expiring inventory
- Supporting a more sustainable local food ecosystem

---

