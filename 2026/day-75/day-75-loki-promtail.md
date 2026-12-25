Task 1: Understand the Logging Pipeline
1) Before writing any config, understand how the pieces fit together:

        [Docker Containers]
               |
               | (write JSON logs to /var/lib/docker/containers/)
               v
          [Promtail]
               |
               | (reads log files, adds labels, pushes to Loki)
               v
            [Loki]
               |
               | (stores logs, indexes by labels)
               v
           [Grafana]
               |
               | (queries Loki with LogQL, displays logs)
               v
           [You]

Key differences from the ELK stack:

* Loki does not index the full text of logs -- it only indexes labels (like container name, job, filename)
* This makes Loki much cheaper to run and simpler to operate
* Think of it as "Prometheus, but for logs" -- same label-based approach

*Document*: Why does Loki only index labels instead of full text? What is the trade-off?

- Loki is designed to keep log storage and ingestion cheap and simple. A full-text index, as used by Elasticsearch in the ELK stack, records the terms inside every log line. That index can grow very large and uses a lot of CPU, RAM and disk.

- Loki indexes only the labels, such as {container="nginx", job="docker"}. Each unique set of labels forms a stream, and that stream's log lines are compressed into chunks, usually kept in object storage like S3 or on the local filesystem.

A query runs in two steps:

        {container="nginx"} |= "error"

1) {container="nginx"} uses the index to find the matching chunks.
2) |= "error" decompresses those chunks and scans them line by line.

The trade-off

|                                    | Loki (label index)                                 | Elasticsearch (full-text index)             |
|------------------------------------|----------------------------------------------------|---------------------------------------------|
| Ingestion                          | Light and fast                                     | Heavier, since text is indexed on write     |
| Storage cost                       | Low                                                | High                                        |
| Operations                         | Simpler                                            | More tuning (shards, heap, mappings)        |
| Searching text across huge volumes | Slower, since it has to scan                       | Fast                                        |
| Best for                           | Debugging when you know the service and time range | Ad hoc search and analytics across all logs |

In short, Loki saves cost at write time and pays for it at query time.

---

Task 2: Add Loki to the Stack
Create the Loki configuration file.

- mkdir -p loki

Create `loki/loki-config.yml`:

        auth_enabled: false
        
        server:
          http_listen_port: 3100
        
        common:
          ring:
            instance_addr: 127.0.0.1
            kvstore:
              store: inmemory
          replication_factor: 1
          path_prefix: /loki
        
        schema_config:
          configs:
            - from: 2020-10-24
              store: tsdb
              object_store: filesystem
              schema: v13
              index:
                prefix: index_
                period: 24h
        
        storage_config:
          filesystem:
            directory: /loki/chunks

What this config does:

* `auth_enabled: false` -- single-tenant mode, no authentication needed
* `store: tsdb` -- uses Loki's time-series database for indexing
* `object_store: filesystem` -- stores log chunks on local disk
* `replication_factor: 1` -- single instance, no replication (fine for learning)

Add Loki to your `docker-compose.yml`:

          loki:
            image: grafana/loki:latest
            container_name: loki
            ports:
              - "3100:3100"
            volumes:
              - ./loki/loki-config.yml:/etc/loki/loki-config.yml
              - loki_data:/loki
            command: -config.file=/etc/loki/loki-config.yml
            restart: unless-stopped

Add `loki_data` to your volumes section:

        volumes:
          prometheus_data:
          grafana_data:
          loki_data:

Start Loki:

- docker compose up -d loki

Verify Loki is running:

- curl http://localhost:3100/ready

You should see `ready`.

---

Task 3: Add Promtail to Collect Container Logs

Promtail is the log collection agent. It reads Docker container log files from the host and pushes them to Loki.

- mkdir -p promtail

