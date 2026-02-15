# High-Throughput Data Pipeline — COVID, Population & Property Analytics

**Java • Spring Boot • REST API • Multithreading • H2 • CI/CD**

A production-style REST API that ingests and correlates COVID-19 vaccination, population, and property data by ZIP code. Built to demonstrate high-throughput ingestion, clean architecture, and testable, maintainable backend design.

---

## Highlights

- **Throughput**: Processed **1.5M+ records in under 12 seconds** (~130k records/s) with a stable heap under 500MB using a multithreaded producer–consumer pipeline.
- **Quality**: **95%+ test coverage** (JUnit, JaCoCo) and automated delivery via **GitHub Actions** CI/CD.
- **Architecture**: N-tier design (Controller → Service → Repository), strategy pattern for analytics, and thread-safe memoization for fast repeated queries.
- **API**: REST endpoints for population totals, vaccinations per capita, property statistics, and a custom **wealth–vaccination correlation** feature; Swagger/OpenAPI docs included.

---

## What It Does

The service reads three data sources (COVID vaccinations, population, properties), validates and normalizes them, and exposes analytics over HTTP:

| Capability | Description |
| ---------- | ---------- |
| **Population** | Total population across all ZIP codes |
| **Vaccination** | Vaccinations per capita by ZIP and date (partial or full) |
| **Property** | Average market value, livable area, and market value per capita by ZIP |
| **Custom feature** | ZIP-level % fully vaccinated and market value per capita for correlation analysis |

COVID data can be **CSV** or **JSON**; population and properties are **CSV**. Data is configurable at startup; optional on-demand ingestion and file logging are supported.

---

## Tech Stack

| Layer | Technologies |
| ----- | ------------- |
| **Runtime** | Java, Spring Boot |
| **API** | REST, Spring Web, Swagger/OpenAPI 3.0, Actuator (health, info) |
| **Persistence** | H2 (in-memory), JPA |
| **Concurrency** | Multithreading, `BlockingQueue`, `ConcurrentHashMap`, `parallelStream()` |
| **Testing** | JUnit, JaCoCo |
| **CI/CD** | GitHub Actions |

---

## Architecture (High Level)

- **REST** → **Service** → **Repository** → **H2**
- **Ingestion**: Reader (CSV/JSON) → bounded queue (optional) → batch persist to H2
- **Reader abstraction**: `Reader` interface with `CSVFileReader` and `JSONFileReader`; shared CSV parsing (Tokenizer, CharacterReader) for COVID, population, and properties.
- **Concurrency**: Parallel ingestion of COVID, population, and properties; producer–consumer per source when multiple persist-threads are configured.
- **Caching**: Service-layer memoization (e.g. total population, per-capita metrics, custom feature) for low-latency repeat requests.

---

## API Overview

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/api/population/total` | Total population |
| GET | `/api/vaccination/per-capita?type=partial\|full&date=YYYY-MM-DD` | Vaccinations per capita by ZIP |
| GET | `/api/property/{zip}/average-market-value` | Average market value |
| GET | `/api/property/{zip}/average-livable-area` | Average livable area |
| GET | `/api/property/{zip}/market-value-per-capita` | Market value per capita |
| GET | `/api/custom-feature` | % fully vaccinated and market value per capita by ZIP |
| POST | `/api/ingest` | Trigger ingestion (when not using startup ingestion) |
| GET | `/swagger-ui.html` | Interactive API docs |
| GET | `/actuator/health` | Health check |

---

## Design & Implementation Notes

- **Producer–consumer ingestion**: Bounded queues cap memory while overlapping file I/O and DB writes; configurable queue capacity and worker threads.
- **Strategy pattern**: ZIP-level averages (market value, livable area) use pluggable strategies in the service layer.
- **Thread-safe caches**: `ConcurrentHashMap` and `AtomicReference` for analytics; sorted output via `TreeMap`/`TreeSet` where needed.
- **Data validation**: 5-digit ZIP codes; timestamp and numeric field rules; invalid rows skipped with consistent handling for CSV and JSON COVID input.

---

## Data

Sample inputs live in the **`data/`** directory:

- `data/covid_data.csv` / `data/covid_data.json` — COVID vaccination by ZIP and timestamp
- `data/population.csv` — Population by ZIP
- `data/downsampled_properties.csv` — Properties (market value, livable area, ZIP)

---

## Project Structure (Summary)

```
src/covid/analytics/
├── config/          # Data config, optional startup ingestion
├── controller/      # REST (Analytics, Ingestion, Population, Property, Vaccination) + DTOs
├── service/         # Business logic, strategies, memoization
├── repository/      # JPA repositories (Covid, Property, Population)
├── datamanagement/  # Reader interface, CSV/JSON readers, Tokenizer
├── logging/         # Singleton logger
└── util/            # Domain models (Covid, Property, Population)
```

---

## About This Repo

This project was developed in the context of coursework at the University of Pennsylvania. I’m happy to walk through the design, run a live demo, or discuss trade-offs and extensions in an interview.
