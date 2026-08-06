# Enterprise Project Architecture Skill

Vue3 + Spring Boot 企业级项目架构规范 Skill。

用于约束 AI 编程工具在项目开发过程中的目录设计、代码组织和项目重构方式。

适用于：

- Claude Code
- Codex
- Cursor
- GitHub Copilot


## Features

### Project Architecture

提供 Vue3 + Spring Boot 项目目录规范：

- 前后端分离结构
- 业务模块化设计
- 后端领域模块划分
- 公共模块管理


### Frontend

推荐 Vue3 项目结构：
```text
src
├── api
├── components
├── modules
├── router
├── stores
├── types
├── utils
└── views
```


### Backend

推荐 Spring Boot 模块结构：
```text
com.company.project

├── common
├── config
├── security
├── user
├── order
└── product
```


业务模块：
```text
user

├── controller
├── service
├── mapper
├── entity
├── dto
└── vo
```


## Refactoring

支持已有项目结构优化。

重构原则：

- 保持原有功能
- 保持接口兼容
- 不随意修改数据库
- 分模块逐步迁移


适用于：

- 项目目录混乱
- Controller 过重
- Service 过大
- Vue 页面堆积
- AI 生成代码缺少规范


## Usage

将 `SKILL.md` 放入支持 Skill 的 AI 编程工具中。

示例：
使用 enterprise-project-architecture 检查当前项目结构。

或者：
按照 enterprise-project-architecture 规范重构当前项目。


## Structure
```text
enterprise-project-architecture

├── SKILL.md
├── README.md
└── LICENSE
```


## License

MIT
