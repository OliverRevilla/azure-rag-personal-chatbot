# Repository File Guide

This document explains the purpose of every file and directory in this repository.
The project is a full-stack **RAG (Retrieval Augmented Generation) chatbot** that lets users chat with their own documents using Azure OpenAI and Azure AI Search.

---

## Top-Level Files

| File | Purpose |
|---|---|
| `README.md` | Main documentation: getting started, features overview, deployment instructions |
| `AGENTS.md` | Instructions for coding agents on how to work with this codebase (code layout, env vars, testing conventions) |
| `SECURITY.md` | Security vulnerability reporting policy (follows Microsoft's disclosure guidelines) |
| `azure.yaml` | Azure Developer CLI (`azd`) project definition — names the app, lists services, defines pre/post deploy hooks |
| `pyproject.toml` | Python tooling configuration: Ruff (linter), Black (formatter), pytest, coverage, and `ty` (type checker) settings |
| `requirements.txt` | Root-level dev dependencies — backend requirements plus testing and linting tools |
| `locustfile.py` | Load testing script using Locust; simulates users sending chat requests for performance testing |
| `ps-rule.yaml` | Configuration for PSRule, which validates Azure Bicep infrastructure files against best-practice rules |
| `package-lock.json` | Root-level npm lock file (locks any top-level Node.js tooling) |
| `.pre-commit-config.yaml` | Git pre-commit hooks: YAML validation, Ruff lint, Black format, Prettier format |
| `.markdownlint-cli2.jsonc` | Markdown linting rules applied by the CI lint workflow |
| `.gitattributes` | Forces LF line endings on shell scripts and JSONL files regardless of OS |
| `.gitignore` | Standard Python/Node.js exclusions plus app-specific patterns (`.env`, build dirs, etc.) |

---

## `app/` — Application Code

### `app/backend/` — Python Backend (Quart)

#### Core Application

| File | Purpose |
|---|---|
| `main.py` | Entry point — loads environment variables and creates the Quart app |
| `app.py` | Main application factory: defines all API routes, sets up Azure service clients, configures OpenTelemetry monitoring |
| `config.py` | Reads environment variables into typed constants; constructs Azure SDK clients for OpenAI, Search, Blob, Cosmos DB, Speech |
| `error.py` | Formats error responses consistently across all endpoints |
| `decorators.py` | Custom decorators for authentication checks and route helpers |
| `prepdocs.py` | Document ingestion CLI — parses, chunks, embeds, and indexes files into Azure AI Search |
| `load_azd_env.py` | Reads `.env` output from `azd` and injects values into the process environment |
| `gunicorn.conf.py` | Gunicorn web server configuration (worker count, bind address, timeout) |
| `custom_uvicorn_worker.py` | Uvicorn ASGI worker override for use with Gunicorn |
| `requirements.in` | Human-readable direct dependencies (compiled to `requirements.txt` via `uv pip compile`) |
| `requirements.txt` | Pinned backend dependencies generated from `requirements.in` |
| `Dockerfile` | Container image for the backend service |

#### `approaches/` — RAG Strategy Implementations

| File | Purpose |
|---|---|
| `approach.py` | Abstract base class defining the interface all RAG approaches must implement; `DataPoints` and `Document` data classes |
| `chatreadretrieveread.py` | Primary RAG implementation: rewrites user queries, retrieves documents from Azure Search, generates answers with Azure OpenAI; supports multimodal, reasoning models, and agentic retrieval |
| `promptmanager.py` | Loads and renders Jinja2 prompt templates from the `prompts/` directory |
| `prompts/query_rewrite.system.jinja2` | System prompt used when rewriting a user's follow-up question into a standalone search query |
| `prompts/chat_answer.system.jinja2` | System prompt for the final answer generation step |
| `prompts/chat_answer.user.jinja2` | User-turn template that injects retrieved source passages into the conversation |
| `prompts/chat_query_rewrite_tools.json` | Tool/function definitions passed to the model during the query-rewrite step |

#### `chat_history/` — Persistent Conversation Storage

| File | Purpose |
|---|---|
| `cosmosdb.py` | Azure Cosmos DB client for reading and writing chat history; used when the optional `AZURE_COSMOSDB_ACCOUNT` env var is set |
| `__init__.py` | Module exports |

#### `core/` — Shared Utilities

| File | Purpose |
|---|---|
| `authentication.py` | Helpers for validating Entra ID tokens and enforcing per-user document access control |
| `sessionhelper.py` | Generates and validates session identifiers |
| `__init__.py` | Module exports |

#### `prepdocslib/` — Document Processing Library

**Strategies (orchestration)**

| File | Purpose |
|---|---|
| `strategy.py` | Abstract base class for ingestion strategies |
| `filestrategy.py` | Ingests files from local disk or Blob Storage by parsing, chunking, embedding, and indexing them |
| `integratedvectorizerstrategy.py` | Delegates embedding to Azure AI Search's built-in vectorizer instead of calling OpenAI directly |
| `cloudingestionstrategy.py` | Triggers cloud-based ingestion via Azure Functions |
| `servicesetup.py` | Shared helpers for creating Azure service clients used across strategies |

**Parsers**

| File | Purpose |
|---|---|
| `parser.py` | Abstract base `Parser` interface |
| `pdfparser.py` | Parses PDF files using Azure Document Intelligence (OCR) or a local fallback |
| `textparser.py` | Parses plain text and Markdown files |
| `htmlparser.py` | Parses HTML files, stripping tags and extracting text |
| `jsonparser.py` | Parses JSON files into text chunks |
| `csvparser.py` | Parses CSV files row-by-row |

**Chunking & Processing**

| File | Purpose |
|---|---|
| `textsplitter.py` | Multiple text-splitting strategies (sentence-aware, fixed-size, page-based) |
| `textprocessor.py` | Applies splitting strategies and prepares chunks for cloud ingestion |
| `fileprocessor.py` | Orchestrates the parse → split → embed → index pipeline for a single file |
| `page.py` | Data classes: `Page`, `Chunk`, `ImageSection` |
| `figureprocessor.py` | Extracts and processes figures/images embedded in documents |

**Embeddings & Media**

| File | Purpose |
|---|---|
| `embeddings.py` | Calls Azure OpenAI to generate text and image embedding vectors |
| `imageembeddings.py` | Specialized embedding for images using GPT-4o |
| `mediadescriber.py` | Generates natural-language descriptions of images via GPT-4o or Azure Content Understanding |

**Storage & Search**

| File | Purpose |
|---|---|
| `searchmanager.py` | Creates and manages the Azure AI Search index schema; uploads document chunks |
| `blobmanager.py` | Uploads and deletes files in Azure Blob Storage and Azure Data Lake Storage Gen2 |
| `listfilestrategy.py` | Lists files to ingest from a local path or ADLS Gen2 container |

**Other**

| File | Purpose |
|---|---|
| `Jupiteroid-Regular.ttf` | Font file used internally during PDF text extraction |

---

### `app/frontend/` — TypeScript/React Frontend

#### Configuration

| File | Purpose |
|---|---|
| `index.html` | HTML shell — single entry point for the Vite SPA |
| `package.json` | Node.js dependencies and build/dev scripts |
| `package-lock.json` | Locked dependency tree |
| `tsconfig.json` | TypeScript compiler options |
| `vite.config.ts` | Vite bundler configuration; proxies `/api` requests to the backend during local dev |
| `.npmrc` | Sets `legacy-peer-deps=true` for compatibility |
| `.nvmrc` | Pins Node.js version to 22 |
| `.prettierrc.json` | Prettier formatting rules |
| `.prettierignore` | Files excluded from Prettier formatting |
| `Dockerfile` | Container image for the frontend (builds static files, serves via Nginx) |

#### `src/api/`

| File | Purpose |
|---|---|
| `api.ts` | HTTP client functions for every backend endpoint (chat, config, upload, speech, history) |
| `models.ts` | TypeScript interfaces matching backend response shapes |
| `index.ts` | Re-exports from the api module |

#### `src/components/` — React Components

| Directory/File | Purpose |
|---|---|
| `AnalysisPanel/` | Side panel showing citations, thought process, and token usage graphs for a response |
| `AnalysisPanel/AgentPlan.tsx` | Renders the multi-step retrieval plan used by the agentic approach |
| `AnalysisPanel/ThoughtProcess.tsx` | Displays intermediate reasoning steps |
| `AnalysisPanel/TokenUsageGraph.tsx` | Bar chart of prompt / completion token counts |
| `Chat/` | Core chat bubble list and message rendering |
| `Settings/` | Developer settings panel (retrieval mode, top-K, semantic ranker toggles, etc.) |
| `Header/` | Application header bar with title and navigation links |
| `QuestionField/` | Text input with submit button and speech-to-text trigger |

#### `src/pages/`

| File | Purpose |
|---|---|
| `chat/Chat.tsx` | Main chat page — manages conversation state, calls API, renders messages and analysis panel |
| `layout/Layout.tsx` | Root layout wrapper with header and outlet for child pages |

#### `src/locales/`

Translation JSON files for i18n (one directory per locale):

`da/`, `en/`, `es/`, `fr/`, `it/`, `ja/`, `nl/`, `pt/`, `tr/` — each contains `translation.json` with all UI strings for that language.

#### Other `src/` Files

| File | Purpose |
|---|---|
| `authConfig.ts` | MSAL configuration for Microsoft Entra ID sign-in |
| `assets/applogo.svg` | Application logo SVG |
| `public/favicon.ico` | Browser tab icon |

---

## `infra/` — Infrastructure as Code (Bicep)

| File | Purpose |
|---|---|
| `main.bicep` | Primary Azure infrastructure template — provisions all resources (OpenAI, Search, Blob, Cosmos DB, App Service / Container Apps, Key Vault, Application Insights) |
| `main.parameters.json` | Default parameter values for `main.bicep` |
| `main.test.bicep` | Minimal template used for `what-if` validation in CI without a full deployment |
| `backend-dashboard.bicep` | Application Insights workbook dashboard for monitoring the backend |
| `network-isolation.bicep` | Virtual network and subnet definitions for private deployments |
| `private-endpoints.bicep` | Private endpoint resources connecting VNet to Azure services |

---

## `scripts/` — Automation Scripts

Scripts come in paired `.ps1` (PowerShell) and `.sh` (Bash) forms unless noted.

| File(s) | Purpose |
|---|---|
| `prepdocs.ps1` / `prepdocs.sh` | Runs `prepdocs.py` to ingest documents into the search index |
| `auth_init.ps1` / `auth_init.sh` | Creates and configures the Entra ID app registration for user authentication |
| `auth_update.ps1` / `auth_update.sh` | Updates the Entra ID app registration after deployment URL changes |
| `auth_init.py` / `auth_common.py` | Python logic shared by the auth init/update scripts |
| `setup_cloud_ingestion.ps1` / `setup_cloud_ingestion.sh` | Deploys and configures the Azure Functions-based cloud ingestion pipeline |
| `copy_prepdocslib.py` | Copies `prepdocslib/` into the Azure Functions project for cloud ingestion |
| `manageacl.py` | CLI tool for managing per-user/group document access control lists in the search index |
| `cosmosdb_migration.py` | Migrates chat history data between Cosmos DB schema versions |
| `adlsgen2setup.py` | Sets up an Azure Data Lake Storage Gen2 container for document storage |
| `verify_search_index_acls.py` | Validates that ACLs in the search index match the expected configuration |
| `roles.ps1` / `roles.sh` | Assigns the required Azure RBAC roles to the application's managed identity |
| `load-balance-aca-setup.sh` | Configures Azure Container Apps traffic splitting for load balancing |
| `load_azd_env.py` | Standalone helper to export `azd` environment variables into the shell |
| `load_python_env.ps1` / `load_python_env.sh` | Activates the Python virtual environment for script use |
| `sampleacls.json` | Example ACL JSON structure used as input to `manageacl.py` |

---

## `tests/` — Test Suite

| File | Purpose |
|---|---|
| `conftest.py` | Pytest fixtures and shared mock setup used across all test files |
| `mocks.py` | In-memory mock implementations of Azure service clients |
| `e2e.py` | End-to-end browser tests using Playwright |
| `test_app.py` | Integration tests for API endpoints via the Quart test client |
| `test_app_config.py` | Tests for environment-variable-driven configuration logic |
| `test_chatapproach.py` | Unit tests for the `chatreadretrieveread` approach logic |
| `test_agentic_retrieval.py` | Tests for the agentic (multi-step) retrieval flow |
| `test_pdfparser.py` | PDF parsing unit tests |
| `test_htmlparser.py` | HTML parsing unit tests |
| `test_jsonparser.py` | JSON parsing unit tests |
| `test_csvparser.py` | CSV parsing unit tests |
| `test_textparser.py` | Plain text parsing unit tests |
| `test_prepdocslib_textsplitter.py` | Text splitter unit tests |
| `test_sentencetextsplitter.py` | Sentence-aware splitter edge case tests |
| `test_textprocessor.py` | Text processor pipeline tests |
| `test_blob_manager.py` | Blob Storage manager tests |
| `test_upload.py` | Document upload endpoint tests |
| `test_searchmanager.py` | Search index management tests |
| `test_authenticationhelper.py` | Authentication helper unit tests |
| `test_auth_init.py` | Auth initialization script tests |
| `test_mediadescriber.py` | Image description utility tests |
| `test_content_file.py` | Content file handling tests |
| `test_cosmosdb.py` | Cosmos DB chat history tests |
| `test_cosmosdb_migration.py` | Cosmos DB migration script tests |
| `test_adlsgen2setup.py` | ADLS Gen2 setup script tests |
| `test_listfilestrategy.py` | File listing strategy tests |
| `test_manageacl.py` | ACL management script tests |
| `test_prepdocs.py` | Document ingestion pipeline integration tests |
| `test_function_apps.py` | Azure Functions cloud ingestion tests |
| `test_servicesetup.py` | Service client setup tests |
| `snapshots/` | Stored golden-file responses used by snapshot-based tests |
| `image_large.png` | Sample image fixture used in multimodal tests |

---

## `data/` — Sample Documents

Demo documents using a fictional company ("Zava" / "Northwind") for testing ingestion and search:

| File | Purpose |
|---|---|
| `Benefit_Options.pdf` | Sample employee benefits options document |
| `Northwind_Health_Plus_Benefits_Details.pdf` | Sample detailed health plan document |
| `Northwind_Standard_Benefits_Details.pdf` | Sample standard benefits plan document |
| `PerksPlus.pdf` | Sample employee perks document |
| `employee_handbook.pdf` | Sample employee handbook |
| `role_library.pdf` | Sample job role descriptions |
| `Zava_Company_Overview.md` | Sample company overview in Markdown format |

---

## `evals/` — Evaluation & Safety

| File | Purpose |
|---|---|
| `evaluate.py` | Runs RAG quality evaluation: sends questions, scores answers against ground truth |
| `generate_ground_truth.py` | Generates ground truth Q&A pairs from indexed documents using the LLM |
| `safety_evaluation.py` | Tests the chatbot for harmful/unsafe outputs using adversarial prompts |
| `evaluate_config.json` | Configuration for the standard evaluation run |
| `evaluate_config_multimodal.json` | Configuration for multimodal (image-aware) evaluation |
| `ground_truth.jsonl` | Pre-generated ground truth question-answer pairs |
| `ground_truth_kg.json` | Ground truth for the knowledge-graph / agentic retrieval evaluation |
| `ground_truth_multimodal.jsonl` | Ground truth for multimodal evaluation |
| `safety_results.json` | Saved output from a safety evaluation run |
| `requirements.txt` | Python dependencies specific to running evaluations |

---

## `docs/` — Documentation

| File | Purpose |
|---|---|
| `README.md` | Docs index with links to all guides |
| `architecture.md` | Architecture diagrams and component interaction overview |
| `localdev.md` | Step-by-step local development setup and debugging guide |
| `customization.md` | How to customize prompts, UI, and behavior |
| `http_protocol.md` | API request/response format reference |
| `azd.md` | Azure Developer CLI usage, CI/CD integration, and `azd` command reference |
| `azure_container_apps.md` | Deploying to Azure Container Apps |
| `azure_app_service.md` | Deploying to Azure App Service |
| `deploy_existing.md` | Using pre-existing Azure resources instead of creating new ones |
| `deploy_lowcost.md` | Minimal-cost deployment configuration |
| `deploy_freetrial.md` | Free-tier deployment walkthrough |
| `deploy_troubleshooting.md` | Common deployment errors and fixes |
| `appservice.md` | Debugging the app running on App Service |
| `deploy_private.md` | Private endpoint and VNet integration setup |
| `sharing_environments.md` | Sharing a deployed environment with teammates |
| `deploy_features.md` | All optional features and how to enable them |
| `login_and_acl.md` | Authentication, Entra ID integration, and document-level access control |
| `multimodal.md` | Enabling image processing with GPT-4 Vision / GPT-4o |
| `reasoning.md` | Using OpenAI reasoning models (o1, o3) |
| `agentic_retrieval.md` | Multi-step agentic knowledge base retrieval |
| `data_ingestion.md` | Document formats, ingestion pipeline, and chunking options |
| `evaluation.md` | Running RAG quality evaluations |
| `safety_evaluation.md` | Running safety evaluations against adversarial inputs |
| `monitoring.md` | Application Insights dashboards and alerts |
| `productionizing.md` | Best practices for hardening a production deployment |
| `textsplitter.md` | Explanation of text splitting strategies and trade-offs |
| `other_samples.md` | Links to related RAG sample projects |

---

## CI/CD & Dev Environment

### `.github/`

| Path | Purpose |
|---|---|
| `workflows/azure-dev.yml` | Main CI/CD pipeline: provisions Azure resources and deploys the app |
| `workflows/azure-dev-validation.yaml` | Validates Bicep templates with `azd provision --preview` |
| `workflows/python-test.yaml` | Runs the full Python test suite on PRs |
| `workflows/frontend.yaml` | Builds the frontend and runs linting |
| `workflows/evaluate.yaml` | Runs RAG evaluation tests on a schedule or on demand |
| `workflows/lint-markdown.yml` | Lints all Markdown files |
| `workflows/validate-markdown.yml` | Checks for broken links in Markdown |
| `workflows/nightly-jobs.yaml` | Scheduled nightly jobs (e.g., dependency checks) |
| `workflows/stale-bot.yml` | Automatically labels and closes stale issues and PRs |
| `agents/fixer.agent.md` | Instructions for the GitHub Copilot agent that fixes reported issues |
| `agents/triager.agent.md` | Instructions for the GitHub Copilot agent that triages issues |
| `instructions/bicep.instructions.md` | Coding guidelines for Bicep file edits |
| `prompts/review_pr_comments.prompt.md` | Reusable prompt for reviewing PR inline comments |
| `skills/github-pr-inline-reply/` | GitHub Copilot skill for replying to PR review comments |
| `dependabot.yaml` | Dependabot configuration for automated dependency updates |
| `CODE_OF_CONDUCT.md` | Community code of conduct |
| `ISSUE_TEMPLATE.md` | Template shown when opening a new GitHub issue |
| `PULL_REQUEST_TEMPLATE.md` | Template shown when opening a new pull request |

### `.azdo/`

| File | Purpose |
|---|---|
| `pipelines/azure-dev.yml` | Azure DevOps pipeline equivalent of the GitHub Actions deploy workflow |

### `.devcontainer/`

| File | Purpose |
|---|---|
| `devcontainer.json` | VS Code Dev Container definition — installs Python 3.13, Node.js 22, Azure CLI, `azd`, Docker-in-Docker; forwards port 50505; recommends VS Code extensions |

### `.vscode/`

| File | Purpose |
|---|---|
| `settings.json` | Editor settings: disables the built-in Python language server (uses `ty`), configures Prettier as default formatter, sets pytest paths |
| `launch.json` | Debug launch configurations for the backend and frontend |
| `tasks.json` | VS Code task definitions (e.g., start backend, start frontend) |
| `extensions.json` | Recommended VS Code extensions for contributors |
