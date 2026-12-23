Task 1: Understand Observability

Research and write short notes on:

1) What is observability? How is it different from traditional monitoring?

* Monitoring tells you when something is wrong (alerts, thresholds)
* Observability tells you why something is wrong (explore, query, correlate)

|          | Monitoring                                | Observability                                             |
|----------|-------------------------------------------|-----------------------------------------------------------|
| Question | Is something wrong?                       | Why is it wrong?                                          |
| Approach | Predefined dashboards, thresholds, alerts | Explore, query and correlate data                         |
| Best for | Known failure modes                       | Unexpected failures                                       |
| Example  | Error rate is above 5%                    | Errors affect only requests that call the payment service |

- Observability is the ability to understand what is happening inside a system from the data it emits. You can investigate new problems without first adding code to capture more.

- Observability doesn't replace monitoring. Monitoring is one of the things you do with observability data.

2) The three pillars of observability:

* Metrics -- numerical measurements over time (CPU usage, request count, error rate). Tools: Prometheus, Datadog, CloudWatch
* Logs -- timestamped text records of events (application output, error messages). Tools: Loki, ELK Stack, Fluentd
* Traces -- the journey of a single request across multiple services. Tools: OpenTelemetry, Jaeger, Zipkin

| Pillar  | What it is                                                   | Examples                                      | Tools                           |
|---------|--------------------------------------------------------------|-----------------------------------------------|---------------------------------|
| Metrics | Numbers measured over time                                   | CPU usage, request count, error rate, latency | Prometheus, Datadog, CloudWatch |
| Logs    | Timestamped records of events                                | App output, error messages, stack traces      | Loki, ELK Stack, Fluentd        |
| Traces  | The path of one request across services, made of timed spans | API → auth → payment → database               | OpenTelemetry, Jaeger, Zipkin   |

3) Why do DevOps engineers need all three?

* Metrics tell you what is broken (high error rate on /api/users)
* Logs tell you why it broke (stack trace showing a database timeout)
* Traces tell you where it broke (the payment service call took 12 seconds)

Suppose /api/users starts failing:

- Metrics show what is broken: the error rate on /api/users has spiked.
- Traces show where: the payment service call took 12 seconds.
- Logs show why: a stack trace reports a database timeout.

Together they reduce guesswork and shorten MTTR (mean time to recovery). A shared trace_id in logs lets you jump from a slow trace to its log lines.

4) Draw or describe this architecture -- this is what you will build over the next 5 days:

        [Your App] --> metrics --> [Prometheus] --> [Grafana Dashboards]
        [Your App] --> logs    --> [Promtail]   --> [Loki] --> [Grafana]
        [Your App] --> traces  --> [OTEL Collector] --> [Grafana/Debug]
        [Host]     --> metrics --> [Node Exporter] --> [Prometheus]
        [Docker]   --> metrics --> [cAdvisor] --> [Prometheus]

---

Task 2: Set Up Prometheus with Docker

Create a project directory for this entire observability block -- you will keep adding to it over the next 5 days.

- mkdir observability-stack && cd observability-stack

Create a `prometheus.yml` configuration file:

        global:
          scrape_interval: 15s
          evaluation_interval: 15s
        
        scrape_configs:
          - job_name: "prometheus"
            static_configs:
              - targets: ["localhost:9090"]

This tells Prometheus to scrape its own metrics every 15 seconds.

Create a `docker-compose.yml` to run Prometheus:

        services:
          prometheus:
            image: prom/prometheus:latest
            container_name: prometheus
            ports:
              - "9090:9090"
            volumes:
              - ./prometheus.yml:/etc/prometheus/prometheus.yml
              - prometheus_data:/prometheus
            command:
              - '--config.file=/etc/prometheus/prometheus.yml'
            restart: unless-stopped
        
        volumes:
          prometheus_data:

Start Prometheus:

- docker compose up -d
        
        [+] up 3/3
         ✔ Network observability-stack_default        Created     
         ✔ Volume observability-stack_prometheus_data Created
         ✔ Container prometheus                       Started

Open `http://localhost:9090` in your browser. You should see the Prometheus web UI.

*Verify*: Go to Status > Targets. You should see one target (`prometheus`) with state `UP`.
        
        StatusCode        : 200
        StatusDescription : OK
        Content           : Prometheus Server is Healthy.

---

Task 3: Understand Prometheus Concepts

Explore the Prometheus UI and understand these concepts:

1) Scrape targets -- endpoints that Prometheus pulls metrics from at regular intervals (pull-based model)

2) Metrics types:

* `Counter` -- only goes up (total requests served, total errors)

* `Gauge` -- goes up and down (current CPU usage, memory in use, active connections)

* `Histogram` -- distribution of values in buckets (request duration: how many took <100ms, <500ms, <1s)

* `Summary` -- similar to histogram but calculates percentiles on the client side

