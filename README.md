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

Tjänsterna körs i ett K3s-kluster på AWS EC2 i Stockholm (eu-north-1). En t3.small med 2 vCPU och 2 GiB RAM har en krypterad gp3-volym på 20 GiB och 2 GiB swap. Alla tre adresser går till samma Elastic IP via F5 NGINX Ingress Controller. [Drift och verifiering](docs/ARKITEKTUR.md#7-driftsatt-miljö-och-verifiering-i-stockholm) beskriver tester och begränsningar i kursmiljön.

- Frontend (React): https://app.13.63.205.10.nip.io
- Resource Service (Go, hälsokontroll): https://resources.13.63.205.10.nip.io/health
- Booking Service (FastAPI, hälsokontroll): https://bookings.13.63.205.10.nip.io/health

## Övriga repositories

- `resource-service`: https://github.com/KZTP47/resource-service
- `booking-service`: https://github.com/KZTP47/booking-service
- `frontend`: https://github.com/KZTP47/frontend
