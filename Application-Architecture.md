# Cloud‑Native Application & Kubernetes Architecture

**Scope:** Application + Kubernetes only. A single **central Postgres** (optionally with PostGIS) where each microservice writes only to **its own tables** (or schema). Two microservices: **Weather** and **Geographical Area (Geo)**. No Terraform/Ansible/ArgoCD content in this document.

---

## 1) High‑Level Overview

**Core components:**

* **Postgres (central DBMS):** single instance in‑cluster. Optional **PostGIS** extension for geospatial features.
* **Weather microservice**

  * `weather-api` (Deployment)
  * `weather-bootstrap` (initContainer)
  * `weather-daily-sync` (CronJob)
* **Geo microservice** (single service that covers 4 user stories)

  * `geo-api` (Deployment)

**Kubernetes primitives across services:**

* **Deployments** with readiness/liveness probes and **HPA** (CPU-based) for elasticity.
* **ConfigMaps** (non-secret config) and **Secrets** (DB DSN/credentials).
* **ServiceAccounts** with least privilege.
* **NetworkPolicies** permitting only service→Postgres traffic.
* Optional **PodDisruptionBudget** for APIs.

---

## 2) Central Postgres

**Ownership model:** one DB, **per‑service ownership** of tables (recommended: per‑service **schemas** `weather`, `geo`). Grant each service role only its own schema.

**Recommended extensions:**

* `CREATE EXTENSION IF NOT EXISTS postgis;` (enables spatial types, indexes, and functions for Geo).

---

## 3) Weather Microservice

### 3.1 Components

* **Deployment: `weather-api`**

  * Exposes REST endpoints; loads an **out‑of‑bounds trained model** from a local path.
  * Reads observational data; may write inferred forecasts to `weather.forecast`.
* **initContainer: `weather-bootstrap`**

  * Creates tables (idempotent) and bulk‑loads **historical weather data**.
  * Optionally downloads/places the model artifact into a shared volume (`/model`).
* **CronJob: `weather-daily-sync`**

  * Runs once per day; pulls deltas since `last_sync` and upserts hourly/daily tables.

### 3.2 API Surface (examples)

* `GET /weather/forecast?lat=&lng=&date=` → run inference + persist to `weather.forecast` (with `model_version`).
* `GET /weather/history?lat=&lng=&from=&to=` → query nearest station(s) and return aggregated history.

### 3.3 Data Flow

1. **Bootstrap**: initContainer creates tables and loads historical CSV/Parquet via `COPY`.
2. **Daily update**: CronJob fetches new observations and upserts.
3. **Serving**: API receives request → loads model → fetches recent context from DB → runs inference → returns JSON (optionally writes to `weather.forecast`).

---

## 4) Geographical Area Microservice

### 4.1 One service vs. four

Start with a **single `geo-api`** covering all four user stories. Rationale:

* All stories are **geospatial lookups** over layers with shared indexing and ingestion.
* Simpler ops: fewer pods, connections, and release artifacts.
* You can **split later** if one story needs a different update cadence, provider, or resource profile (e.g., heavy raster analysis).

### 4.2 User Stories → Endpoints & Query Sketches

1. **Strominfrastruktur am Ort (Leitungen/Substation & Entfernung)**

   * `GET /geo/power?lat=&lng=&radius=1000`
   * Find nearest substation and lines; include distances.

   ```sql
   WITH p AS (
     SELECT ST_SetSRID(ST_Point(:lng, :lat), 4326) AS pt
   )
   SELECT s.id, s.name,
          ST_Distance(s.geom, p.pt)::NUMERIC AS dist_m
   FROM geo.substations s, p
   ORDER BY s.geom <-> p.pt
   LIMIT 1;

   SELECT l.id, l.name, l.voltage_kv
   FROM geo.power_lines l, p
   WHERE ST_DWithin(l.geom, p.pt, :radius_m);
   ```

2. **Naturschutzgebiet prüfen**

   * `GET /geo/protection?polygon=WKT|GeoJSON`

   ```sql
   SELECT id, designation
   FROM geo.protected_areas
   WHERE ST_Intersects(geom, ST_GeomFromText(:wkt, 4326));
   ```