3) Labels -- key-value pairs that add dimensions to metrics (e.g., http_requests_total{method="GET", status="200"})

4) Time series -- a unique combination of metric name + labels

Go to the Prometheus UI graph page (`http://localhost:9090/graph`) and run these queries:

# How many metrics is Prometheus collecting about itself?
- count(count by (__name__) ({__name__=~".+"}))

        {}

# How much memory is Prometheus using?
- process_resident_memory_bytes

        process_resident_memory_bytes{instance="localhost:9090", job="prometheus"}

# Total HTTP requests to the Prometheus server
- prometheus_http_requests_total

        prometheus_http_requests_total{code="200", handler="/", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/-/healthy", instance="localhost:9090", job="prometheus"}	1
        prometheus_http_requests_total{code="200", handler="/-/quit", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/-/ready", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/-/reload", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/alertmanager-discovery", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/alerts", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/*path", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/admin/tsdb/clean_tombstones", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/admin/tsdb/delete_series", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/admin/tsdb/snapshot", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/alertmanagers", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/alerts", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/features", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/format_query", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/label/:name/values", instance="localhost:9090", job="prometheus"}	4
        prometheus_http_requests_total{code="200", handler="/api/v1/labels", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/metadata", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/notifications", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/notifications/live", instance="localhost:9090", job="prometheus"}	19
        prometheus_http_requests_total{code="200", handler="/api/v1/openapi.yaml", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/otlp/v1/metrics", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/parse_query", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/query", instance="localhost:9090", job="prometheus"}	21
        prometheus_http_requests_total{code="200", handler="/api/v1/query_exemplars", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/query_range", instance="localhost:9090", job="prometheus"}	4
        prometheus_http_requests_total{code="200", handler="/api/v1/read", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/rules", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/scrape_pools", instance="localhost:9090", job="prometheus"}	2
        prometheus_http_requests_total{code="200", handler="/api/v1/scrape_pools/config", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/search/label_names", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/search/label_values", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/search/metric_names", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/series", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/buildinfo", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/config", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/flags", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/runtimeinfo", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/self_metrics", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/tsdb", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/tsdb/blocks", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/status/walreplay", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/targets", instance="localhost:9090", job="prometheus"}	2
        prometheus_http_requests_total{code="200", handler="/api/v1/targets/metadata", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/targets/relabel_steps", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/api/v1/write", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/assets/*filepath", instance="localhost:9090", job="prometheus"}	6
        prometheus_http_requests_total{code="200", handler="/config", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/consoles/*filepath", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/debug/*subpath", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/favicon.ico", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/favicon.svg", instance="localhost:9090", job="prometheus"}	2
        prometheus_http_requests_total{code="200", handler="/federate", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/flags", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/graph", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/manifest.json", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/metrics", instance="localhost:9090", job="prometheus"}	272
        prometheus_http_requests_total{code="200", handler="/query", instance="localhost:9090", job="prometheus"}	2
        prometheus_http_requests_total{code="200", handler="/rules", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/service-discovery", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/status", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/targets", instance="localhost:9090", job="prometheus"}	1
        prometheus_http_requests_total{code="200", handler="/tsdb-status", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="200", handler="/version", instance="localhost:9090", job="prometheus"}	0
        prometheus_http_requests_total{code="302", handler="/", instance="localhost:9090", job="prometheus"}	2
        prometheus_http_requests_total{code="404", handler="/favicon.ico", instance="localhost:9090", job="prometheus"}	1

# Break it down by handler
- prometheus_http_requests_total{handler="/api/v1/query"}

        prometheus_http_requests_total{code="200", handler="/api/v1/query", instance="localhost:9090", job="prometheus"}

*Document*: What is the difference between a counter and a gauge? Give one real-world example of each.

        A counter is a cumulative value that only increases (apart from resets), so you usually query how fast it's changing with rate() or increase(). A gauge is a current value that can rise or fall, so you can read it directly.

* Counter example: total UPI transactions processed by a payment service.
* Gauge example: number of users currently connected to an app.

        In a car, the odometer works like a counter and the speedometer like a gauge.

---

Task 4: Learn PromQL Basics

PromQL (Prometheus Query Language) is how you ask questions about your metrics. Run these queries in the Prometheus UI:

1) Instant vector -- current value of a metric:

- up

        up{instance="localhost:9090", job="prometheus"}

This returns 1 (up) or 0 (down) for each scrape target.

2) Range vector -- values over a time window:

- prometheus_http_requests_total[5m]

Returns all values from the last 5 minutes.

3) Rate -- per-second rate of a counter over a time window:

- rate(prometheus_http_requests_total[5m])

This is the most common function you will use. Counters always go up -- rate() converts them to a useful per-second speed.

4) Aggregation -- sum across all label combinations:

- sum(rate(prometheus_http_requests_total[5m]))

5) Filter by label:

- prometheus_http_requests_total{code="200"}

- prometheus_http_requests_total{code!="200"}

6) Arithmetic:

- process_resident_memory_bytes / 1024 / 1024

        {instance="localhost:9090", job="prometheus"}

This converts bytes to megabytes.

7) Top-K:

- topk(5, prometheus_http_requests_total)

        prometheus_http_requests_total{code="200", handler="/metrics", instance="localhost:9090", job="prometheus"}	303
        prometheus_http_requests_total{code="200", handler="/api/v1/notifications/live", instance="localhost:9090", job="prometheus"}	33
        prometheus_http_requests_total{code="200", handler="/api/v1/query", instance="localhost:9090", job="prometheus"}	31
        prometheus_http_requests_total{code="200", handler="/api/v1/query_range", instance="localhost:9090", job="prometheus"}	8
        prometheus_http_requests_total{code="200", handler="/assets/*filepath", instance="localhost:9090", job="prometheus"}
  
*Try this exercise*: Write a PromQL query that shows the per-second rate of non-200 HTTP requests to Prometheus over the last 5 minutes. (Hint: use `rate()` with a label filter on `code!="200"`)

- rate(prometheus_http_requests_total{code!="200"}[5m])
        
        {code="302", handler="/", instance="localhost:9090", job="prometheus"}	0
        {code="404", handler="/favicon.ico", instance="localhost:9090", job="prometheus"}

---

Task 5: Add a Sample Application as a Scrape Target

Prometheus needs something to monitor. Add a simple metrics-generating service.

Update your `docker-compose.yml` to include a sample app that exposes Prometheus metrics:

        services:
          prometheus:
            image: prom/prometheus:latest
            container_name: prometheus
            ports:
              - "9090:9090"
            volumes:
              - ./prometheus.yml:/etc/prometheus/prometheus.yml
              - prometheus_data:/prometheus
            command:
              - '--config.file=/etc/prometheus/prometheus.yml'
            restart: unless-stopped
        
          notes-app:
            image: trainwithshubham/notes-app:latest
            container_name: notes-app
            ports:
              - "8000:8000"
            restart: unless-stopped
        
        volumes:
          prometheus_data:

Update `prometheus.yml` to scrape the app:
        
        global:
          scrape_interval: 15s
          evaluation_interval: 15s
        
        scrape_configs:
          - job_name: "prometheus"
            static_configs:
              - targets: ["localhost:9090"]
        
          - job_name: "notes-app"
            static_configs:
              - targets: ["notes-app:8000"]

Restart the stack:

- docker compose up -d

        [+] up 14/14
         ✔ Image trainwithshubham/notes-app:latest Pulled                                                    137.4s
         ✔ Container prometheus                    Running                                                     0.0s
         ✔ Container notes-app                     Started                                                    15.0s

Go back to Status > Targets. You should now see two targets. Generate some traffic to the app:

curl http://localhost:8000
curl http://localhost:8000
curl http://localhost:8000

*Note*: Not all applications expose Prometheus metrics natively. In later days you will learn how Node Exporter, cAdvisor, and OTEL Collector act as metric exporters for systems that do not have built-in Prometheus support.

---

Task 6: Explore Data Retention and Storage

Understand how Prometheus stores data:

1) Check how much disk space Prometheus is using:

- docker exec prometheus du -sh /prometheus

        2.5M    /prometheus

2) Prometheus stores data in a local time-series database (TSDB). Default retention is 15 days. You can change it:

        command:
          - '--config.file=/etc/prometheus/prometheus.yml'
          - '--storage.tsdb.retention.time=30d'
          - '--storage.tsdb.retention.size=1GB'

- docker inspect prometheus --format '{{.Args}}'

        [--config.file=/etc/prometheus/prometheus.yml --storage.tsdb.retention.time=30d --storage.tsdb.retention.size=1GB]

3) Check the TSDB status in the UI: Status > TSDB Status

        Open http://localhost:9090/tsdb-status (Status → TSDB status). Look at the number of head series and which metrics and labels have the most series. Many unique label values (high cardinality) increase memory and disk use.

*Document*: What happens when retention is exceeded? Why is a volume mount important for Prometheus data?

        Prometheus automatically deletes the oldest data blocks. With both limits set, whichever is reached first applies: data older than 30 days, or total storage above 1GB. Deletion happens in whole blocks by a background process, so old data may not disappear immediately. Deleted data can't be recovered unless you have a backup or remote storage.

        A container's own filesystem is lost when the container is removed or recreated, for example during an image upgrade or a config change in Compose. The named volume prometheus_data stores /prometheus outside the container, so metrics history survives.

        `docker compose down` keeps the volume, but `docker compose down -v` deletes it. A volume also isn't a backup, since it lives on the same machine
