# Analiza dużych zbiorów danych

Semestr zimowy 2026/2027

Materiały z laboratoriów: notebooki, skrypty i małe pliki przykładowe.

## Zawartość

- `lab_01` — wczytywanie i dzielenie dużych plików (pandas, multiprocessing, filesplit)
- `lab_02` — wprowadzenie do Daska
- `lab_03` — Dask bags, delayed i futures oraz lokalny klaster
- `lab_04` — Dask w Machine Learning (`dask-ml`, `joblib`, `xgboost.dask`)
- `lab_05` — wstęp do Apache Spark / PySpark (lokalnie lub Docker)
- `lab_06` — PySpark DataFrames (CSV, agregacje, Parquet)
- `lab_07` — Delta Lakehouse / medallion (Bronze→Silver), Spark SQL, Time Travel
- `lab_08` — Delta Gold, SCD2, OPTIMIZE/VACUUM, DuckDB
- `lab_09` — Kafka + Structured Streaming → Delta
- `projekt_inspiracje_2026.md` — inspiracje do projektu zaliczeniowego

## Środowiska

Każdy lab ma własny `requirements.txt`. Lab 05 używa **osobnego** venv (Python 3.11), bo PySpark 4 nie idzie dobrze z Pythonem 3.14.

### Laby 1–4 (Dask / pandas) — Python 3.14

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r lab_01/requirements.txt
pip install -r lab_02/requirements.txt
pip install -r lab_03/requirements.txt
pip install -r lab_04/requirements.txt
```

Możesz instalować tylko wybrane laby.

### Lab 5 (PySpark) — Python 3.11 + Java 17/21

```bash
py -3.11 -m venv .venv_spark
.\.venv_spark\Scripts\Activate.ps1
pip install -r lab_05/requirements.txt
```

Szczegóły uruchomienia (lokalnie / Docker): `lab_05/readme.md`.

Lab 6 korzysta z tego samego środowiska. Dodatkowo:

```bash
pip install numpy tqdm
```

Notatnik: `lab_06/02_pyspark_dataframes.ipynb`. Opis: `lab_06/readme.md`.

### Lab 7 (Delta Lake) — to samo `.venv_spark` + delta-spark

```bash
.\.venv_spark\Scripts\Activate.ps1
pip install -r lab_07/requirements_delta.txt
```

Rekomendacja kursu: Codespaces / Docker (`lab_07/docker-compose.yml`).  
Notatnik: `lab_07/01_delta_lakehouse_medallion.ipynb`. Opis: `lab_07/readme.md`.

### Lab 8 (Gold / SCD2 / DuckDB) — to samo środowisko co Lab 7

Notatnik: `lab_08/02_delta_warehouse_scd2_duckdb.ipynb`.  
Ciągłość Silver: `lab_08/bootstrap_silver.py` (wspólny katalog `lakehouse_data/`).  
Opis: `lab_08/readme.md`. Docker: `lab_08/docker-compose.yml` (obraz z Lab 7).

### Lab 9 (Kafka + Structured Streaming) — Docker

```powershell
cd lab_09
docker compose up -d --build
```

Notatnik: `lab_09/01_kafka_structured_streaming.ipynb` (http://localhost:8888).  
Kafka UI: http://localhost:8080. Opis: `lab_09/readme.md`.  
Pakiety (gdy bez Dockera): `pip install -r lab_09/requirements_streaming.txt`.

Duże pliki CSV, Parquet i katalogi lakehouse są w `.gitignore`. Zostają lokalnie i nie wchodzą do repozytorium.
