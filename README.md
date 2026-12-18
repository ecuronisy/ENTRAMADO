# ENTRAMADO (Devccc)

Multi-layer data processing and storage pipeline organized into `layerraw`, `layercurated`, and `layerapp`, backed by MinIO and Docker Compose[cite: 4].

## Repository Structure

- `docker-compose.yml`, `Dockerfile`, `requirements.txt`: Root environment and shared service definitions (e.g., MinIO)[cite: 4].
- `src/`: Shared source files and utilities[cite: 4].
- `layerraw/`: SQL Server delta/full extraction into the `raw` bucket (`csv`)[cite: 4].
- `layercurated/`: Transformation from `raw` to `curated` (`parquet`)[cite: 4].
- `layerapp/`: Loading from `curated` into `app` storage and MongoDB[cite: 4].

## Architecture

```text
[SQL Server]
     |
     v  (delta_extract / full_extract)
[MinIO: raw] (CSV)
     |
     v  (delta_transform / full_transform)
[MinIO: curated] (Parquet)
     |
     v  (delta_load / full_load)
[MinIO: app] + [MongoDB]
```

## layerraw

Extracts deltas from SQL Server into the `raw` bucket in `csv` format using credentials and server settings from a `.env` file.

1. **Create shared network**
   Run `docker network create --driver bridge mrw_default`.
2. **Start MinIO**
   In the main project directory, run `docker compose up` to bring up MinIO.
3. **Run the Pipeline**
   - **First time:** Run `docker compose up --build` inside `layerraw` (disable VPN if required to download dependencies).
   - **Image already built:** Run `docker compose up` using `layerraw/docker-compose.yml`.

### Managing `executionlog.json`

Records the last successful modified timestamp. Update it manually in each layer when reprocessing historical ranges.

### Extraction Scripts

- `delta_extract`: For tables with `fechaUltimaModificacion`; partitions under `YYYY-MM-DD/` and appends `YYYY-MM-DD_HHMMSS` to the CSV filename.
- `full_extract` *(Provisional)*: Full extract for tables without `fechaUltimaModificacion`, using execution date partitioning.

## layercurated

Reads from `raw`, transforms records, and writes to `curated` in `parquet` format.

1. **Run the Pipeline**
   - **First time:** Run `docker compose up --build` inside `layercurated` (disable VPN if needed).
   - **Image already built:** Run `docker compose up` using `layercurated/docker-compose.yml`.

### Transform Scripts

- `delta_transform` *(Provisional)*: Incremental transform using `fechaUltimaModificacion` (`YYYY-MM-DD/` and `YYYY-MM-DD_HHMMSS`).
- `full_transform` *(Provisional)*: Full transform using execution date partitioning.

## layerapp

Reads from `curated`, processes records, and loads them into `app` storage and MongoDB using the connection string from `.env`.

1. **Run the Pipeline**
   - **First time:** Run `docker compose up --build` inside `layerapp` (disable VPN if needed).
   - **Image already built:** Run `docker compose up` using `layerapp/docker-compose.yml`.

### Load Scripts

- `delta_load` *(Provisional)*: Incremental load for tables with `fechaUltimaModificacion` (`YYYY-MM-DD/` and `YYYY-MM-DD_HHMMSS`). *(Verify in code whether output files in `app` are `csv` or `parquet`.)*
- `full_load` *(Provisional)*: Full load for tables without `fechaUltimaModificacion`, using execution date partitioning.
