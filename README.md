# 元枢本体 · Yuanshu Ontology

**面向业务应用和 AI Agent 的本体建模与运行平台。**

定义业务对象、属性和关系，把它们映射到业务数据，再将模型、计算函数和可执行行动一起发布，让应用和 Agent 按同一套业务定义查询数据、调用函数和发起行动。

[English](README.en.md) · [快速开始](#快速开始) · [使用指南](docs/usage.md) · [许可证](LICENSE)

## 设备运维示例

当应用需要回答「这台设备有哪些未完成的检修工单？」时，可以沿着本体中定义的设备与工单关系去查询业务数据。如果需要更新工单，可以把更新操作封装成行动，由有权限的用户确认后执行。

1. **建模**。定义设备、传感器、检修工单和运维人员，以及设备与工单、传感器之间的关系。
2. **绑定数据**。把设备和工单分别映射到业务表，指定实例主键和关联字段。
3. **发布并调用**。审核并发布本体版本，通过 REST API 或 MCP 查询设备及关联工单，也可以把发布版本绑定到 Agent。

![设备运维本体图谱，展示设备、传感器、检修工单和运维人员之间的关系](docs/images/screenshots/ontology-graph.png)

<details>
<summary>查看同一示例的数据资产、发布版本和 Agent 配置</summary>

| 页面 | 展示内容 |
| --- | --- |
| [数据资产](docs/images/screenshots/data-assets.png) | 设备、工单等业务表及运维文档 |
| [发布管理](docs/images/screenshots/ontology-publish.png) | 已发布版本中的对象、关系和函数快照 |
| [Agent 工作台](docs/images/screenshots/agent-workbench.png) | 草稿中的本体版本、对象范围和可用能力 |

截图来自独立的设备运维演示环境。数据和配置说明见[截图说明](docs/screenshots.md)。

</details>

## 快速开始

准备 **Python 3.11+**、**Node.js 22.13+（22.x）或 24+** 和 npm。锁定依赖也支持 Node.js 20.19+（20.x）。使用本地 SQLite 即可体验手动建模和图谱预览。

### 1. 安装并配置

在 macOS / Linux 上执行下面的命令。

```bash
git clone https://github.com/fuyuxiang/ontology.git
cd ontology
python3 -m venv backend/venv
backend/venv/bin/python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
cp backend/.env.example .env
backend/venv/bin/python -c "import secrets; print(secrets.token_urlsafe(48))"
```

<details>
<summary>Windows PowerShell 安装命令</summary>

```powershell
git clone https://github.com/fuyuxiang/ontology.git
cd ontology
py -3 -m venv backend\venv
.\backend\venv\Scripts\python.exe -m pip install -r backend\requirements.txt
npm --prefix frontend ci
Copy-Item backend\.env.example .env
.\backend\venv\Scripts\python.exe -c "import secrets; print(secrets.token_urlsafe(48))"
```

</details>

在仓库根目录的 `.env` 中，将上一步生成的值填入 `SECRET_KEY`，并设置 `ADMIN_INITIAL_PASSWORD`。初始密码至少 8 个字符，包含大写字母、小写字母和数字，且 UTF-8 编码不超过 72 字节。沿用模板中的 SQLite 和 CORS 配置即可。完整配置见[环境变量模板](backend/.env.example)。

使用 AI 构建或 Agent 对话时，再为模型服务配置 `LLM_BASE_URL`、`LLM_API_KEY` 和 `LLM_MODEL`。

### 2. 启动并登录

从仓库根目录打开两个终端，分别运行下面两个代码块。

```bash
cd backend
venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

```bash
npm --prefix frontend run dev -- --host 127.0.0.1 --strictPort
```

Windows 上，第一段中的 `venv/bin/python` 换成 `.\venv\Scripts\python.exe`。

打开 [Web 界面](http://localhost:5177)，用 `admin` 和你设置的初始密码登录。后端首次启动时创建数据库和管理员，可通过 [API 文档](http://localhost:8001/docs) 和 [健康检查](http://localhost:8001/api/health) 确认服务状态。

### 3. 预览第一个本体

在「本体列表」新建本体，名称填「设备运维」，标识填 `equipment_ops`。进入「对象定义 → 新建对象 → 手动构建」，添加「设备」`Equipment` 和「检修工单」`WorkOrder` 两个对象，保留默认的 `id` 和 `name` 属性。添加一条从设备指向工单的「关联工单」关系，然后点击「在图谱中预览」。

要查询实际设备和工单，从[登记数据资产、映射字段到验证发布](docs/usage.md#1-接入数据并登记资产)继续。

## 平台能力

| 能力 | 可以完成的工作 |
| --- | --- |
| **本体建模** | 可视化定义对象、属性与关系，从模板或本体文件导入，也可用 AI 从文档和数据资产生成候选模型。支持 OWL、RDF/XML、Turtle、JSON 和 Excel 导入。 |
| **数据绑定** | 从数据库、对象存储或 REST API 等来源登记资产，将对象关联到主数据、补充数据与文档证据，维护实例主键、字段映射、质量规则与血缘。 |
| **函数与行动** | 用 Expression、SQL 或 Python 定义计算，通过行动封装接口调用、数据更新或通知。Agent 默认模拟行动，确认模式下由有权限的登录用户授权写入。 |
| **版本与治理** | 管理草稿、审批、发布快照、影响分析与回滚申请，支持角色权限、OIDC 和执行审计。 |
| **应用接入** | 在流程中编排函数、行动和 Agent，为 Agent 固定本体与业务技能版本，或通过 REST API、MCP 和生成的 TypeScript / Python SDK 接入应用。 |

[查看建模、发布及接入指南](docs/usage.md)

## 开发与贡献

后端使用 FastAPI 和 SQLAlchemy，前端使用 Vue 3 和 TypeScript。相关入口见[后端 API](backend/app/api/v1)、[后端服务](backend/app/services)和[前端开发指南](frontend/README.md)。

<details>
<summary>启动内嵌代码编辑器</summary>

安装依赖并配置好根目录 `.env` 后，完整本地环境可用 `./start.sh` 启动，Windows 使用 `.\start.bat`。选择此方式时，先停止单独启动的前后端以释放端口。

macOS / Linux 脚本需要 `curl` 和 `lsof`，并会尝试安装缺少的 code-server。Windows 需要提前安装 code-server 并加入 PATH。编辑器默认端口为 `8443`，密码使用 `CODE_SERVER_PASSWORD` 或首次启动生成的 `.code-server-password`。停止服务用 `./stop.sh` 或 `.\stop.bat`。端口和部署配置见[配置与部署](docs/usage.md#配置与部署)。

</details>

<details>
<summary>运行开发检查</summary>

```bash
cd backend
venv/bin/python -m pip install -r requirements-dev.txt
venv/bin/python -m pytest -q
cd ../frontend
npm run test:ui-state
npm run build
npm run lint
```

后端测试从 `backend/` 执行以加载该目录的 pytest 配置和 `app` 包。前端检查需要完成快速开始中的 `npm ci`。

</details>

欢迎通过 [Issues](https://github.com/fuyuxiang/ontology/issues) 反馈问题，也欢迎提交 [Pull Request](https://github.com/fuyuxiang/ontology/pulls)，说明行为变化和验证结果。

## 许可证

本项目原创代码采用 [PolyForm Noncommercial License 1.0.0](LICENSE)，允许许可证规定的非商业用途。超出许可范围的商业用途需事先取得另行授权，请联系仓库维护者。第三方组件保留各自的许可证。此前按其他许可证授予的权利继续有效。
