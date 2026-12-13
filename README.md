# ProjectTracker

A REST API for user-owned projects and tasks, built with **ASP.NET Core 10**, **Entity Framework Core**, **SQL Server** and JWT authentication. The repository also contains xUnit tests and a Postman collection.

## What it does

- Register and sign in users with JWT-based authentication.
- Create and manage projects belonging to the signed-in user.
- Create and update tasks within owned projects.
- Persist data through EF Core and SQL Server.
- Test project/task service behavior using EF Core InMemory.

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- SQL Server or SQL Server Express for running the API locally
- Optional: the `dotnet-ef` CLI tool for database migrations

## Local setup

1. Clone the repository and open a terminal at its root.
2. Configure your own connection string and a **long, unique JWT signing key** using environment variables or .NET user secrets. Do not commit development or production credentials.
3. Restore the solution and apply the included EF Core migrations to your local SQL Server.
4. Start the API.

For example (PowerShell, replace values locally):

```powershell
$env:ConnectionStrings__DefaultConnection = "Server=localhost\SQLEXPRESS;Database=ProjectTrackerDb;Trusted_Connection=True;TrustServerCertificate=True;"
$env:Jwt__Key = "<replace-with-a-strong-random-secret>"
dotnet restore ProjectTracker.slnx
dotnet tool install --global dotnet-ef
dotnet ef database update --project ProjectTracker.Api --startup-project ProjectTracker.Api
dotnet run --project ProjectTracker.Api
```

The default `appsettings.json` contains local development placeholders only. Use a secure configuration provider for deployed secrets. Set the issuer and audience through `Jwt__Issuer` and `Jwt__Audience` if your environment requires different values.

## Build and test

```bash
dotnet restore ProjectTracker.slnx
dotnet build ProjectTracker.slnx -c Release --no-restore
dotnet test ProjectTracker.slnx -c Release --no-build
```

The GitHub Actions workflow runs these steps on .NET 10 and checks that no generated build/test files are tracked. The xUnit tests use **EF Core InMemory** and do not require SQL Server. Database migrations and live API integration are not covered by these unit tests.

## Project layout

```text
ProjectTracker.Api/
  Controllers/       HTTP endpoints
  Data/              EF Core DbContext
  Dtos/              Request/response contracts
  Migrations/        Versioned EF Core schema
  Models/            User, project and task models
  Services/          Project, task and authentication services
ProjectTracker.Tests/
  ProjectAndTaskTests.cs
ProjectTracker.slnx
ProjectTracker.postman_collection.json
```

## Repository hygiene

`bin/`, `obj/`, test results, and IDE caches are generated locally and are ignored. The repository originally tracked 381 such files; they were removed from the current Git tree without removing source, migrations, tests or the Postman collection. Run `dotnet restore` and `dotnet build` to recreate them.

**Note:** the historical Git objects still contain old build artifacts. This cleanup does not rewrite history or change anyone's existing local build output.
