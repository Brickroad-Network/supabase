## Supabase Self‑Hosting on AWS EC2 (Runbook)

This runbook documents how we deployed the Supabase Docker stack on an AWS EC2 instance, secured it, and wired supporting services. It includes: EC2 provisioning, Security Group rules, GitHub access for a private repo, secrets/keys generation, environment configuration, startup, DNS/TLS options, SMTP (SES), optional S3 storage backend, and update/backup guidance.

Reference: Supabase Self‑Hosting with Docker → Securing your services: `https://supabase.com/docs/guides/self-hosting/docker#securing-your-services`

---

### 1) Prerequisites
- AWS account with permissions to manage EC2, IAM, Route53, ACM, ALB, and SES
- A domain managed in Route53 (for HTTPS)
- An Ubuntu 22.04 LTS AMI (recommended)
- Your admin IP/CIDR for SSH

---

### 2) Provision EC2 and Security Groups

Instance
- Type: t3.small (2 GB) minimum to start; scale as needed
- Disk: 50–100 GB gp3 EBS
- OS: Ubuntu 22.04 LTS

Security Group patterns (pick one)
- Direct exposure (dev/temporary)
  - Inbound: TCP 22 from your IP; TCP 8000 from your IPs only
  - Do not expose 5432/6543 publicly
  - Outbound: allow all (or at least TCP 80/443, UDP/TCP 53, UDP 123, TCP 587)
- ALB + ACM (recommended production)
  - ALB SG: inbound 80/443 from 0.0.0.0/0; outbound to EC2 SG
  - EC2 SG: inbound 8000 from ALB SG, 22 from your IP; no public inbound 8000/5432/6543
  - Route53 A/ALIAS → ALB; ACM cert attached to ALB (443)
- Nginx on instance (TLS locally)
  - EC2 SG: inbound 80/443 from 0.0.0.0/0; 22 from your IP; no public inbound 8000

Keep Postgres (5432) and pooler (6543) private in all cases.

---

### 3) Configure EC2 access to private GitHub repo

Option A — Deploy Key (per‑repo, recommended)
1. On EC2:
   - `ssh-keygen -t ed25519 -C "ec2-deploy-your-repo" -f ~/.ssh/github-ec2-deploy-key -N ""`
   - `chmod 700 ~/.ssh && chmod 600 ~/.ssh/github-ec2-deploy-key`
2. Copy public key: `cat ~/.ssh/github-ec2-deploy-key.pub`
3. In GitHub → Repo → Settings → Deploy keys → Add deploy key (paste), enable write only if needed.
4. SSH config:
   ```
   Host github.com
     HostName github.com
     User git
     IdentityFile ~/.ssh/github-ec2-deploy-key
     IdentitiesOnly yes
     PubkeyAcceptedKeyTypes ssh-ed25519
   ```
   And pin host: `ssh-keyscan -t rsa,ecdsa,ed25519 github.com >> ~/.ssh/known_hosts`
5. Test: `ssh -T git@github.com` → expect auth success banner; then `git clone git@github.com:ORG/REPO.git`

Option B — Machine user + PAT (multi‑repo)
- Create a dedicated GitHub user with least‑privilege repo access, generate a fine‑grained PAT, and use HTTPS clones. Prefer storing the PAT in AWS Secrets Manager.

Option C — GitHub App
- Best for many repos/teams; exchange app key for short‑lived installation tokens at runtime.

---

### 4) Install Docker Engine and compose plugin (on EC2)
```
sudo apt-get update -y
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
docker version && docker compose version
```

---

### 5) Get Supabase docker files
```
mkdir -p ~/supabase-project
cd ~
git clone --depth 1 https://github.com/supabase/supabase
cp -rf supabase/docker/* ~/supabase-project
cp supabase/docker/.env.example ~/supabase-project/.env
cd ~/supabase-project
```

If using rootless Docker, set `DOCKER_SOCKET_LOCATION` in `.env` appropriately.

---

### 6) Generate secrets and API keys

Create strong values:
```
JWT_SECRET=$(openssl rand -hex 20)      # 40-char secret
POSTGRES_PASSWORD=$(openssl rand -base64 32)
DASHBOARD_PASSWORD=$(openssl rand -base64 24)
DASHBOARD_USERNAME="supabase"          # change as desired
POOLER_TENANT_ID=$(tr -dc 'a-z0-9' </dev/urandom | head -c 12)
SITE_URL="https://your-domain.com"     # or http://IP:8000 temporarily
```

