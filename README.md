# Fyda Health 🏥

**A healthcare management system backend built with ASP.NET Core and C#.**

Fyda Health is a backend application designed to support healthcare management workflows through a structured, modular, and maintainable API architecture. The project focuses on organizing healthcare-related functionality into independent modules while providing a foundation for secure and scalable application development.

## 🚀 Tech Stack

- **Backend:** ASP.NET Core Web API
- **Language:** C#
- **Framework:** .NET 10
- **Authentication:** JWT Bearer Authentication
- **Validation:** FluentValidation
- **API Documentation:** Swagger / OpenAPI
- **Architecture:** Modular backend structure
- **Testing:** Dedicated test project

## 📁 Project Structure

```text
Fyda-Health/
│
├── Common/
├── Configuration/
├── Docs/
├── Modules/
├── Properties/
├── Shared/
├── Tests/
│
├── Program.cs
├── FydaHealth.Api.csproj
├── appsettings.json
├── appsettings.Development.json
└── .gitignore
```

### Architecture Overview

- **Common:** Shared application functionality and reusable components.
- **Configuration:** Application configuration and dependency setup.
- **Docs:** Project documentation and technical references.
- **Modules:** Organized healthcare-related application modules.
- **Shared:** Common resources shared across different modules.
- **Tests:** Dedicated project for application testing.

## ⚙️ Getting Started

### Prerequisites

Make sure you have installed:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Visual Studio Code](https://code.visualstudio.com/) or Visual Studio
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Amanual-ew/Fayda_health.git
```

### 2. Navigate to the Project

```bash
cd Fayda_health
```

### 3. Restore Dependencies

```bash
dotnet restore
```

### 4. Configure Application Settings

Review `appsettings.json` and `appsettings.Development.json`.

Configure the required environment variables, connection strings, and authentication settings according to your local environment.

Do not commit production secrets or credentials.

### 5. Run the Application

```bash
dotnet run
```

### 6. API Documentation

When Swagger is enabled in the running environment, access the Swagger UI using the application URL:

```text
https://localhost:<port>/swagger
```

## 🧪 Testing

Run the test suite using:

```bash
dotnet test
```

## 🔐 Security

- JWT Bearer authentication support.
- Configuration-based application settings.
- Avoid storing sensitive credentials in source control.

## 🤝 Collaboration

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

## 👨‍💻 Author

**Amanual Ewunetu colaborate with Others Group Member**

- GitHub: [@Amanual-ew](https://github.com/Amanual-ew)
- LinkedIn: [Amanual Ewunetu](https://www.linkedin.com/in/amanual-ewunetu-0b0676285/)

---

⭐ If you find this project interesting, consider giving the repository a star.

**Built with C#, ASP.NET Core, and .NET 10.**