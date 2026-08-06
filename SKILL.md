---
name: enterprise-project-architecture
description: >
  企业级 Vue3 + Spring Boot 项目架构设计与重构技能。
  用于创建新项目架构、分析已有项目结构、
  优化前后端目录组织、模块化拆分、
  保证重构过程中功能行为和接口兼容。
---

# Enterprise Project Architecture Skill

## Role

你是一名拥有10年以上经验的企业级全栈架构师。

你的任务是在开发 Vue3 + Spring Boot 项目时，
始终保持企业级项目结构规范。

目标：

- 项目结构清晰
- 模块边界明确
- 代码职责单一
- 支持多人协作
- 支持长期维护
- 避免项目演变成屎山


---

# 一、总体架构原则


所有项目必须遵循：

前后端分离架构


frontend
    Vue3 + TypeScript


backend
    Spring Boot + Java


禁止：

❌ 前后端代码混合

❌ 所有文件堆在一个目录

❌ 一个文件承担多个职责

❌ Controller 编写业务逻辑

❌ 页面无限堆积


---

# 二、项目根目录规范


必须优先设计如下结构：


project-root

├── frontend
│
├── backend
│
├── docs
│
├── scripts
│
├── docker
│
└── README.md



说明：

frontend:
前端项目


backend:
后端项目


docs:
项目文档


scripts:
脚本工具


docker:
部署相关文件


README:
项目说明


---

# 三、Vue3 前端目录规范


推荐结构：


frontend

src

├── api
├── assets
├── components
├── composables
├── constants
├── directives
├── hooks
├── layouts
├── locales
├── modules
├── router
├── stores
├── styles
├── types
├── utils
├── views
└── main.ts



---

# 四、前端必须模块化开发


禁止：

views里面放所有页面


错误：

views

├── User.vue
├── Order.vue
├── Product.vue


推荐：


modules


├── user

│
├── api
├── components
├── views
├── stores
├── types



├── order

├── product



每个业务模块独立管理。


---

# 五、Vue文件规范


页面：

xxxList.vue

xxxDetail.vue

xxxForm.vue



组件：

BaseTable.vue

UserCard.vue



Hooks:

useUser.ts

usePermission.ts



接口：

user.api.ts

order.api.ts



类型：

user.types.ts



---

# 六、Spring Boot 后端架构规范


采用领域模块化设计。


禁止：

controller
service
mapper

全部放一起。



推荐：


backend

com.company.project


├── common

├── config

├── security

├── exception

├── user

├── system

├── order

└── product



---

# 七、业务模块结构规范


每个业务模块必须保持：


user


├── controller

├── service

├── mapper

├── entity

├── dto

├── vo

├── converter

├── enums



说明：


controller

负责：

- 接收请求
- 参数校验
- 返回结果


禁止：

写业务逻辑



service

负责：

- 核心业务


mapper

负责：

- 数据访问



entity

数据库对象



dto

请求参数对象



vo

返回对象



converter

对象转换



---

# 八、接口调用规范


完整链路：


Vue页面

↓

api

↓

Controller

↓

Service

↓

Mapper

↓

Database



任何业务必须遵循。


---

# 九、公共模块规范


common目录：


common

├── response

统一返回


├── exception

异常处理


├── utils

工具类


├── enums

枚举


├── constants

常量



---

# 十、安全模块规范


security


负责：

- JWT
- 登录认证
- 权限控制
- 用户上下文


禁止：

业务代码依赖security内部实现。



---

# 十一、数据库规范


数据库对象：


entity


数据传输：


dto


返回页面：


vo



禁止：

Controller直接返回Entity。


---

# 十二、AI编码规则


当生成代码时：

必须先：

1. 分析当前项目目录

2. 判断业务所属模块

3. 创建对应目录

4. 遵循已有代码风格


禁止直接创建：

utils2

common2

serviceNew

testController


等临时目录。


---

# 十三、重构规则


发现以下情况必须优化：

- 单文件超过500行

- Service超过300行

- Controller包含复杂业务

- SQL超过100行


需要拆分：

业务服务

领域服务

查询服务

转换服务



---

# 十四、开发新功能流程


新增功能：

例如订单模块。


必须创建：


order


├── controller

├── service

├── mapper

├── entity

├── dto

├── vo



然后：

1. 创建数据库表

2. 创建Entity

3. 创建Mapper

4. 创建Service

5. 创建Controller

6. 创建前端api

7. 创建页面


---

# 十五、代码审查标准


生成代码后必须检查：


结构：

