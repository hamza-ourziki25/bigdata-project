# All Role 1 commands (PowerShell, run inside the bigdata folder)

## 0. Prepare (once)
```powershell
copy .env.example .env
notepad .env          # NiFi password, 12 characters minimum
docker compose config --quiet    # no output = valid
```
Copy your datasets unchanged into `data\input\<dataset>\` and fill `data\SOURCES.md`.

## 1. HDFS + NiFi
```powershell
docker compose --profile storage up -d
docker compose ps
docker compose exec hadoop-master hdfs dfsadmin -report
```
Expect 1 live datanode (wait a minute if 0).
```powershell
docker compose exec hadoop-master hdfs dfs -mkdir -p /project/bronze/static/population
```
HDFS UI: http://localhost:9870

## 2. NiFi flow (population)
Open https://localhost:8443/nifi (accept the certificate warning), user `admin`.
NiFi can take a few minutes to start.

1. **ListFile**: Input Directory = `/data/input/population`
2. **FetchFile**: keep defaults
3. **PutHDFS**:
   - Hadoop Configuration Resources = `/opt/hadoop-conf/core-site.xml,/opt/hadoop-conf/hdfs-site.xml`
   - Directory = `/project/bronze/static/population`
   - Conflict Resolution Strategy = `fail`
4. Connect ListFile -> FetchFile -> PutHDFS on `success`.
5. Loop the failure relationships of FetchFile and PutHDFS back to themselves.
6. Auto-terminate PutHDFS `success`, then start the three processors.

Check (sizes must match your local files):
```powershell
docker compose exec hadoop-master hdfs dfs -ls /project/bronze/static/population
dir data\input\population
```
Then repeat for the other datasets, then stop NiFi:
```powershell
docker compose stop nifi
```

## 3. Kafka
```powershell
docker compose --profile streaming up -d
docker compose exec kafka kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists --topic healthcare-activity-events --partitions 1 --replication-factor 1
docker compose exec kafka kafka-topics.sh --bootstrap-server kafka:9092 --describe --topic healthcare-activity-events
docker compose run --rm generator
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic healthcare-activity-events --from-beginning --max-messages 3
```
Expect `acknowledged=100` and 3 JSON events marked SIMULATED.

## 4. Measurements (copy real results into mesures.md)
```powershell
docker compose run --rm -e MESSAGE_COUNT=10000 generator
docker stats --no-stream
```
Run 3 times and record every run. This is producer throughput, not Kafka-to-Iceberg latency (measure that with Role 2).

## 5. Check that Spark reads Kafka (hand-off to Role 2)
Needs internet the first time.
```powershell
docker compose exec hadoop-master spark-submit --master "local[2]" --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 /usr/local/spark/examples/src/main/python/sql/streaming/structured_kafka_wordcount.py kafka:9092 subscribe healthcare-activity-events
```
While it runs, send events from a second terminal. Batches should appear. Ctrl+C to stop.

Give Role 2: `hdfs://hadoop-master:9000/project/bronze/static/`, `kafka:9092`, the topic name and one sample event.

## 6. Airflow (last, alone)
```powershell
docker compose --profile storage --profile streaming stop
docker compose --profile orchestration up -d
docker compose exec airflow cat /opt/airflow/standalone_admin_password.txt
```
Open http://localhost:8080 (user `admin`), unpause and trigger `role1_ingestion_check`.

## Daily use
```powershell
docker compose --profile "*" stop       # stop everything, keep data
docker compose logs --tail=50 <service> # read errors
```
Never run `docker compose down -v`: it deletes your data.
