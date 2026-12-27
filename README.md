# Bokningsportalen - Infrastruktur

Det här repot samlar allt som behövs för att köra, driftsätta och säkerhetskopiera **Bokningsportalen** (React + Go/MongoDB + Python/PostgreSQL + Auth0).

## Innehåll

- `docker-compose.yml` - startar hela systemet (2 databaser + 3 appar) lokalt för testning.
- `.env.example` - mall för lokala lösenord (kopiera till `.env`, som aldrig pushas till Git).
- `k8s/00-namespace-and-dbs.yaml` - namespace `bokningsportalen`, lagring (PVC) och databaser (MongoDB 7 + PostgreSQL 16).
- `k8s/10-apps.yaml` - Deployments och Services för `resource-service`, `booking-service` och `frontend` från GHCR.
- `k8s/20-ingress.yaml` - Ingress-regler för subdomäner (`app.`, `resources.`, `bookings.`).
- `k8s/30-backup-cronjob.yaml` - nattlig databasbackup av PostgreSQL till Backblaze B2 (S3).
- [docs/ARKITEKTUR.md](docs/ARKITEKTUR.md) - fullständig arkitekturdokumentation med diagram, säkerhetslösningar och driftguide.

## Driftsatt demo (HTTPS)

- Frontend (React): https://app.158.179.204.250.nip.io
- Resource Service (Go, hälsokontroll): https://resources.158.179.204.250.nip.io/health
- Booking Service (FastAPI, hälsokontroll): https://bookings.158.179.204.250.nip.io/health

## Övriga repositories

- `resource-service`: https://github.com/KZTP47/resource-service
- `booking-service`: https://github.com/KZTP47/booking-service
- `frontend`: https://github.com/KZTP47/frontend
