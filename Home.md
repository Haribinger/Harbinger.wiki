# # 🚀 Welcome to the Harbinger Wiki

***

****## Harbinger**** is an autonomous red team platform with 45 AI agents, 5 C2 frameworks, and 28 LOL project integrations.

## 📊 Quick Stats

- **🔒 Security Features:** 13 (fully documented)
- **🔄 Pull Requests:** 6 (active)
- **🤖 AI Agents:** 45
- **🎯 C2 Frameworks:** 5
- **📚 LOL Projects:** 28
- **✅ Test Coverage:** 87%

## 📖 Documentation Sections

### 🛡️ Security (13 Features)

| # | Feature | Status | Description |
|---|---------|--------|-------------|
| 1 | [CodeQL Analysis](./Security/CodeQL) | ✅ Active | Advanced security scanning for Go/TS |
| 2 | [Secret Scanning](./Security/Secret-Scanning) | ✅ Active | Prevents credential leaks |
| 3 | [Dependency Review](./Security/Dependency-Review) | ✅ Active | Checks PR dependencies |
| 4 | [OSV Scanner](./Security/OSV-Scanner) | ✅ Active | Open source vuln scanning |
| 5 | [Trivy Scanner](./Security/Trivy) | ✅ Active | Container/FS vulnerability scan |
| 6 | [GolangCI-Lint](./Security/GolangCI-Lint) | ✅ Active | Go code quality |
| 7 | [ESLint](./Security/ESLint) | ✅ Active | TS/JS code quality |
| 8 | [Markdown Link Check](./Security/Markdown-Links) | ✅ Active | Checks for broken links |
| 9 | [Spell Check](./Security/Spell-Check) | ✅ Active | Prevents typos |
| 10 | [Dependabot](./Security/Dependabot) | ✅ Active | Auto-updates dependencies |
| 11 | [Bundle Size Check](./Security/Bundle-Size) | ✅ Active | Prevents bloat |
| 12 | [Docker Scan](./Security/Docker-Scan) | ✅ Active | Container security |
| 13 | [Dockerfile Lint](./Security/Dockerfile-Lint) | ✅ Active | Docker best practices |

### 🔄 Pull Requests (6 Active)

| # | PR | Title | Status | Description |
|---|-----|-------|--------|-------------|
| 1 | [#2](https://github.com/Haribinger/Harbinger/pull/2) | fix: resolve 7 remaining audit items | ✅ Merged | Fixed WebSocket, Redis, dashboard stats |
| 2 | [#3](https://github.com/Haribinger/Harbinger/pull/3) | feat: add git-wizard agent | ✅ Merged | Multi-repo git automation |
| 3 | [#4](https://github.com/Haribinger/Harbinger/pull/4) | Claude/implement todo task | ⏳ Open | 27 commits, needs review |
| 4 | [#5](https://github.com/Haribinger/Harbinger/pull/5) | feat: add 38 AI agents | ✅ Merged | Specialist agent fleet |
| 5 | [#6](https://github.com/Haribinger/Harbinger/pull/6) | feat: Red Team C2 infrastructure | ✅ Merged | C2 + LOL integration |
| 6 | [#7](https://github.com/Haribinger/Harbinger/pull/7) | feat: realtime collaboration | ✅ Merged | SSE, learning, safety |

### 🤖 Agent Documentation

- [Master Orchestrator](./Agents/Master-Orchestrator) - Coordinates all 45 agents
- [PHANTOM](./Agents/PHANTOM) - C2 Operator
- [SPECTER](./Agents/SPECTER) - LOL Executor
- [BREACH](./Agents/BREACH) - Vulnerability Hunter
- [PATHFINDER](./Agents/PATHFINDER) - Reconnaissance
- [SCRIBE](./Agents/SCRIBE) - Report Generator
- [Full Agent List](./Agents/Full-List)

### 🏗️ Architecture

- [System Overview](./Architecture/Overview)
- [C2 Infrastructure](./Architecture/C2)
- [LOL Integration](./Architecture/LOL)
- [Database Schema](./Architecture/Database)
- [API Reference](./Architecture/API)

### 🚀 Deployment

- [Render Free Tier Setup](./Deployment/Render)
- [Docker Compose](./Deployment/Docker)
- [Environment Variables](./Deployment/Environment)
- [Troubleshooting](./Deployment/Troubleshooting)

---

## 🎯 Quick Links

- [🔒 Security Dashboard](./Security/Dashboard)
- [📊 CI/CD Status](https://github.com/Haribinger/Harbinger/actions)
- [🐛 Report a Bug](https://github.com/Haribinger/Harbinger/issues/new)
- [📝 Contributing Guide](./Contributing)

---

*Last Updated: 2026-02-28*