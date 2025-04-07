Great! Thanks for sharing your current wiki page. It already has a solid foundation. I’ll now **merge** it with the setup and CI/CD documentation we talked about earlier, giving you a cleaner, more contributor-friendly wiki entry.

Here's a suggested combined and organized version (using GitHub Wiki-style Markdown):

---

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
- **Target**: .NET `<Version>` (replace with actual version)  
- **Database**:  
  - **Production**: SQL Server on Microsoft Azure  
  - **Local Dev**: SQL Server **not required** (use in-memory or SQLite)  
- **Cross-platform**: Runs on Windows, macOS, and Linux  
- **Host**: Microsoft Azure (Linux)  
  - Note: Hosts like **GoDaddy** require expensive dedicated servers for .NET  

---

## 🛠️ Local Development Setup  

### 🔗 Prerequisites  
- [.NET SDK](https://dotnet.microsoft.com/download)  
- Git  
- (Optional) SQL Server LocalDB or SQLite  

### 🧪 Setup Steps  
```bash
git clone https://github.com/<your-org>/atlas-thinktank.git
cd atlas-thinktank
dotnet restore
```

### 🔧 Running the App  
```bash
dotnet run
```

> Configure your environment variables or use `appsettings.Development.json` as needed.

---

## 🔁 CI/CD Pipeline (Deployment Setup)  

### ⚒️ CI/CD Tool  
- **GitHub Actions** (default setup unless otherwise noted)  

### 🔁 What Triggers CI/CD  
- Push to `main`  
- Pull Request to `main`  
- Manual tag/releases  

### 🚚 What It Does  
- Restores and builds the .NET app  
- Runs tests (if available)  
- Publishes to **Microsoft Azure App Service (Linux)**  

### 🔐 Secrets & Tokens  
Stored in **GitHub Repository Secrets**, such as:
- `AZURE_WEBAPP_PUBLISH_PROFILE`
- `DOTNET_ENVIRONMENT`

### 📝 Manual Steps  
- Ensure Azure App Service has correct deployment profile  
- Connect Azure App Service to your GitHub repository  
- Use VS or CLI to publish initial version (or configure GitHub Action)  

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

---

Let me know if you'd like this exported to a `.md` file or directly formatted into multiple wiki pages (e.g., `Setup`, `Vision`, `CI/CD`). You could even automate splitting this into multiple pages with a simple script or with my help!