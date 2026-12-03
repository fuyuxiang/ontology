# Yuanshu Ontology · 元枢本体

**An ontology modeling and runtime platform for business applications and AI agents.**

Define business objects, properties, and relationships, then map them to operational data. Publish the model with its functions and actions so applications and agents can query data, run calculations, and request operations using the same business definitions.

[中文](README.md) · [Quick start](#quick-start) · [Usage guide](docs/usage.en.md) · [License](LICENSE)

## Equipment maintenance example

When an application needs to answer “Which work orders are still open for this piece of equipment?”, it can follow the relationship defined in the ontology to query the underlying business data. A work order update can be exposed as an action for an authorized user to confirm.

1. **Model the domain.** Define equipment, sensors, work orders, and technicians, along with the relationships between equipment, work orders, and sensors.
2. **Bind the data.** Map equipment and work orders to their source tables, then specify instance keys and join fields.
3. **Publish and use the model.** Review and publish a version, then query equipment and related work orders through the REST API or MCP, or pin that version in an agent.

![Equipment maintenance ontology graph showing equipment, sensors, work orders, and technicians](docs/images/screenshots/ontology-graph.png)

<details>
<summary>View the data assets, published version, and agent configuration</summary>

| Screen | What it shows |
| --- | --- |
| [Data assets](docs/images/screenshots/data-assets.png) | Equipment and work order tables alongside maintenance documents |
| [Publishing](docs/images/screenshots/ontology-publish.png) | Objects, relationships, and functions in a published snapshot |
| [Agent workbench](docs/images/screenshots/agent-workbench.png) | An agent draft with a pinned ontology version, object scope, and available tools |

The screenshots come from a separate equipment maintenance demo environment. See the [screenshot notes](docs/screenshots.md) for the data and configuration used.

</details>

## Quick start

You need **Python 3.11+**, **Node.js 22.13+ (22.x) or 24+**, and npm. The locked dependencies also support Node.js 20.19+ (20.x). Local SQLite is enough to try manual modeling and graph previews.

### 1. Install and configure

On macOS or Linux, run the following.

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
<summary>Installation commands for Windows PowerShell</summary>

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

In the repository root's `.env`, set `SECRET_KEY` to the generated value and choose an `ADMIN_INITIAL_PASSWORD`. The initial password must include uppercase letters, lowercase letters, and digits. It must be at least eight characters and at most 72 bytes in UTF-8. Keep the template's SQLite and CORS settings for local use. See the [environment variable template](backend/.env.example) for all settings.

To use AI-assisted modeling or agent chat, configure `LLM_BASE_URL`, `LLM_API_KEY`, and `LLM_MODEL` for your model service.

### 2. Start and sign in

Open two terminals from the repository root and run one block in each.

```bash
cd backend
venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

```bash
npm --prefix frontend run dev -- --host 127.0.0.1 --strictPort
```

On Windows, replace `venv/bin/python` in the first block with `.\venv\Scripts\python.exe`.

Open the [web interface](http://localhost:5177) and sign in as `admin` with your initial password. The backend creates the database and administrator on first startup. Use the [API docs](http://localhost:8001/docs) and [health endpoint](http://localhost:8001/api/health) to check the service.

### 3. Preview your first ontology

Create an ontology named Equipment Maintenance with the code `equipment_ops`. In **Object definitions → New object → Manual Builder**, add objects named `Equipment` and `WorkOrder` and keep the default `id` and `name` properties. Add a relationship from equipment to work orders, then select **Preview graph**.

To query actual equipment and work orders, follow the guide to [register data assets, map fields, and publish](docs/usage.en.md#1-connect-data-and-register-assets).

## Platform capabilities

| Capability | What you can do |
| --- | --- |
| **Ontology modeling** | Visually define objects, properties, and relationships. Start from a template, import a model, or use AI to propose a draft from documents and data assets. Imports support OWL, RDF/XML, Turtle, JSON, and Excel. |
| **Data bindings** | Register assets from sources such as databases, object storage, and REST APIs. Link objects to primary data, enrichment data, and document evidence, with instance keys, field mappings, quality rules, and lineage. |
| **Functions and actions** | Define calculations in Expression, SQL, or Python. Wrap API calls, data updates, or notifications in actions. Agents simulate actions by default. In confirmation mode, an authorized signed-in user approves writes. |
| **Versioning and governance** | Manage drafts, approvals, published snapshots, impact analysis, and rollback requests. Use role-based access, OIDC, and execution audit records. |
| **Application integration** | Orchestrate functions, actions, and agents in workflows. Pin ontology and skill versions for agents, or integrate applications through REST APIs, MCP, and generated TypeScript or Python SDKs. |

[Read the modeling, publishing, and integration guide](docs/usage.en.md)

## Development and contributions

The backend uses FastAPI and SQLAlchemy. The frontend uses Vue 3 and TypeScript. See the [backend API](backend/app/api/v1), [backend services](backend/app/services), and [frontend development guide](frontend/README.md).

<details>
<summary>Start the embedded code editor</summary>

After installing dependencies and configuring the root `.env`, run `./start.sh` for the full local stack, or `.\start.bat` on Windows. Stop any separately started frontend or backend to free their ports first.

The macOS and Linux script requires `curl` and `lsof` and attempts to install code-server if it is missing. On Windows, install code-server and add it to PATH first. The editor uses port `8443` by default and reads its password from `CODE_SERVER_PASSWORD` or the generated `.code-server-password` file. Stop the stack with `./stop.sh` or `.\stop.bat`. See [configuration and deployment](docs/usage.en.md#configuration-and-deployment) for ports and deployment settings.

</details>

<details>
<summary>Run development checks</summary>

```bash
cd backend
venv/bin/python -m pip install -r requirements-dev.txt
venv/bin/python -m pytest -q
cd ../frontend
npm run test:ui-state
npm run build
npm run lint
```

Run backend tests from `backend/` so pytest loads the local configuration and `app` package. Frontend checks require the `npm ci` step from Quick Start.

</details>

Report problems through [Issues](https://github.com/fuyuxiang/ontology/issues). For contributions, open a [pull request](https://github.com/fuyuxiang/ontology/pulls) with the behavior change and how you verified it.

## License

Original code in this repository is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE), which permits noncommercial use under its terms. Contact the maintainers for separate permission before commercial use outside those terms. Third-party components retain their respective licenses. Rights previously granted under other licenses remain valid.
