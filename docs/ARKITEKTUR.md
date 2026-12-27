# Arkitekturdokumentation - Bokningsportalen

## 1. Projektöversikt och syfte

**Bokningsportalen** är ett webbaserat bokningssystem för delade lokaler och utrustning (t.ex. mötesrum och 3D-skrivare). Systemet är byggt som ett ensamarbete och kombinerar kraven för två kurser på VG-nivå:

- **DevSecOps:** Fokus på åtkomstkontroll i backend (RBAC och IDOR-skydd), automatiska enhets- och säkerhetstester, beroende- och containerskanning i CI, non-root-containrar och tydlig felhantering/loggning.
- **Cloud Native Computing (Inlämningsuppgift #2, Alternativ 2):** Fokus på två separata backend-tjänster i olika språk (Go och Python), två olika databastyper (MongoDB och PostgreSQL), fristående frontend, CI/CD mot container registry, drift i eget Kubernetes-kluster med Ingress och DNS-subdomäner samt schemalagd databasbackup till S3-lagring (Backblaze B2).

All data i systemet är helt påhittad testdata. Inga riktiga personuppgifter lagras.

### Repositories (GitHub)

Koden är uppdelad i fyra separata repositories under `https://github.com/KZTP47/`:

| Repository | Teknik | Ansvar |
|---|---|---|
| `resource-service` | Go + MongoDB 7 | CRUD-API för bokningsbara resurser (lokaler och utrustning) |
| `booking-service` | Python (FastAPI) + PostgreSQL 16 | CRUD-API för bokningar med ägarskapskontroll |
| `frontend` | React + TypeScript + Vite (Nginx) | Fristående SPA-webbgränssnitt som anropar båda API:erna |
| `infra` | Docker Compose, Kubernetes YAML | Lokal testmiljö, Kubernetes-manifest, Ingress, S3-backup och dokumentation |

---

## 2. Systemarkitektur

Systemet består av en fristående frontend, två oberoende mikrotjänster med varsin databas, en extern inloggningstjänst (Auth0) och en schemalagd backup till Backblaze B2. All trafik in i Kubernetes-klustret styrs av en Nginx Ingress Controller baserat på DNS-subdomäner.

```mermaid
flowchart TB
    Browser["Webbläsare (Användare)"]
    Auth0["Auth0 EU-tenant (OIDC / RS256 JWT / JWKS)"]
    Ingress["F5 NGINX Ingress Controller + cert-manager (HTTPS)"]

    subgraph K8s["Kubernetes Namespace: bokningsportalen"]
        FE["frontend (React SPA / nginx-unprivileged :8080)"]
        RS["resource-service (Go :8081)"]
        BS["booking-service (Python FastAPI :8082)"]
        Mongo["MongoDB 7 (PVC :27017)"]
        PG["PostgreSQL 16 (PVC :5432)"]
        Cron["CronJob postgres-backup-s3 (03:00)"]
    end

    B2["Backblaze B2 S3 (bokningsportalen-backup-kztp47)"]

    Browser -- "Loggar in och får JWT" --> Auth0
    Browser -- "app.13.63.205.10.nip.io" --> Ingress
    Browser -- "resources.13.63.205.10.nip.io + Bearer JWT" --> Ingress
    Browser -- "bookings.13.63.205.10.nip.io + Bearer JWT" --> Ingress

    Ingress --> FE
    Ingress --> RS
    Ingress --> BS

    RS -. "Verifierar JWT via JWKS" .-> Auth0
    BS -. "Verifierar JWT via JWKS" .-> Auth0

    RS --> Mongo
    BS --> PG
    Cron -- "pg_dump + gzip" --> PG
    Cron -- "aws s3 cp" --> B2
```

---

## 3. Tjänster, datamodeller och teknikval

Att dela upp backend i två små tjänster med olika databastyper uppfyller både kurskravet och ger tydlig separation av ansvar:

| Tjänst | Språk och ramverk | Databas | Varför denna databas? |
|---|---|---|---|
| `resource-service` | Go (`net/http`, `mongo-driver/v2`) | MongoDB 7 (NoSQL) | Dokumentdatabas passar bra för en enkel katalog av lokaler och utrustning med flexibla fält. |
| `booking-service` | Python 3.13 (FastAPI, `psycopg`) | PostgreSQL 16 (SQL) | Relationsdatabas passar strukturerade bokningar med strikta datatyper och tidsintervall. |
| `frontend` | React 19, TypeScript, Vite | Ingen | Körs som en SPA ("headless") helt skild från backend, serveras som statiska filer via `nginx-unprivileged`. |

Bokningstjänsten lagrar endast `resource_id` som en textreferens till resurstjänsten. Det ger lös koppling mellan tjänsterna så att de kan driftsättas, skalas och startas om oberoende av varandra. Båda backend-tjänsterna har en publik hälsokontroll (`GET /health`) som Kubernetes använder för `readinessProbe` och `livenessProbe`.

### Datamodeller

- **Resource (MongoDB, `resources`):** `id` (`_id`), `name`, `type` (`room` eller `equipment`), `description`, `active`.
- **Booking (PostgreSQL, `bookings`):** `id`, `resource_id`, `owner_id` (sätts alltid från JWT `sub` i backend), `owner_label` (påhittat testnamn/e-post), `start_time`, `end_time`, `status` (`active` eller `cancelled`).

### REST-endpoints och åtkomstregler

| Tjänst | Metod och väg | Behörighet | Statuskoder |
|---|---|---|---|
| `resource-service` | `GET /health` | Publik | `200` |
| `resource-service` | `GET /resources`, `GET /resources/{id}` | Inloggad (`member` eller `admin`) | `200`, `401`, `404` |
| `resource-service` | `POST /resources`, `PUT /resources/{id}`, `DELETE /resources/{id}` | Endast `admin` (RBAC) | `200`/`201`/`204`, `400`, `401`, `403`, `404` |
| `booking-service` | `GET /health` | Publik | `200` |
| `booking-service` | `GET /bookings` | `member` ser egna, `admin` ser alla | `200`, `401` |
| `booking-service` | `POST /bookings` | Inloggad (`owner_id` tas från JWT) | `201`, `400`, `401` |
| `booking-service` | `GET /bookings/{id}`, `PUT /bookings/{id}`, `DELETE /bookings/{id}` | Ägaren eller `admin` (IDOR-skydd) | `200`/`204`, `400`, `401`, `403`, `404` |

---

## 4. Säkerhet och DevSecOps

### Autentisering och auktorisering
- **Auth0 (OIDC / RS256 JWT):** Extern EU-tenant (`dev-d0wex667ljj5t46t.eu.auth0.com`) med API audience `https://api.bokningsportalen.local`. En Post-Login Action (`Add roles to token`) lägger in användarens roll (`https://bokningsportalen.local/role`) och e-post (`https://bokningsportalen.local/email`) i tokenet.
- **Backend-verifiering (JWKS):** Eftersom en SPA körs i användarens webbläsare kan man aldrig lita på dolda knappar i frontend. Både Go (`keyfunc/v3` + `golang-jwt/jwt/v5`) och Python (`pyjwt[crypto]` med `PyJWKClient`) hämtar Auth0:s publika nycklar och verifierar signatur, utgivare och målgrupp på varje anrop.
- **RBAC i Go:** Endast användare med rollen `admin` får skapa, ändra eller radera resurser. En vanlig `member` nekas med `403 Forbidden`, och en oinloggad nekas med `401 Unauthorized`.
- **IDOR-skydd i Python:** `BookingCreate`-modellen accepterar aldrig `owner_id` från klienten. Backend sätter alltid ägaren från det verifierade JWT-tokenet. Vid läsning, ändring och radering av en enskild bokning kontrolleras att `booking.owner_id == user.id` eller att `user.role == "admin"`. Annars returneras `403 Forbidden`.

### Övriga säkerhetsåtgärder
- **Skydd mot SQL-injektion:** Alla SQL-frågor i `booking-service/db.py` använder parameteriserade frågor (`%s`) via `psycopg`.
- **CORS-begränsning:** Båda backend-tjänsterna begränsar tillåten frontend-adress via miljövariabeln `CORS_ORIGIN`.
- **Härdade containrar (non-root):**
  - `resource-service`: multi-stage-bygge till `gcr.io/distroless/static-debian12:nonroot` (inget skal, kör ej som root).
  - `booking-service`: `python:3.13-slim` med dedikerad användare `appuser` (numeriskt UID `10001` så att Kubernetes kan verifiera `runAsNonRoot: true`).
  - `frontend`: multi-stage-bygge till `nginxinc/nginx-unprivileged:alpine`.
  - I Kubernetes sätts dessutom `runAsNonRoot: true` och `allowPrivilegeEscalation: false`.
- **Inga hemligheter i Git:** Databaslösenord och Backblaze-nycklar hanteras som lokala `.env`-filer (ignorerade via `.gitignore`) och som Kubernetes `Secret`-objekt i klustret. Backup-bucketen i Backblaze B2 är satt till `Private` med kryptering aktiverad och en nyckel som enbart har åtkomst till just den bucketen.

### Automatiska tester och verklig säkerhetsincident i CI
Båda backend-tjänsterna har enhets- och negativa säkerhetstester som körs helt isolerat med minnes-fallback och test-tokens (`ALLOW_DEV_TOKENS=true` i pytest):
- `resource-service` (`go test`): 5 tester (hälsokontroll, `404`, `401` utan inloggning, `403` när `member` försöker skapa resurs, `201` för `admin`).
- `booking-service` (`pytest`): 5 tester (hälsokontroll, `401` utan inloggning, IDOR-test där `medlem 2` nekas `403` på `medlem 1`:s bokning, `admin`-åtkomst, `400` vid ogiltigt tidsintervall).

**Fångad sårbarhet i CI (`GO-2026-7051`):** När MongoDB-drivrutinen lades till stoppade `govulncheck` i GitHub Actions automatiskt bygget innan containern hann pushas. Skanningen upptäckte sårbarheten `GO-2026-7051` i underpaketet `golang.org/x/net@v0.58.0`. Efter uppgradering till `golang.org/x/net@latest` (v0.64.0+) och `go mod tidy` passerade både `govulncheck` och Trivy utan fel och den nya containern publicerades.

**Fångad sårbarhet i Trivy (`brotli-libs` i `frontend`):** Containerskanningen med Trivy hittade även en kritisk sårbarhet i `brotli-libs` i `frontend`-containern. Detta åtgärdades genom paketuppdatering, varefter bygget, Trivy-skanningen och omrullningen i Kubernetes gick igenom utan fel.

---

## 5. CI/CD-pipeline

Varje applikationsrepo (`resource-service`, `booking-service` och `frontend`) har en egen GitHub Actions-pipeline i `.github/workflows/ci.yml`. Flödet följer principen att inget får paketeras eller publiceras om tester eller beroendeskanning misslyckas:

```mermaid
flowchart LR
    Push["git push till main"] --> Check["Kompilering / Linting"]
    Check --> Test["Enhets- och säkerhetstester"]
    Test --> DepScan["Beroendeskanning (govulncheck / pip-audit / npm audit)"]
    DepScan --> Build["Docker build och push till GHCR"]
    Build --> Trivy["Containerskanning med Trivy (CRITICAL)"]
    Trivy --> Deploy["Deploy i Kubernetes (kubectl rollout restart)"]
```

- **Publicerade container-images (GHCR):**
  - `ghcr.io/kztp47/resource-service:latest` (och `:${github.sha}`)
  - `ghcr.io/kztp47/booking-service:latest` (och `:${github.sha}`)
  - `ghcr.io/kztp47/frontend:latest` (och `:${github.sha}`)
- **Trivy containerskanning:** Samtliga tre pipelines skannar den byggda imagen efter kritiska, åtgärdbara sårbarheter (`severity: CRITICAL`, `ignore-unfixed: true`, `exit-code: "1"`).

---

## 6. Drift, lokal testmiljö och S3-backup

### Lokal testmiljö med Docker Compose
I repot `infra` finns `docker-compose.yml` och `.env.example` som startar alla fem containrar (MongoDB, PostgreSQL, Go, Python och React) tillsammans:

```powershell
Copy-Item .env.example .env
# Byt ut lösenorden i .env innan start
docker compose up
```

### Drift i Kubernetes
Manifesten ligger i `infra/k8s/` och skapar ett eget namespace (`bokningsportalen`):

- `00-namespace-and-dbs.yaml`: Namespace, PersistentVolumeClaims (1Gi vardera), Deployments och Services för MongoDB 7 och PostgreSQL 16.
- `10-apps.yaml`: Deployments och Services för `resource-service`, `booking-service` och `frontend` (med `readinessProbe`, `livenessProbe` och `securityContext`).
- `20-ingress.yaml`: Ingress-regler för subdomänerna `app.`, `resources.` och `bookings.`.
- `30-backup-cronjob.yaml`: Schemalagt `CronJob` som körs varje natt kl. `03:00`.

Skapa hemligheter i klustret och applicera manifesten (lägg aldrig lösenord i Git):

```bash
kubectl apply -f k8s/00-namespace-and-dbs.yaml

kubectl -n bokningsportalen create secret generic db-secrets \
  --from-literal=MONGO_USER=appuser \
  --from-literal=MONGO_PASSWORD=DITT_LOSEN \
  --from-literal=POSTGRES_USER=appuser \
  --from-literal=POSTGRES_PASSWORD=DITT_LOSEN

kubectl -n bokningsportalen create secret generic app-secrets \
  --from-literal=MONGO_URI="mongodb://appuser:DITT_LOSEN@mongo:27017/?authSource=admin" \
  --from-literal=DATABASE_URL="postgresql://appuser:DITT_LOSEN@postgres:5432/bookings"

kubectl apply -f k8s/10-apps.yaml
kubectl apply -f k8s/20-ingress.yaml
```

För att rulla ut en ny containerversion från GHCR:

```bash
kubectl -n bokningsportalen rollout restart deployment resource-service
kubectl -n bokningsportalen rollout restart deployment booking-service
kubectl -n bokningsportalen rollout restart deployment frontend
```

### Schemalagd databasbackup till Backblaze B2 (S3)
Backupen lagras i en privat, krypterad Backblaze B2-bucket i EU:
- **Bucket:** `bokningsportalen-backup-kztp47`
- **Endpoint:** `https://s3.eu-central-003.backblazeb2.com`
- **Schema:** Dagligen kl. `03:00` (`0 3 * * *`) körs `pg_dump | gzip` och filen laddas upp till `s3://bokningsportalen-backup-kztp47/postgres/bookings-<tid>.sql.gz`.

Skapa backup-hemligheten, aktivera CronJob och testkör en manuell backup:

```bash
kubectl -n bokningsportalen create secret generic backup-secrets \
  --from-literal=AWS_ACCESS_KEY_ID=DIN_B2_KEY_ID \
  --from-literal=AWS_SECRET_ACCESS_KEY=DIN_B2_APP_KEY \
  --from-literal=S3_ENDPOINT=https://s3.eu-central-003.backblazeb2.com \
  --from-literal=S3_BUCKET=bokningsportalen-backup-kztp47

kubectl apply -f k8s/30-backup-cronjob.yaml
kubectl -n bokningsportalen create job --from=cronjob/postgres-backup-s3 manual-backup-1
```

---

## 7. Driftsatt miljö och verifiering i Stockholm

Vi använder en EC2-instans av typen `t3.small` i AWS Stockholm (`eu-north-1`). Noden kör Ubuntu Server 24.04 LTS på x86 med 2 vCPU, 2 GiB RAM, 2 GiB swap och en krypterad gp3-volym på 20 GiB. Kubelet använder `LimitedSwap`. Vi har angett minnesbehov per container och satt MongoDB:s WiredTiger-cache till 0,25 GiB.

K3s `v1.37.4+k3s1` körs med `--disable=traefik --secrets-encryption`. F5 NGINX Ingress Controller använder klassen `nginx` och tar emot trafik på port 80 och 443 via ServiceLB. `cert-manager` version `v1.22.0` hämtar ett gemensamt certifikat från Let's Encrypt genom `ClusterIssuer` `letsencrypt-prod` och HTTP-01.

| Tjänst | Extern adress | Internt mål |
|---|---|---|
| React | https://app.13.63.205.10.nip.io | `frontend` på port `8080` |
| Go | https://resources.13.63.205.10.nip.io/health | `resource-service` på port `8081` |
| FastAPI | https://bookings.13.63.205.10.nip.io/health | `booking-service` på port `8082` |

Alla tre värdnamn pekar via `nip.io` på samma Elastic IP, `13.63.205.10`. Om adressen byts behöver vi uppdatera Ingress, båda API-tjänsternas `CORS_ORIGIN`, frontendens byggargument i GitHub Actions och adresserna i Auth0. Frontend behöver då byggas om.

### Verifiering 2026-12-27

Vi jämförde alla fem befintliga bokningar och PostgreSQL:s ID-sekvens med källan. Båda MongoDB-dokumenten matchade också. `mongo-pvc` och `postgres-pvc` var `Bound` med 1 GiB vardera.

Alla tre värdnamn gav HTTP 301 till HTTPS. Det gemensamma certifikatet är giltigt till 27 mars 2027 och cert-manager planerar förnyelse den 25 februari 2027.

Alla fem poddar var `1/1 Ready`. Frontend och båda hälsokontrollerna svarade med HTTP 200. Utan token svarade `/resources` och `/bookings` med 401. Vid CORS-kontrollen tillät båda API:erna `https://app.13.63.205.10.nip.io`. Auth0 har både den adressen och `http://localhost:5173` för inloggning, utloggning och tillåtna webborigin.

Vi loggade in med administratörsrollen och bokade 3D-skrivare 1. Efter följande omstart fick båda tjänsterna nya poddar.

```bash
kubectl -n bokningsportalen rollout restart deployment resource-service booking-service
kubectl -n bokningsportalen rollout status deployment/resource-service
kubectl -n bokningsportalen rollout status deployment/booking-service
```

Bokning 8 fanns kvar efter en ny inloggning. PostgreSQL bekräftade sex bokningar totalt och status `active` för bokning 8 på resurs 2.

Kubernetes kör `postgres-backup-s3` klockan 03.00 i `Europe/Stockholm`. En manuell körning från samma CronJob skickade `bookings-20261227-163912.sql.gz` till privat lagring i Backblaze B2 via S3. Vi hämtade filen, verifierade gzip och återställde den i en separat PostgreSQL 16-instans utan extern databasport. Testet `restore-check-aws` bekräftade sex bokningar, inklusive aktiv bokning 8.

### Begränsningar

Kursmiljön körs på AWS Free Plan och stängs när krediterna eller planens giltighetstid tar slut. De lokala volymerna bevarar data när poddar startar om. Båda volymerna ligger på samma nod, så ett nodhaveri kan påverka hela tjänsten. Den schemalagda säkerhetskopian omfattar bara PostgreSQL. MongoDB behöver säkerhetskopieras separat före avveckling.
