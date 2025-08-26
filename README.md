# 🚀 n8n on Railway

Deploy [n8n](https://n8n.io) — the powerful open-source workflow automation tool — on [Railway](https://railway.app) using a simple Dockerfile.

---

## ✨ Features
- 🛠️ **Latest n8n** — always pulls the official [n8nio/n8n](https://hub.docker.com/r/n8nio/n8n) image.  
- ⚡ **Zero config** — Railway handles build & deploy automatically.  
- 🔐 **Secure** — add Basic Auth to protect your instance.  
- 📦 **Scalable** — backed by Railway’s pay-as-you-go model.  

---

## 📦 Deployment

1. **Fork this repo** (or clone & push to your own GitHub).  
2. Go to your [Railway Dashboard](https://railway.app/dashboard).  
3. Click **New Project → Deploy from GitHub Repo**.  
4. Select your forked repo (`n8n-railway`).  
5. Add environment variables under **Variables** in Railway:  

```env
# Core
PORT=3000
N8N_PORT=3000
N8N_HOST=0.0.0.0

# Database (PostgreSQL on Railway)
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=<your-db-host>
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=<your-db-name>
DB_POSTGRESDB_USER=<your-db-user>
DB_POSTGRESDB_PASSWORD=<your-db-password>

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=supersecret

# URLs
N8N_EDITOR_BASE_URL=https://<your-app>.up.railway.app
WEBHOOK_URL=https://<your-app>.up.railway.app
