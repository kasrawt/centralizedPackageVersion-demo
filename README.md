# 🧩 One Place for All Your NuGet Versions

This is a demo project showcasing how to use **Central Package Management (CPM)** in .NET to simplify and centralize NuGet package versioning across multiple projects.

## 📘 Overview

In traditional .NET projects, each `.csproj` file defines its own package versions, which can quickly lead to inconsistencies and version conflicts.

**Central Package Management (CPM)**, introduced in **.NET 6 SDK**, solves this by letting you define all package versions in a single file called `Directory.Packages.props`.
Each project then references packages by name only, without including version numbers.

## ⚙️ How It Works

- `Directory.Packages.props` sits at the root of the solution and defines all package versions.
- Projects reference packages normally, but omit version numbers.
- The .NET build system automatically uses the versions defined in the central file.

This approach keeps all projects consistent, reduces duplication, and makes dependency updates much easier.

## ✅ Benefits

- Centralized version control for all NuGet packages
- Cleaner project files
- Simplified upgrades
- Consistent builds across the entire solution

## 🧰 Requirements

- .NET 6 SDK or later

## 🚀 Getting Started

1. Clone the repository
2. Open the solution in Visual Studio or VS Code
3. Run `dotnet restore` and then `dotnet build`

## 📄 License

This project is provided for educational and demonstration purposes.
