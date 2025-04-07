# 🧠 Atlas: The Public Think Tank  

A social media platform connecting solution-driven thinkers with keen problem observers.

---

## 🚀 Project Vision  

A website where users can:
- Share **solutions to problems** or **highlight issues** needing solutions  
- Vote on content to determine its importance  

---

## 🎯 Success Criteria  

- A **working application** with **active users**  

---

## 🙋‍♂️ User Stories  

_As a {stakeholder/role}, I want to {perform some action} so that I {receive a benefit}_  

### As a User:
- I want to **create an account**  
- I want to **browse content anonymously**  
- I want to **create, edit, delete, and manage content** (drafts & published posts)  
- I want to **see votes and contributions on my content**  
- I want to **browse and explore other users' content**  
- I want to **save content for later**  

---

## 🧩 Additional Features  

- **Content Sorting** options for better discoverability  
- (Planned) **Use Case Diagram** to illustrate system interactions  

---

## ⚙️ Tech Stack & Requirements  

- **Framework**: ASP.NET Core MVC  
- **Target**: .NET 9 
- **Database**:  
  - **Production**: SQL Server on Microsoft Azure  
  - **Local Dev**: SQL Server LocalDB **required**  
- **Cross-platform**: Runs on Windows, macOS, and Linux  
- **Host**: Microsoft Azure (Linux)  

---

## 🛠️ Local Development Setup  

### 🔗 Prerequisites  
- [.NET SDK 9+](https://dotnet.microsoft.com/download)  
- Git  
- SQL Server LocalDB

### 🧪 Setup Steps  
```bash
git clone https://github.com/williamowen65/atlas-the-public-think-tank.git
cd atlas-the-public-think-tank
dotnet restore
```

### 🔧 Running the App  
```bash
dotnet run
```

> Configure your environment variables or use `appsettings.Development.json` as needed.


## 🔁 CI/CD Pipeline

> 🛑 **Note:** The CI/CD pipeline **does not deploy** the app.  
> 🎯 **Production deployment is a manual process** by design.

### ⚒️ CI/CD Tool  
- **GitHub Actions** 

### 🔁 What Triggers CI/CD  
- A push to any branch

### 🚚 What It Does  
- Restores and builds the .NET app  
- Runs tests (if available)  

### 🔐 Secrets & Tokens  
Stored in **GitHub Repository Secrets**, such as:
- `AZURE_WEBAPP_PUBLISH_PROFILE`
- `DOTNET_ENVIRONMENT`

---

### 📝 Manual Deployment Steps

> ⚠️ **Note:** These steps can **only** be performed from **approved IP addresses**.

To manually deploy updates to the site and synchronize the database schema:

---

#### 🚀 Deploy the Website

1. Ensure the Azure App Service has the correct **deployment profile**.
2. Connect the Azure App Service to your **GitHub repository**.
3. Use **Visual Studio** or the **.NET CLI** to publish the latest version of the app.

---

#### 🛠️ Update the Database

1. Connect directly to the **production database** using **SQL Server Management Studio (SSMS)**.
2. In the NuGet Package Manager Console, run:
   ```powershell
   Script-Migration -Idempotent
   ```
3. Run the generated script against the **production database** to apply the schema changes.


---

## 🧪 Testing (WIP)  

> Coming soon: Setup for automated tests with xUnit and code coverage.

---

## 🧯 Troubleshooting (Early Notes)  

| Problem | Solution |
|--------|----------|
| SQL Server not installed locally | Use in-memory DB or SQLite for local dev |
| GoDaddy hosting fails | Use Azure App Service or another .NET-friendly host |

---

## 📚 Related Docs  

- [ASP.NET Core Docs](https://learn.microsoft.com/en-us/aspnet/core/)
- [GitHub Actions Docs](https://docs.github.com/en/actions)

