# 🧰 开发工具与效率知识库

> 提升开发效率的工具、配置与最佳实践汇总。

---

## 📖 目录

- [代码编辑器与 IDE](#代码编辑器与-ide)
- [版本控制](#版本控制)
- [终端与 Shell](#终端与-shell)
- [容器与 DevOps](#容器与-devops)
- [API 开发工具](#api-开发工具)
- [效率工具推荐](#效率工具推荐)
- [推荐配置](#推荐配置)

---

## 代码编辑器与 IDE

### Visual Studio

> .NET 开发首选 IDE

| 特性 | 说明 |
|------|------|
| 调试器 | 一流的断点调试、内存快照、IntelliTrace |
| 重构工具 | 快速重构、代码片段、实时错误检查 |
| 扩展 | 丰富的 VSIX 扩展生态 |
| Live Share | 实时协作编辑 |
| IntelliCode | AI 辅助编码 |

**推荐扩展**：
- ReSharper - 代码质量分析
- VS Color Output - 输出窗口着色
- GitHub Extension for Visual Studio

### VS Code

> 跨平台轻量级编辑器

```json
// VS Code 推荐 settings.json 配置
{
  "editor.fontSize": 14,
  "editor.fontFamily": "Cascadia Code, Fira Code, monospace",
  "editor.fontLigatures": true,
  "editor.formatOnSave": true,
  "editor.minimap.enabled": false,
  "editor.bracketPairColorization.enabled": true,
  "workbench.colorTheme": "One Dark Pro",
  "files.autoSave": "onFocusChange",
  "terminal.integrated.fontSize": 13
}
```

**必装扩展**：

| 扩展 | 说明 |
|------|------|
| ESLint | JS/TS 代码规范 |
| Prettier | 代码格式化 |
| GitLens | Git 增强 |
| GitHub Copilot | AI 代码补全 |
| Thunder Client | API 测试 |
| Error Lens | 内联错误显示 |

### JetBrains IDE

| IDE | 语言 |
|-----|------|
| Rider | .NET 全栈 |
| WebStorm | JS/TS 全栈 |
| IntelliJ IDEA | Java 全栈 |
| PyCharm | Python |
| DataGrip | 数据库工具 |
| GoLand | Go |

---

## 版本控制

### Git 常用命令

```bash
# 基础操作
git init
git add .
git commit -m "feat: 添加用户认证模块"
git push origin main

# 分支管理
git branch feature/login
git checkout feature/login
git merge feature/login
git rebase main

# 查看历史
git log --oneline --graph --decorate --all
git blame file.cs

# 回滚
git reset --soft HEAD~1
git revert HEAD
```

### Git 工作流

| 工作流 | 适用场景 |
|--------|---------|
| GitHub Flow | 小型团队、持续部署 |
| Git Flow | 大型项目、有发布周期 |
| GitLab Flow | 环境分支、GitLab 平台 |
| Trunk-based | CI/CD 成熟团队 |

### Git 提交规范 (Conventional Commits)

```
feat: 新功能
fix: 修复 bug
docs: 文档更新
style: 代码格式
refactor: 重构
test: 测试相关
chore: 构建/工具
perf: 性能优化
```

---

## 终端与 Shell

### Windows

- [Windows Terminal](https://github.com/microsoft/terminal) - 微软新式终端
- [PowerShell 7](https://github.com/PowerShell/PowerShell) - 跨平台 Shell
- [Oh My Posh](https://ohmyposh.dev/) - PowerShell 主题美化
- [WSL2](https://learn.microsoft.com/zh-cn/windows/wsl/) - Linux 子系统

### macOS / Linux

- [iTerm2](https://iterm2.com/) - macOS 终端增强
- [Oh My Zsh](https://ohmyz.sh/) - Zsh 配置框架
- [Fish Shell](https://fishshell.com/) - 开箱即用的 Shell
- [tmux](https://github.com/tmux/tmux) - 终端复用器

---

## 容器与 DevOps

### Docker

```dockerfile
# .NET Dockerfile 示例
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

**常用命令**：

```bash
docker build -t myapp .
docker run -d -p 8080:80 --name myapp myapp
docker compose up -d
docker logs -f myapp
```

### Kubernetes

- [Minikube](https://minikube.sigs.k8s.io/) - 本地 K8s 环境
- [kubectl](https://kubernetes.io/zh-cn/docs/reference/kubectl/) - K8s 命令行
- [Helm](https://helm.sh/) - K8s 包管理器
- [K9s](https://k9scli.io/) - K8s TUI 管理工具

### CI/CD

| 平台 | 说明 |
|------|------|
| GitHub Actions | 深度 GitHub 集成 |
| Azure DevOps | 微软 DevOps 平台 |
| Jenkins | 开源 CI/CD 引擎 |
| GitLab CI | GitLab 内置 CI |

---

## API 开发工具

| 工具 | 说明 |
|------|------|
| Postman | 最流行的 API 测试工具 |
| Insomnia | 轻量级 REST 客户端 |
| Bruno | 开源的 API 客户端 |
| Swagger UI | OpenAPI 可视化 |
| Thunder Client | VS Code 内置 API 测试 |
| HTTPie | 命令行 HTTP 客户端 |

---

## 效率工具推荐

### 日常开发

| 工具 | 类别 | 说明 |
|------|------|------|
| [Snipaste](https://www.snipaste.com/) | 截图工具 | 贴图、标注、取色 |
| [uTools](https://u.tools/) | 效率启动器 | 搜索、翻译、计算等 |
| [Everything](https://www.voidtools.com/) | 文件搜索 | 秒级文件/文件夹查找 |
| [Ditto](https://ditto-cp.sourceforge.io/) | 剪贴板管理 | 历史剪贴板记录 |
| [1Password](https://1password.com/) | 密码管理 | 团队密码共享 |

### 知识管理

| 工具 | 说明 |
|------|------|
| [Obsidian](https://obsidian.md/) | 本地 Markdown 知识库 |
| [Notion](https://www.notion.so/) | 多功能协作笔记 |
| [语雀](https://www.yuque.com/) | 阿里出品知识库 |
| [思源笔记](https://b3log.org/siyuan/) | 开源本地笔记 |

### 网络与调试

| 工具 | 说明 |
|------|------|
| Fiddler | HTTP 调试代理 |
| Wireshark | 网络协议分析 |
| Charles | HTTP 抓包代理 |
| ngrok | 内网穿透工具 |

---

## 推荐配置

### 终端美化 (PowerShell)

```powershell
# 安装 Oh My Posh
winget install JanDeDobbeleer.OhMyPosh

# 安装终端图标
Install-Module -Name Terminal-Icons

# 启用 PSReadLine 预测
Set-PSReadLineOption -PredictionSource HistoryAndPlugin
Set-PSReadLineOption -PredictionViewStyle ListView
```

### Git 配置

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global core.autocrlf false
git config --global core.editor "code --wait"
git config --global merge.tool vscode
git config --global pull.rebase true

# 别名
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate --all"
```

---

[← 返回主目录](../../README.md)
