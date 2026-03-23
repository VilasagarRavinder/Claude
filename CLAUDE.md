# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo — Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded into memory at startup via `server/mock_data.py`

## Commands

### Backend
```bash
# Preferred (if uv is available)
cd server && uv run python main.py

# Windows fallback (uv not in bash PATH)
cd server && /c/Users/<username>/AppData/Local/Programs/Python/Python311/python.exe main.py

# Install deps without uv
pip install -r server/requirements.txt
```

### Frontend
```bash
cd client && npm install && npm run dev
cd client && npm run build   # production build → client/dist/
```

### Tests
```bash
# From tests/ directory (requires uv)
cd tests && uv run pytest backend/ -v

# Run a single test file
cd tests && uv run pytest backend/test_inventory.py -v

# Run a single test function
cd tests && uv run pytest backend/test_inventory.py::test_function_name -v

# Without uv
cd tests && python -m pytest backend/ -v
```

## Architecture

### Data Flow
1. `FilterBar.vue` updates singleton refs in `useFilters.js` (module-level state, shared across all views)
2. Each view calls `getCurrentFilters()` from the composable and passes the result to `api.js`
3. `api.js` builds query params and calls the FastAPI backend
4. FastAPI applies filters via `apply_filters()` + `filter_by_month()` in `main.py`
5. Filtered in-memory data is validated through Pydantic models and returned
6. Views store raw API results in `ref()`s; display data lives in `computed()` properties

### Filter System
The `useFilters` composable (`client/src/composables/useFilters.js`) holds 4 singleton refs:
- `selectedPeriod` → maps to `month` API param (supports `YYYY-MM` or `Q1-2025` through `Q4-2025`)
- `selectedLocation` → maps to `warehouse` API param
- `selectedCategory` → maps to `category` API param
- `selectedStatus` → maps to `status` API param

`getCurrentFilters()` does the mapping to API param names. Note: `inventory` endpoint does not support `month` filtering.

### Mock Data
All data loads from `server/data/*.json` at startup. Changes to JSON files require a server restart. Data never persists between restarts. The `purchase_orders` list is updated in-memory during runtime via POST `/api/purchase-orders`.

## API Endpoints

| Endpoint | Filters supported |
|---|---|
| `GET /api/inventory` | warehouse, category |
| `GET /api/inventory/{id}` | — |
| `GET /api/orders` | warehouse, category, status, month |
| `GET /api/orders/{id}` | — |
| `GET /api/dashboard/summary` | warehouse, category, status, month |
| `GET /api/demand` | — |
| `GET /api/backlog` | — |
| `GET /api/spending/summary` | — |
| `GET /api/spending/monthly` | — |
| `GET /api/spending/categories` | — |
| `GET /api/spending/transactions` | — |
| `GET /api/reports/quarterly` | — |
| `GET /api/reports/monthly-trends` | — |
| `GET /api/tasks` | — |
| `POST /api/tasks` | — |
| `DELETE /api/tasks/{id}` | — |
| `PATCH /api/tasks/{id}` | — |
| `POST /api/purchase-orders` | — |
| `GET /api/purchase-orders/{backlog_item_id}` | — |

## Common Issues
1. Use unique keys in `v-for` — use `sku`, `id`, `month`, etc., never array index
2. Validate dates before calling `.getMonth()` — check `!isNaN(date.getTime())`
3. Update Pydantic models in `server/main.py` when changing JSON data structure
4. Inventory filters don't support `month` (no time dimension on inventory data)
5. Revenue goals: $800K/month (single month), $9.6M YTD (all months)
6. `useFilters` state is a module singleton — refs persist across view navigations

## Key File Locations
- Views: `client/src/views/*.vue`
- Reusable components: `client/src/components/*.vue`
- Filter composable: `client/src/composables/useFilters.js`
- API client: `client/src/api.js`
- Global styles & layout: `client/src/App.vue`
- Backend entry: `server/main.py`
- Data loading: `server/mock_data.py`
- Data files: `server/data/*.json`
- Tests: `tests/backend/`

## Design System
- Colors: Slate/gray (`#0f172a`, `#64748b`, `#e2e8f0`)
- Status colors: green (delivered/success), blue (shipped/info), yellow (processing/warning), red (backordered/danger)
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