Sanity-check your JWT secret (avoid trailing newline):
```
echo "$JWT_SECRET" | wc -c   # expect 41 (40 chars + newline)
JWT_SECRET=$(printf "%s" "$JWT_SECRET")
```

Generate anon/service_role JWTs (HS256) using the same `JWT_SECRET`:

Method A — OpenSSL only
```
sudo apt-get install -y jq
JWT_SECRET=$(printf "%s" "$JWT_SECRET")
make_jwt() {
  local role="$1"
  local header='{"alg":"HS256","typ":"JWT"}'
  local payload=$(jq -c --arg role "$role" -n '{role:$role}')
  local h64=$(printf '%s' "$header" | openssl base64 -A | tr '+/' '-_' | tr -d '=')
  local p64=$(printf '%s' "$payload" | openssl base64 -A | tr '+/' '-_' | tr -d '=')
  local sig=$(printf '%s.%s' "$h64" "$p64" | openssl dgst -sha256 -hmac "$JWT_SECRET" -binary | openssl base64 -A | tr '+/' '-_' | tr -d '=')
  printf '%s.%s.%s\n' "$h64" "$p64" "$sig"
}
ANON_KEY=$(make_jwt anon)
SERVICE_ROLE_KEY=$(make_jwt service_role)
```

Method B — Throwaway Node container
```
docker run --rm -e SECRET="$JWT_SECRET" node:20-alpine sh -lc 'npm -s add jsonwebtoken >/dev/null 2>&1 && node -e "const jwt=require(\"jsonwebtoken\"); const s=process.env.SECRET; console.log(\"ANON_KEY=\"+jwt.sign({role:\"anon\"},s,{noTimestamp:true})); console.log(\"SERVICE_ROLE_KEY=\"+jwt.sign({role:\"service_role\"},s,{noTimestamp:true}));"'
```

---

### 7) Populate `.env`
Set or replace the following keys in `~/supabase-project/.env`:
- `ANON_KEY` = generated anon key
- `SERVICE_ROLE_KEY` = generated service role key
- `POSTGRES_PASSWORD` = generated password
- `JWT_SECRET` = the same secret used to generate keys
- `SITE_URL` = your final site URL (HTTPS domain if using TLS)
- `DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD`
- `POOLER_TENANT_ID`
- `SMTP_*` (see SES below)

Command-line population (full example)
```
cd ~/supabase-project

# 1) Paste your generated values here (no quotes unless you need them)
ANON_KEY="paste-anon-key"
SERVICE_ROLE_KEY="paste-service-role-key"
JWT_SECRET="paste-jwt-secret"
POSTGRES_PASSWORD="paste-db-password"
DASHBOARD_USERNAME="supabase"
DASHBOARD_PASSWORD="paste-dashboard-password"
POOLER_TENANT_ID="your-tenant-id"
SITE_URL="https://your-domain.com"

# Optional SMTP (SES)
SMTP_ADMIN_EMAIL="you@your-domain.com"
SMTP_HOST="email-smtp.<region>.amazonaws.com"
SMTP_PORT="587"
SMTP_USER="paste-ses-smtp-username"
SMTP_PASS="paste-ses-smtp-password"
SMTP_SENDER_NAME="Your App"

# 2) Robust upsert function (escapes & in values)
upsert() {
  k="$1"; v="$2"
  v_escaped=$(printf '%s' "$v" | sed -e 's/[&]/\\&/g')
  if grep -q "^${k}=" .env; then
    sed -i "s|^${k}=.*|${k}=${v_escaped}|" .env
  else
    printf '%s\n' "${k}=${v}" >> .env
  fi
}

# 3) Upsert all keys
upsert ANON_KEY "$ANON_KEY"
upsert SERVICE_ROLE_KEY "$SERVICE_ROLE_KEY"
upsert JWT_SECRET "$JWT_SECRET"
upsert POSTGRES_PASSWORD "$POSTGRES_PASSWORD"
upsert DASHBOARD_USERNAME "$DASHBOARD_USERNAME"
upsert DASHBOARD_PASSWORD "$DASHBOARD_PASSWORD"
upsert POOLER_TENANT_ID "$POOLER_TENANT_ID"
upsert SITE_URL "$SITE_URL"

# Optional SMTP
upsert SMTP_ADMIN_EMAIL "$SMTP_ADMIN_EMAIL"
upsert SMTP_HOST "$SMTP_HOST"
upsert SMTP_PORT "$SMTP_PORT"
upsert SMTP_USER "$SMTP_USER"
upsert SMTP_PASS "$SMTP_PASS"
upsert SMTP_SENDER_NAME "$SMTP_SENDER_NAME"

# 4) Verify and apply
grep -E '^(ANON_KEY|SERVICE_ROLE_KEY|JWT_SECRET|POSTGRES_PASSWORD|DASHBOARD_USERNAME|DASHBOARD_PASSWORD|POOLER_TENANT_ID|SITE_URL|SMTP_)' .env
docker compose down && docker compose up -d
```

