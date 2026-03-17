# -project_1
# Complete Setup Guide (New System)

This guide sets up and runs:
- Existing `LibreChat` app on `http://localhost:3080`
- `ChromaDB + Chroma MCP` stack
- Both MCP tools inside LibreChat:
  - `clickhouse`
  - `chroma_docs`

Use this on a fresh Windows machine (PowerShell).

---

## 1) Prerequisites (install once)

1. Install Docker Desktop (Windows) and start it.
2. Install Node.js 20+ (LTS).
3. Install Git (optional if project already copied).

Verify:

```powershell
docker --version
docker compose version
node -v
npm -v
```

---

## 2) Project folders required

You need both folders on system:

- `C:\Users\<USER>\Documents\lzt\pbo\LibreChat`
- `C:\Users\<USER>\Documents\lzt\pbo\chromadb-app`

If not present, copy full `pbo` folder from source machine.

---

## 3) Configure LibreChat env

Go to:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
```

Create/update `.env` with at least:

```env
HOST=localhost
PORT=3080
DOMAIN_CLIENT=http://localhost:3080
DOMAIN_SERVER=http://localhost:3080
MONGO_URI=mongodb://127.0.0.1:27017/LibreChat

OPENROUTER_KEY=your_openrouter_key_here
MEILI_MASTER_KEY=your_meili_master_key_here

JWT_SECRET=your_jwt_secret_here
JWT_REFRESH_SECRET=your_jwt_refresh_secret_here
CREDS_KEY=your_creds_key_here
CREDS_IV=your_creds_iv_here
```

Important:
- Keep secrets in `.env` only.
- Do not commit `.env`.

---

## 4) Configure LibreChat MCP + endpoints

Edit file:

`C:\Users\<USER>\Documents\lzt\pbo\LibreChat\librechat.yaml`

Ensure these sections exist exactly:

```yaml
interface:
  agents: true
  mcpServers:
    use: true
    create: true
    share: true
    public: true

mcpSettings:
  allowedDomains:
    - "host.docker.internal"
    - "localhost"
    - "chroma-mcp"
    - "mcp-clickhouse"

mcpServers:
  clickhouse:
    type: sse
    url: http://mcp-clickhouse:8000/sse
    timeout: 300000
    title: ClickHouse Playground
    description: Query and explore ClickHouse databases using SQL.

  chroma_docs:
    type: sse
    url: http://host.docker.internal:8080/sse
    timeout: 300000
    title: Chroma PDF Docs
    description: Search and retrieve grounded chunks from Chroma collection pdf_docs.

endpoints:
  custom:
    - name: OpenRouter
      apiKey: "${OPENROUTER_KEY}"
      baseURL: "https://openrouter.ai/api/v1"
      models:
        default: ["qwen/qwen3-coder-next"]
        fetch: true
      titleConvo: true
      titleModel: "qwen/qwen3-coder-next"
      dropParams: ["stop"]
      modelDisplayLabel: OpenRouter
```

---

## 5) Start Chroma stack

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\chromadb-app
docker compose up -d
docker compose ps
curl.exe -i http://localhost:8000/api/v2/heartbeat
curl.exe -i --max-time 5 http://localhost:8080/sse
```

Expected:
- `chroma` and `mcp` containers `Up`
- heartbeat returns `200`
- `/sse` returns event-stream response

---

## 6) (If needed) Index PDFs into Chroma

Put PDFs in:

`C:\Users\<USER>\Documents\lzt\pbo\chromadb-app\pdfs`

Run indexing (Docker-based, no local Python dependency):

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\chromadb-app
$indexCmd = "pip install --no-cache-dir chromadb==1.0.10 pypdf==5.4.0 onnxruntime==1.20.1 >/dev/null && python scripts/index_pdfs.py --pdf-folder /app/pdfs --collection pdf_docs --chroma-host host.docker.internal --chroma-port 8000"
docker run --rm -v "${PWD}:/app" -w /app python:3.11-slim bash -lc $indexCmd
```

Validate:

```powershell
$validateCmd = @"
pip install --no-cache-dir chromadb==1.0.10 >/dev/null && python - <<'PY'
import chromadb
c = chromadb.HttpClient(host='host.docker.internal', port=8000)
col = c.get_collection('pdf_docs')
print('count_docs', col.count())
PY
"@
docker run --rm python:3.11-slim bash -lc $validateCmd
```

---

## 7) Start LibreChat stack

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose up -d
docker compose ps
curl.exe -i http://localhost:3080/health
```

Expected: `/health` returns `200 OK`.

---

## 8) Verify MCP connectivity from inside LibreChat

```powershell
docker exec LibreChat node -e "(async()=>{for(const u of ['http://mcp-clickhouse:8000/sse','http://host.docker.internal:8080/sse']){try{const r=await fetch(u);console.log(u,r.status,r.statusText,'ct=',r.headers.get('content-type'));}catch(e){console.log(u,'ERR',e.message,e.cause?.code,e.cause?.message)}}})();"
```

Expected: both URLs return `200 OK` and `text/event-stream`.

Check startup logs:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose logs --tail=200 api
```

Expected log lines:
- `MCP][clickhouse] Initialized`
- `MCP][chroma_docs] Initialized`

---

## 9) UI verification in LibreChat

Open:

`http://localhost:3080`

Check:
1. Agents section is visible.
2. MCP server/tools include both `clickhouse` and `chroma_docs`.
3. Run quick tests:
   - ClickHouse: `list databases`
   - Chroma: `list collections`
   - Chroma: `get collection count for pdf_docs`
   - Chroma: `Which documents mention liability?`

---

## 10) Daily operations

Start all:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\chromadb-app
docker compose up -d
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose up -d
```

Stop all:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose down
cd C:\Users\<USER>\Documents\lzt\pbo\chromadb-app
docker compose down
```

Restart LibreChat API only:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose restart api
```

---

## 11) Troubleshooting

### A) Only Chroma appears, ClickHouse missing
1. Check `clickhouse` URL is `http://mcp-clickhouse:8000/sse`
2. Check `mcp-clickhouse` exists in `allowedDomains`
3. Restart API:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose restart api
```

### B) Chroma missing
1. Ensure `chromadb-app` stack is up (`8000`, `8080`)
2. Ensure `chroma_docs` URL is `http://host.docker.internal:8080/sse`
3. Restart LibreChat API

### C) Empty document answers
Re-index PDFs (Step 6), then retry.

---

## 12) Server deployment reference

For production/server compose validation:

```powershell
cd C:\Users\<USER>\Documents\lzt\pbo\LibreChat
docker compose -f docker-compose.yml -f deploy-compose.yml config > $null
```

Deploy-specific file used:
- `LibreChat/deploy-compose.yml` (includes `chroma` + `mcp-chroma`)

Use this only in deployment flow; local dev can run with normal `docker compose up -d`.