3. **Bewaldung prüfen (Überlappung/Prozentsatz)**

   * `GET /geo/forest?polygon=WKT|GeoJSON`

   ```sql
   WITH p AS (
     SELECT ST_GeomFromText(:wkt, 4326) AS geom
   )
   SELECT 100 * ST_Area(ST_Intersection(f.geom, p.geom)) / ST_Area(p.geom) AS pct
   FROM geo.forest_cover f, p
   WHERE ST_Intersects(f.geom, p.geom);
   ```

4. **Bebauung / Abstand zu Wohnbebauung**

   * `GET /geo/builtup?polygon=WKT|GeoJSON`
   * `GET /geo/residential-distance?lat=&lng=`

   ```sql
   -- Overlap with buildings
   SELECT id, type
   FROM geo.buildings
   WHERE ST_Intersects(geom, ST_GeomFromText(:wkt, 4326));

   -- Nearest residential building distance
   WITH p AS (
     SELECT ST_SetSRID(ST_Point(:lng, :lat), 4326) AS pt
   )
   SELECT b.id, b.type, ST_Distance(b.geom, p.pt)::NUMERIC AS dist_m
   FROM geo.buildings b, p
   WHERE b.type = 'residential'
   ORDER BY b.geom <-> p.pt
   LIMIT 1;
   ```

---

## 5) Cross‑Cutting Concerns

**ServiceAccounts & RBAC**

* Create `weather` and `geo` ServiceAccounts; grant minimal rights.

**Secrets & Config**

* `Secret db` with `dsn` key (e.g., `postgres://user:pass@postgres:5432/appdb`).
* Optionally rotate creds per service with distinct DB roles.

**NetworkPolicy (example)**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-svc-to-postgres, namespace: planner }
spec:
  podSelector:
    matchLabels: { app: postgres }
  ingress:
  - from:
    - podSelector: { matchLabels: { app: weather-api } }
    - podSelector: { matchLabels: { app: geo-api } }
    ports:
    - protocol: TCP
      port: 5432
  policyTypes: [ Ingress ]
```

**Probes & Health**

* `/healthz` (liveness) and `/readyz` (readiness) on both APIs.

**Resource Requests/Limits**

* Set conservative defaults (e.g., API requests `200m/256Mi`, limits `1CPU/512Mi`) and tune from metrics.

**Observability (lightweight)**

* Expose Prometheus metrics at `/metrics` from each API (request latency, error rate, DB time).
* Log slow queries in Postgres (e.g., `log_min_duration_statement=200ms`).

**Data Governance**

* Record data source + `last_sync` in side tables to support reproducibility.
* For forecasts, store `model_version` alongside outputs.

---

## 6) Elasticity & Demo Plan (minimal)

* Enable **HPA** on `weather-api` and `geo-api` based on CPU utilization.
* Run a simple load test against `/weather/forecast` to demonstrate scale‑out (e.g., replicas increase from 1→N, p95 latency stabilizes).

---

## 7) When to Split Geo into Multiple Services

* A user story requires:

  * Different **update cadence** (e.g., protected areas weekly vs. buildings daily),
  * Different **providers/pipelines**, or
  * Heavy, distinct **compute** (e.g., raster/DEM analysis).
* If so, extract that capability into its own microservice without changing the others.

---

## 8) Appendix: Postgres in Kubernetes (brief)

* **StatefulSet** for Postgres with a `ClusterIP` Service.
* Mount a PVC for data; use an init script/Job once to `CREATE EXTENSION postgis;` if needed.
* Ensure only in‑cluster access via NetworkPolicy; expose outside the cluster only if absolutely necessary.

```yaml
apiVersion: v1
kind: Service
metadata: { name: postgres, namespace: planner }
spec:
  selector: { app: postgres }
  ports: [{ port: 5432, targetPort: 5432 }]
  type: ClusterIP
```

---

### TL;DR

* **One central Postgres**, per‑service table (schema) ownership.
* **Weather**: Deployment + initContainer + daily CronJob; API does inference using a pre‑trained model.
* **Geo**: single API covering 4 user stories using PostGIS queries.
* **K8s**: probes, HPAs, Secrets/Config, NetworkPolicy. Simple, elastic, and ready to demo.
