# RESTful API 示例

> 基于 ASP.NET Core 8.0 的 Web API 项目示例

## 技术栈

- ASP.NET Core 8.0
- Entity Framework Core
- SQLite (开发环境)
- Swagger / OpenAPI

## 快速开始

```bash
# 创建项目
dotnet new webapi -n RestApiDemo
cd RestApiDemo

# 添加 EF Core
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design

# 运行
dotnet run
```

## 项目结构

```
RestApiDemo/
├── Controllers/
├── Models/
├── Data/
├── Services/
└── Program.cs
```