Create `promtail/promtail-config.yml`:

        server:
          http_listen_port: 9080
          grpc_listen_port: 0
        
        positions:
          filename: /tmp/positions.yaml
        
        clients:
          - url: http://loki:3100/loki/api/v1/push
        
        scrape_configs:
          - job_name: docker
            static_configs:
              - targets:
                  - localhost
                labels:
                  job: docker
                  __path__: /var/lib/docker/containers/*/*-json.log
            pipeline_stages:
              - docker: {}

What this config does:

* `positions` -- tracks which log lines have already been shipped (like a bookmark)
* `clients` -- where to send logs (Loki endpoint)
* `__path__` -- the glob pattern to find Docker JSON log files on the host
* `pipeline_stages: docker: {}` -- parses the Docker JSON log format and extracts timestamp, stream (stdout/stderr), and the log message

Add Promtail to your `docker-compose.yml`:

          promtail:
            image: grafana/promtail:latest
            container_name: promtail
            volumes:
              - ./promtail/promtail-config.yml:/etc/promtail/promtail-config.yml
              - /var/lib/docker/containers:/var/lib/docker/containers:ro
              - /var/run/docker.sock:/var/run/docker.sock
            command: -config.file=/etc/promtail/promtail-config.yml
            restart: unless-stopped

Why these volume mounts?

* `/var/lib/docker/containers` -- where Docker stores container log files (read-only)
* `/var/run/docker.sock` -- lets Promtail discover container metadata (names, labels)

Restart the stack:

- docker compose up -d

Generate some logs by hitting the notes app:

- for i in $(seq 1 20); do curl -s http://localhost:8000 > /dev/null; done

---

Task 4: Add Loki as a Grafana Datasource

You can add it manually through the UI or auto-provision it with YAML.

Option A -- Provision via YAML (recommended):

Update `grafana/provisioning/datasources/datasources.yml`:

        apiVersion: 1
        
        datasources:
          - name: Prometheus
            type: prometheus
            access: proxy
            url: http://prometheus:9090
            isDefault: true
            editable: false
        
          - name: Loki
            type: loki
            access: proxy
            url: http://loki:3100
            editable: false

Restart Grafana to pick up the new datasource:

- docker compose restart grafana

Option B -- Manual UI setup:

1) Go to Connections > Data Sources > Add data source
2) Select Loki
3) URL: `http://loki:3100`
4) Save & Test

Either way, you should now have two datasources in Grafana: Prometheus and Loki.

---

Task 5: Query Logs with LogQL

LogQL is Loki's query language -- similar to PromQL but for logs.

Go to Grafana > Explore (compass icon). Select Loki as the datasource.

1) Stream selector -- filter logs by labels:

        {job="docker"}

This shows all Docker container logs.

2) Filter by container name:

        {container_name="prometheus"}

3) Keyword search -- filter log lines by content:

        {job="docker"} |= "error"

`|=` means "line contains". This finds all log lines with the word "error".

4) Negative filter:

        {job="docker"} != "health"

Excludes lines containing "health" (useful to filter out health check noise).

5) Regex filter:

        {job="docker"} |~ "status=[45]\\d{2}"

Finds lines with HTTP 4xx or 5xx status codes.

6) Log metric queries -- count log lines over time:

        count_over_time({job="docker"}[5m])

7) Rate of logs per second:

        rate({job="docker"}[5m])

8) Top containers by log volume:

        topk(5, sum by (container_name) (rate({job="docker"}[5m])))

*Exercise*: Write a LogQL query that finds all error logs from the notes-app container in the last 1 hour. Then write another query that counts how many error lines per minute.

- Error logs from the last hour (set Grafana's time picker to Last 1 hour):

        {container="notes-app"} |~ "(?i)error"

`(?i)` makes the match case-insensitive, so it catches error, Error and ERROR.

- Error lines per minute:

        sum(count_over_time({container="notes-app"} |~ "(?i)error" [1m]))

Keep the time range at 1 hour, and under Options set Step to `1m` so each point covers one minute.

---

Task 6: Correlate Metrics and Logs in Grafana

The real power of observability is correlation -- seeing metrics and logs together.

1) Add a logs panel to your dashboard:

* Open the dashboard you built on Day 74
* Add a new panel
* Select Loki as the datasource
* Query: `{job="docker"}`
* Visualization: Logs
* Title: "Container Logs"

<img width="1551" height="839" alt="image" src="https://github.com/user-attachments/assets/64c175dc-8914-45a0-9ac4-885973d822d4" />

2) Use the Explore split view:

* Go to Explore
* Click the split button (two panels side by side)
* Left panel: Prometheus -- `rate(container_cpu_usage_seconds_total{name="notes-app"}[5m])`
* Right panel: Loki -- `{container_name="notes-app"}`
* Now you can see CPU spikes and the corresponding log output at the same time

3) Time sync: Click on a spike in the metrics graph and both panels will zoom to that time range. This is how you debug in production -- you see a metric anomaly and immediately check the logs from that exact moment.

<img width="1567" height="916" alt="image" src="https://github.com/user-attachments/assets/9050416e-6fee-476d-8c8e-7b446578a4c1" />


*Document*: How does having metrics and logs in the same tool (Grafana) help during incident response compared to checking separate systems?

Metrics tell you that something is wrong and when. Logs often tell you why. Having both in Grafana shortens the path between the two.

* Less context switching: you don't move between separate UIs, logins and query tools while under pressure.
* Same timeline: synced time ranges show the logs from the exact window of a spike, without copying timestamps or converting time zones.
* Faster diagnosis: you can quickly test an idea, such as whether a CPU spike coincided with errors or a burst of requests. This helps reduce mean time to resolution (MTTR).
* Shared view: the team can look at one dashboard or shared link and discuss the same evidence.
