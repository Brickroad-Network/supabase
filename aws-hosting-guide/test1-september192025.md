

34.207.148.244


# Strong secrets
JWT_SECRET=$(openssl rand -hex 20)                  # 40-char HS256 secret
POSTGRES_PASSWORD=$(openssl rand -base64 32)
DASHBOARD_PASSWORD=$(openssl rand -base64 24)
DASHBOARD_USERNAME="supabase"                       # change if desired
POOLER_TENANT_ID=$(tr -dc 'a-z0-9' </dev/urandom | head -c 12)
SITE_URL="34.207.148.244:8000"                  # set your real domain or http://YOUR_IP:8000 temporarily

echo "JWT_SECRET=$JWT_SECRET"
echo "POSTGRES_PASSWORD=$POSTGRES_PASSWORD"
echo "DASHBOARD_PASSWORD=$DASHBOARD_PASSWORD"
echo "POOLER_TENANT_ID=$POOLER_TENANT_ID"
echo "SITE_URL=$SITE_URL"



----
echo "JWT_SECRET=$JWT_SECRET"
echo "POSTGRES_PASSWORD=$POSTGRES_PASSWORD"
echo "DASHBOARD_PASSWORD=$DASHBOARD_PASSWORD"
echo "POOLER_TENANT_ID=$POOLER_TENANT_ID"
echo "SITE_URL=$SITE_URL"
JWT_SECRET=e798a00ec2f876aec17bed9e4ebcbd2fccc559c3
POSTGRES_PASSWORD=x8t75AF1flWC9oIntNEAZS4uSBEAaH/v4OKdks4wi78=
DASHBOARD_PASSWORD=gOyVv6k9se2GX+0wJzBQBQmtRO6BrDtY
POOLER_TENANT_ID=gg3do0d380qs
SITE_URL=34.207.148.244:8000


----

ubuntu@ip-172-31-21-252:~/supabase-project$ # Use a throwaway Node container to mint HS256 JWTs with role claims
docker run --rm -e SECRET="$JWT_SECRET" node:20-alpine sh -lc \
"npm -s add jsonwebtoken >/dev/null 2>&1 && node -e \"
const jwt=require('jsonwebtoken'); const s=process.env.SECRET;
console.log('ANON_KEY='+jwt.sign({role:'anon'},s,{noTimestamp:true}));
console.log('SERVICE_ROLE_KEY='+jwt.sign({role:'service_role'},s,{noTimestamp:true}));
\""
Unable to find image 'node:20-alpine' locally
20-alpine: Pulling from library/node
9824c27679d3: Pull complete 
c88300f8759a: Pull complete 
fd345d7e43c5: Pull complete 
0de821d16564: Pull complete 
Digest: sha256:eabac870db94f7342d6c33560d6613f188bbcf4bbe1f4eb47d5e2a08e1a37722
Status: Downloaded newer image for node:20-alpine


----

ubuntu@ip-172-31-21-252:~/supabase-project$ make_jwt() {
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

echo "ANON_KEY=$ANON_KEY"
echo "SERVICE_ROLE_KEY=$SERVICE_ROLE_KEY"
ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiYW5vbiJ9.LfblORDU-um6ioVJC6KWAkRg5zsg5KnyK-dx643gvtU
SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoic2VydmljZV9yb2xlIn0.KjObarf-wyg2fYOTrLBp0YJPOhsLMuGlQn5l7gNo7fY