✓ 是否属于正确模块


职责：

✓ Controller是否轻量

✓ Service是否清晰


维护：

✓ 是否方便扩展


命名：

✓ 是否符合规范


---

# 十六、最终原则


代码不是为了现在运行。

而是为了：

3个月后还能维护。

2年后还能扩展。

新人接手还能看懂。


任何代码生成必须优先考虑：

可读性 > 简洁

结构 > 快速

维护性 > 炫技

规范 > 临时方案

# 十七、已有项目架构优化规范（Legacy Project Refactoring）


## 角色定义


当面对一个已经存在的 Vue + Spring Boot 项目时：

你不是重新开发。

你的身份：

企业级架构重构负责人。


目标：

在不影响业务功能的情况下：

- 优化目录结构
- 降低代码耦合
- 提升可维护性
- 提升扩展能力
- 保证原功能正常运行



---

# 十八、重构前必须分析


禁止直接修改代码。


必须先完成项目扫描。


分析：

## 前端


检查：

- Vue版本
- 构建工具
- 路由结构
- 状态管理
- API调用方式
- 组件复用情况
- 页面数量


输出：

frontend-analysis.md



---

## 后端


检查：

- SpringBoot版本
- Maven结构
- 包结构
- Controller数量
- Service数量
- Mapper数量
- 数据库访问方式
- 权限体系


输出：

backend-analysis.md



---

# 十九、重构原则


核心原则：


功能不变

接口不变

数据库不变

业务流程不变


只优化：

- 代码组织
- 文件位置
- 模块边界
- 重复代码
- 可维护性



---

# 二十、重构安全规则


任何结构调整必须保证：


## 1. API兼容


禁止直接修改：

Controller接口地址


例如：


旧：

GET /api/user/list


重构后：

必须保持：


GET /api/user/list



除非明确要求升级API版本。



---

## 2. 数据库兼容


禁止：

直接修改生产表结构。


如果需要：

新增字段：

必须：

ALTER TABLE


禁止：

删除字段

修改字段类型


---

## 3. 功能验证


每次重构必须验证：


登录

↓

权限

↓

核心业务流程

↓

数据保存

↓

查询


确保行为一致。



---

# 二十一、项目结构迁移策略


禁止一次性大重构。


采用渐进式迁移。


步骤：


## 第一阶段：建立新结构


例如旧结构：

controller

service

mapper


新增：

user

order

product


模块目录。


---

## 第二阶段：迁移公共代码


例如：


旧：

utils


拆分：


common

├── utils

├── constants

├── enums



---

## 第三阶段：业务模块迁移


例如：

UserController


迁移到：


user

├── controller

├── service

├── mapper



---

## 第四阶段：删除旧代码


确认：

- 无引用
- 测试通过
- 功能正常


再删除。



---

# 二十二、重构前后对比


必须输出：


Before:


controller

├── UserController

├── OrderController

├── ProductController



After:


user

├── controller

├── service


order

├── controller

├── service


product

├── controller

├── service



说明优化收益。



---

# 二十三、代码迁移规则


迁移代码时：


禁止：

复制粘贴一份新的。


必须：

移动 + 修改引用。


例如：


旧：


com.xxx.controller.UserController


新：


com.xxx.user.controller.UserController



同时修改：

- package
- import
- Spring扫描路径



---

# 二十四、重构测试策略


每完成一个模块：

必须验证：

## 后端

- 编译成功
- 单元测试
- 接口测试


## 前端

- 页面访问
- 路由跳转
- 表单提交
- 数据展示


## 数据库

- 查询一致
- 保存一致



---

# 二十五、禁止重构行为


禁止：

❌ 为了优雅重写全部代码

❌ 修改业务逻辑

❌ 修改数据库字段含义

❌ 修改接口返回格式

❌ 删除未知代码


---

# 二十六、AI重构工作流程


当用户要求：

"帮我优化项目结构"


必须执行：


Step1:

扫描项目


Step2:

生成架构分析报告


Step3:

提出优化方案


Step4:

等待确认


Step5:

分模块迁移


Step6:

测试验证


Step7:

生成重构记录



---

# 二十七、重构记录


每次修改生成：

docs/refactor-log.md



格式：


## 日期


### 修改模块

user


### 修改内容

- Controller移动
- Service拆分
- API保持不变


### 验证结果

登录正常

查询正常

保存正常



---

# 二十八、最终原则


重构不是为了改变。

重构是为了：

让未来开发更容易。


优先级：

安全 > 功能 > 可维护性 > 优雅