Per docs, do not use defaults in production. See: `https://supabase.com/docs/guides/self-hosting/docker#securing-your-services`.

---

### 8) Start services and verify
```
docker compose pull
docker compose up -d
docker compose ps  # expect running (healthy)
```
Access Studio via gateway:
- Dev: `http://YOUR_PUBLIC_IP:8000` (basic auth with your dashboard credentials)
- Prod behind TLS: use your HTTPS domain

---

### 9) DNS and TLS

Option A — ALB + ACM (recommended)
- Create ALB with listeners: 80 → redirect to 443; 443 → target group (EC2:8000)
- Attach ACM certificate for your domain to 443
- Route53 A/ALIAS → ALB
- Security Groups: ALB (80/443 public), EC2 (8000 from ALB SG, 22 from your IP)
- Remove any public rule to 8000 on EC2

Option B — Nginx on EC2
- Terminate TLS on 443 and `proxy_pass http://127.0.0.1:8000;`
- Keep 8000 private; EC2 SG allows 80/443 public, 22 from your IP

Update `.env` `SITE_URL=https://your-domain.com` and recreate containers.

---

### 10) SMTP (AWS SES)
Configure in `.env`:
```
SMTP_ADMIN_EMAIL=you@your-domain.com
SMTP_HOST=email-smtp.<region>.amazonaws.com
SMTP_PORT=587
SMTP_USER=<ses-smtp-username>
SMTP_PASS=<ses-smtp-password>
SMTP_SENDER_NAME="Your App"
```
Verify SES domain/identity and production access if required. Restart containers after changes.

---

### 11) Optional: S3 storage backend
Set in `.env` and restart `storage`:
```
STORAGE_BACKEND=s3
GLOBAL_S3_BUCKET=your-bucket
REGION=your-region
# Credentials via:
#   AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY in env, or
#   IAM role on the EC2 instance (preferred)
```
Then: `docker compose restart storage --no-deps`

---

### 12) Lock down networking (summary)
- Public: only 80/443 (or just 443 if using ALB redirect)
- SSH 22: restricted to your admin IP/CIDR
- No public inbound for 8000/5432/6543
- With ALB/Nginx, keep 8000 private; traffic flows via proxy

---

### 13) Updates and maintenance
- Update service versions in `docker-compose.yml` and run:
  - `docker compose pull && docker compose up -d`
- Monitor health: `docker compose ps` and logs as needed

---

### 14) Secrets management and backups
- Store secrets in AWS Secrets Manager or SSM Parameter Store; render to `.env` at boot via systemd/cloud-init
- Backups:
  - EBS snapshots for volume-level backups
  - Database dumps (e.g., nightly `pg_dump`) with retention
  - Test restore procedures regularly

---

### 15) Troubleshooting
- A service shows `created` not `running`: `docker compose start <service>` or recreate all
- `JWT` auth issues: ensure `JWT_SECRET` used to mint `ANON_KEY`/`SERVICE_ROLE_KEY` matches `.env`
- Studio auth: update `DASHBOARD_USERNAME`/`DASHBOARD_PASSWORD` and recreate services
- Realtime noisy logs: tune Postgres `log_min_messages` per docs

---

### 16) References
- Supabase Self‑Hosting with Docker (Securing your services): `https://supabase.com/docs/guides/self-hosting/docker#securing-your-services`


