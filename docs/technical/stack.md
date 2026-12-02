# 研枢 LabPilot 技术栈规划

首期按一个课题组通过浏览器交接并复现历史实验的场景设计。学生端和管理端独立构建，共用一套后端和数据库。交付范围与验收方法见[第一期实现目标](../phase-1-goals.md)。

## 应用结构

| 目录 | 职责 |
| --- | --- |
| `student/` | 学生前端，提供实验与出处查找、复现清单、组会记录、补全待办和复跑结果录入。 |
| `admin/` | 管理端，供导师、项目负责人和管理员按权限核对科研记录、查看任务阻塞、维护成员权限和 GPU 可用时段。 |
| `backend/` | 统一后端，管理项目权限、实验与证据、组会、复现任务和资源时段，提供前端接口与 AgentArts 工具接口。 |

```mermaid
flowchart LR
    Student["学生端"] -->|/api/v1| Backend["统一后端 Go + Gin"]
    Admin["管理端"] -->|/api/v1| Backend
    Backend -->|GORM| Database["PostgreSQL"]
    Backend -->|调用已部署的智能体| AgentArts["华为云 AgentArts"]
    AgentArts -->|查询授权资料和资源时段| Backend
```

## 技术选型

| 层 | 首期选型 | 用途 |
| --- | --- | --- |
| 前端 | Vue 3、TypeScript、Vite、Vue Router、Element Plus | 两端使用同一工具链。学生端采用响应式布局，管理端使用 Element Plus 的表格和表单。 [Vue 工具链](https://vuejs.org/guide/scaling-up/tooling.html) · [Element Plus](https://element-plus.org/en-US/guide/installation) |
| 后端 | Go 1.27、Gin | Gin 提供 REST 路由、请求绑定与校验。后端将模型生成的草稿解析为 Go 结构体，并校验必填字段和业务规则。 [Go 发布记录](https://go.dev/doc/devel/release) · [Gin 请求绑定与校验](https://gin-gonic.com/en/docs/binding/binding-and-validation/) |
| 数据库 | PostgreSQL 18、GORM、goose | PostgreSQL 保存成员权限、实验与来源版本、组会纪要、资源时段及复现任务。GORM 使用 `gorm.io/driver/postgres` 连接数据库，提交复跑结果时在同一事务关联证据并更新任务。goose 管理版本化 SQL 迁移。 [PostgreSQL 版本](https://www.postgresql.org/support/versioning/) · [GORM PostgreSQL 驱动](https://gorm.io/docs/connecting_to_the_database.html#PostgreSQL) · [goose SQL 迁移](https://pressly.github.io/goose/documentation/annotations/) |

两个前端使用 Node.js 24 LTS 构建，各自提交 `pnpm-lock.yaml` 锁定依赖。后端使用 Go Modules 管理依赖，提交 `go.mod` 和 `go.sum`。本地与部署构建使用相同的 Go 工具链版本，数据库使用相同的 PostgreSQL 主版本。 [Node.js 发布周期](https://nodejs.org/en/about/previous-releases) · [Vite 环境要求](https://vite.dev/guide/) · [Go Modules](https://go.dev/ref/mod)

## 接口与权限

- 双端请求同一套 `/api/v1` 接口。后端维护 OpenAPI 3.0 定义，用 `oapi-codegen` 生成 Go 类型和 Gin 服务接口。两个前端根据同一份定义用 `openapi-typescript` 生成接口类型。 [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) · [OpenAPI TypeScript](https://openapi-ts.dev/introduction)
- 后端统一管理登录会话。浏览器通过 `HttpOnly` Cookie 携带会话标识，生产环境启用 `Secure`，写请求校验 CSRF 令牌。后端按成员角色和项目授权校验每次业务请求。
- 后端按课题组和项目授权校验组会记录的查阅权限，记录人和有相应项目权限的组内管理员可编辑。确认纪要后关联复现待办，重复提交沿用同一条记录。
- 科研资料按项目保存索引，包括资料类型、版本、来源位置和授权范围。向 AgentArts 提供片段前按本次调用的用户与项目授权筛选，打开原件时仍由资料源校验权限。只向云端传入获准使用的资料内容。

## Agent 与知识检索

- 在 AgentArts 编排并部署科研知识传承与实验复现主 Agent，由 Go 后端调用。主流程编排授权检索、证据整理、缺项追问和复现清单生成，组会整理和任务跟进接入配套工作流。演示可通过平台调试记录查看实际调用。 [AgentArts 工作流编排](https://support.huaweicloud.com/lowcode-agentarts/agentarts_05_0057.html) · [AgentArts 调试](https://support.huaweicloud.com/lowcode-agentarts/agentarts_05_0107.html)
- Go 后端提供授权资料检索、环境条件比对、指标对照和 GPU 可用时段查询工具。AgentArts 通过工具调用取得结果并解释差异。检索先按项目、运行编号和版本精确匹配，用 PostgreSQL 的 `pgvector` 补充查找含义相近的笔记和失败记录。返回的片段携带来源和版本，证据不足的字段标为待确认。 [AgentArts HTTP 工具节点](https://support.huaweicloud.com/lowcode-agentarts/http_node.html) · [pgvector](https://github.com/pgvector/pgvector)
- 组会工作流接收文字笔记并返回议题、决定、实验引用和待办。记录人可手工填写、编辑并确认，后端保存原始笔记和确认版本。确定的实验事实、补充说明与复跑记录均按来源持久化，下一次会话仍可检索。
- 服务凭据存放在服务端。后端依据登录用户授予工具调用所需的项目访问范围。根据中文效果、资料可发送范围和部署条件确定生成模型与嵌入模型。

## 开发与部署

- 本地用 Docker Compose 启动 PostgreSQL，两个 Vite 开发服务都将 `/api` 代理到本地 Gin 服务。生产环境部署编译后的 Go 服务，由 Nginx 通过 HTTPS 提供两套静态页面，并将各自的同源 `/api` 请求转发到统一后端。数据库使用持久化存储并定期备份。 [Docker Compose](https://docs.docker.com/compose/) · [Nginx 反向代理](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- 后端用 `go test` 运行测试，通过 `net/http/httptest` 验证项目授权和清单校验，通过 PostgreSQL 集成测试验证复跑结果与证据、任务状态一起保存。双端用 Playwright 验证接手人能查到负责人补充的依据，以及无项目权限的账号无法获取受限记录。 [Go HTTP 测试](https://pkg.go.dev/net/http/httptest) · [Playwright](https://playwright.dev/docs/intro)

## 实施顺序

1. **建立一项实验的证据记录。** 接通登录、项目授权、实验与来源索引、组会文字记录，准备由原负责人核对过的基线和资料。
2. **打通主 Agent。** 从自然语言定位基线，检查环境和材料、跟进补全、生成清单。由接手人实际复跑，回填指标和日志，再从新会话检索本次经验。
3. **接入配套流程并试点。** 关联组会待办、阻塞提示和 GPU 时段建议，按第一期目标完成人工对照试验，保留授权后的演示材料与平台调用记录。
