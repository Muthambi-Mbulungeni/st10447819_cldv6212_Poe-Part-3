# ABC Retailers - Cloud-Based E-Commerce Platform

A comprehensive ASP.NET Core MVC web application with role-based authentication, shopping cart functionality, and Azure cloud integration.

## 🚀 Technologies Used

- **Backend**: ASP.NET Core 8.0 (MVC)
- **Frontend**: Razor Views, Bootstrap 5, Font Awesome
- **Authentication**: Cookie-based with role management (Admin/Customer)
- **Database**: Azure SQL Database
- **Cloud Storage**: Azure Storage (Tables, Blobs, Queues, Files)
- **Serverless**: Azure Functions (HTTP, Blob, Queue triggers)

## ☁️ Azure Services Integrated

| Service | Purpose |
|---------|---------|
| **Azure SQL Database** | User accounts, authentication, shopping cart, orders |
| **Azure Table Storage** | Products, legacy customer data, legacy orders |
| **Azure Blob Storage** | Product images, payment proofs (private access) |
| **Azure Queue Storage** | Order notifications, stock updates |
| **Azure Files** | Contract storage |
| **Azure Functions** | Serverless backend processing |
| **Azure App Service** | Web application hosting |

## 📋 Prerequisites

- .NET 8.0 SDK or later
- Visual Studio 2022 / VS Code / Visual Studio Community
- Azure Account with active subscription
- Azure Storage Account
- Azure SQL Database
- Azure Function App

## ⚙️ Configuration

### 1. Update `appsettings.json`

```json
{
  "ConnectionStrings": {
    "AzureStorage": "YOUR_AZURE_STORAGE_CONNECTION_STRING",
    "AzureSqlDatabase": "YOUR_AZURE_SQL_CONNECTION_STRING"
  }
}
```

### 2. Update Function App Settings (`ABCRetailers.Functions/local.settings.json`)

```json
{
  "Values": {
    "STORAGE_CONNECTION": "YOUR_AZURE_STORAGE_CONNECTION_STRING"
  }
}
```

### 3. Setup Azure SQL Database

Run the SQL script `FIXED_DATABASE_SCRIPT.sql` in Azure SQL Query Editor to create tables and seed demo data.

### 4. Configure Azure SQL Firewall

Add your IP address to Azure SQL Database firewall rules:
- Local development: Add your public IP
- Azure deployment: Enable "Allow Azure services and resources to access this server"

## 🏃 How to Run

### Run Web Application

```bash
cd /path/to/project
dotnet restore
dotnet run --project ABCRetailers.csproj
```

Navigate to: `https://localhost:7169` or `http://localhost:5073`

### Run Azure Functions (Optional - for local testing)

```bash
cd ABCRetailers.Functions
func start
```

## 👥 Demo Accounts

### Admin Accounts
- **Username**: `admin` | **Password**: `Admin123!`
- **Username**: `admin2` | **Password**: `Admin123!`

### Customer Accounts
- **Username**: `john.doe` | **Password**: `Customer123!`
- **Username**: `jane.smith` | **Password**: `Customer123!`
- **Username**: `bob.wilson` | **Password**: `Customer123!`

## ✨ Key Features

### Customer Portal
- ✅ User registration and login
- ✅ Browse products with images and details
- ✅ Add products to shopping cart
- ✅ Adjust cart quantities
- ✅ Checkout and place orders
- ✅ View personal order history
- ✅ Update profile information

### Admin Dashboard
- ✅ Comprehensive statistics (customers, products, orders)
- ✅ Full CRUD operations for products
- ✅ Product image upload to Azure Blob Storage
- ✅ View and manage all customers
- ✅ View and process all orders
- ✅ Change order status (Pending → Processing → Shipped → Delivered)
- ✅ Upload contracts to Azure Files
- ✅ Upload payment proofs to Azure Blob Storage

### Security Features
- ✅ Role-based access control (Admin/Customer)
- ✅ SHA256 password hashing
- ✅ Secure cookie authentication
- ✅ Private blob storage access
- ✅ Anti-forgery token protection

## 📂 Project Structure

```
ABCRetailers/
├── Controllers/          # MVC Controllers
├── Models/              # Data models
├── Services/            # Business logic (Azure Storage, SQL Database)
├── Views/               # Razor views
├── wwwroot/             # Static files (CSS, JS, images)
├── appsettings.json     # Configuration
├── Program.cs           # Application entry point
└── ABCRetailers.Functions/
    └── Functions/       # Azure Functions
```

## 🔗 Deployment

### Deploy to Azure App Service

1. Publish from Visual Studio:
   - Right-click project → Publish
   - Select Azure App Service
   - Follow wizard

2. Configure App Service connection strings in Azure Portal

### Deploy Azure Functions

1. Publish from Visual Studio or Azure Functions Core Tools
2. Configure Application Settings in Azure Portal

## 📸 POE Screenshots

Use `SCREENSHOT_QUERIES.sql` and `POE_SCREENSHOT_GUIDE.md` for generating required POE documentation screenshots.

## 📝 Database Schema

### SQL Database Tables
- **Users** - User accounts and authentication
- **Cart** - Shopping cart items
- **Orders** - Order history and details

### Azure Table Storage Entities
- **Products** - Product catalog
- **Customers** (Legacy) - Historical customer data
- **Orders** (Legacy) - Historical order data

## 🛠️ Troubleshooting

### Login Issues
- Ensure Azure SQL firewall allows your IP
- Verify connection string is correct
- Check cookies are enabled in browser

### Blob Upload Errors
- Confirm storage account connection string
- Verify blob containers exist
- Check storage account has private access configured

### Function App Not Working
- Verify `STORAGE_CONNECTION` in Function App settings
- Check Function App logs in Azure Portal
- Ensure storage queues/tables exist

## 📄 License

This project is for educational purposes (CLDV6212 POE Part 3).

## 👨‍💻 Student Information

- **Student Number**: ST10447819
- **Module**: CLDV6212 - Cloud Development
- **Assignment**: POE Part 3
