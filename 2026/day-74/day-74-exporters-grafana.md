Task 1: Add Node Exporter for Host Metrics
Node Exporter exposes Linux system metrics (CPU, memory, disk, filesystem, network) in Prometheus format.

1) Update your `docker-compose.yml` from Day 73 -- add the Node Exporter service:

        node-exporter:
          image: prom/node-exporter:latest
          container_name: node-exporter
          ports:
            - "9100:9100"
          volumes:
            - /proc:/host/proc:ro
            - /sys:/host/sys:ro
            - /:/rootfs:ro
          command:
            - '--path.procfs=/host/proc'
            - '--path.sysfs=/host/sys'
            - '--path.rootfs=/rootfs'
            - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
          restart: unless-stopped

Why these volume mounts?

* `/proc` -- kernel and process information (CPU stats, memory info)
* `/sys` -- hardware and driver details
* `/` -- filesystem usage (disk space)

All mounted read-only (`ro`) -- Node Exporter only reads, never modifies.

Add it as a scrape target in `prometheus.yml`:

        scrape_configs:
          - job_name: "prometheus"
            static_configs:
              - targets: ["localhost:9090"]
        
          - job_name: "node-exporter"
            static_configs:
              - targets: ["node-exporter:9100"]

Restart the stack:

- docker compose up -d

        [+] up 3/3
         ✔ Container notes-app     Running                                                                     0.0s
         ✔ Container prometheus    Running                                                                     0.0s
         ✔ Container node-exporter Running                                                                     0.0s

Verify Node Exporter is healthy:

- curl http://localhost:9100/metrics | head -20

        StatusCode        : 200
        StatusDescription : OK
        Content           : # HELP go_gc_duration_seconds A summary of the wall-time pause (stop-the-world) 
                            duration in garbage collection cycles.
                            # TYPE go_gc_duration_seconds summary
                            go_gc_duration_seconds{quantile="0"} 1.02e-...
        RawContent        : HTTP/1.1 200 OK
                            Transfer-Encoding: chunked
                            Content-Type: text/plain; version=0.0.4; charset=utf-8; escaping=underscores
                            Date: Thu, 24 Dec 2026 08:28:06 GMT
                            
                            # HELP go_gc_duration_seconds A summar...
        Forms             : {}
        Headers           : {[Transfer-Encoding, chunked], [Content-Type, text/plain; version=0.0.4; 
                            charset=utf-8; escaping=underscores], [Date, Thu, 24 Dec 2026 08:28:06 GMT]}
        Images            : {}
        InputFields       : {}
        Links             : {}
        ParsedHtml        : System.__ComObject
        RawContentLength  : 136811

Check Prometheus Targets page -- `node-exporter` should show as `UP`.

Run these queries in Prometheus to see host metrics:

# CPU: percentage of time spent idle (per core)
- node_cpu_seconds_total{mode="idle"}

        node_cpu_seconds_total{cpu="0", instance="node-exporter:9100", job="node-exporter", mode="idle"}	429.89
        node_cpu_seconds_total{cpu="1", instance="node-exporter:9100", job="node-exporter", mode="idle"}	431.31
        node_cpu_seconds_total{cpu="10", instance="node-exporter:9100", job="node-exporter", mode="idle"}	431.99
        node_cpu_seconds_total{cpu="11", instance="node-exporter:9100", job="node-exporter", mode="idle"}	430.38
        node_cpu_seconds_total{cpu="2", instance="node-exporter:9100", job="node-exporter", mode="idle"}	430.97
        node_cpu_seconds_total{cpu="3", instance="node-exporter:9100", job="node-exporter", mode="idle"}	430.21
        node_cpu_seconds_total{cpu="4", instance="node-exporter:9100", job="node-exporter", mode="idle"}	431.41
        node_cpu_seconds_total{cpu="5", instance="node-exporter:9100", job="node-exporter", mode="idle"}	433.21
        node_cpu_seconds_total{cpu="6", instance="node-exporter:9100", job="node-exporter", mode="idle"}	431.53
        node_cpu_seconds_total{cpu="7", instance="node-exporter:9100", job="node-exporter", mode="idle"}	426.36
        node_cpu_seconds_total{cpu="8", instance="node-exporter:9100", job="node-exporter", mode="idle"}	431.48
        node_cpu_seconds_total{cpu="9", instance="node-exporter:9100", job="node-exporter", mode="idle"}

# Memory: total vs available
- node_memory_MemTotal_bytes

        node_memory_MemTotal_bytes{instance="node-exporter:9100", job="node-exporter"}	7219068928

- node_memory_MemAvailable_bytes

        node_memory_MemAvailable_bytes{instance="node-exporter:9100", job="node-exporter"}	6298587136

# Memory usage percentage
- (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

        {instance="node-exporter:9100", job="node-exporter"}	12.639945803271324

# Disk: filesystem usage percentage
- (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100

# Network: bytes received per second
- rate(node_network_receive_bytes_total[5m])

        {device="eth0", instance="node-exporter:9100", job="node-exporter"}	48.003508771929816
        {device="lo", instance="node-exporter:9100", job="node-exporter"}	0

---

Task 2: Add cAdvisor for Container Metrics

cAdvisor (Container Advisor) monitors resource usage and performance of running Docker containers.

Add it to your `docker-compose.yml`:
        
          cadvisor:
            image: ghcr.io/google/cadvisor:v0.60.6
            container_name: cadvisor
            privileged: true
            ports:
              - "8080:8080"
            volumes:
              - /:/rootfs:ro
              - /var/run:/var/run:ro
              - /sys:/sys:ro
              - /var/lib/docker/:/var/lib/docker:ro
            restart: unless-stopped

Why these volume mounts?

* Docker socket (`docker.sock`) -- lets cAdvisor discover and query running containers
* `/sys` -- kernel-level container stats (cgroups)
* `/var/lib/docker/` -- container filesystem information

Add cAdvisor as a Prometheus scrape target:

          - job_name: "cadvisor"
            static_configs:
              - targets: ["cadvisor:8080"]

Restart and verify:

- docker compose up -d
        
        [+] up 4/4
         ... 4 more

Open `http://localhost:8080` to see the cAdvisor web UI. Click on Docker Containers to see per-container stats.

Run these queries in Prometheus:

# CPU usage per container (in seconds)
- rate(container_cpu_usage_seconds_total{name!=""}[5m])

# Memory usage per container
- container_memory_usage_bytes{name!=""}

# Network received bytes per container
- rate(container_network_receive_bytes_total{name!=""}[5m])

# Which container is using the most memory?
- topk(3, container_memory_usage_bytes{name!=""})

The `{name!=""}` filter removes aggregated/system-level entries and shows only named containers.

Document: What is the difference between Node Exporter and cAdvisor? When would you use each?

|                     | Node Exporter                          | cAdvisor                                     |
|---------------------|----------------------------------------|----------------------------------------------|
| Monitors            | The host machine                       | Individual containers                        |
| Typical metrics     | CPU, memory, disk, filesystem, network | Per-container CPU, memory, network, disk I/O |
| Metric prefix       | node_                                  | container_                                   |
| Port                | 9100                                   | 8080                                         |
| Question it answers | Is the server healthy?                 | Which container is using the resources?      |

---

Task 3: Set Up Grafana

Grafana is the visualization layer. It connects to Prometheus (and later Loki) and lets you build dashboards, set alerts, and share views with your team.

Add Grafana to your `docker-compose.yml`:

          grafana:
            image: grafana/grafana-enterprise:latest
            container_name: grafana
            ports:
              - "3000:3000"
            volumes:
              - grafana_data:/var/lib/grafana
            environment:
              - GF_SECURITY_ADMIN_USER=admin
              - GF_SECURITY_ADMIN_PASSWORD=admin123
            restart: unless-stopped

Add the volume at the bottom of your compose file:

        volumes:
          prometheus_data:
          grafana_data:

Restart:

- docker compose up -d

Open `http://localhost:3000`. Log in with `admin` / `admin123`.

Add Prometheus as a datasource:

1) Go to Connections > Data Sources > Add data source

2) Select Prometheus

3) Set URL to `http://prometheus:9090` (use the container name, not localhost -- they are on the same Docker network)

4) Click Save & Test -- you should see "Successfully queried the Prometheus API"

---

Task 4: Build Your First Dashboard

Create a dashboard that shows the health of your system at a glance.

1) Go to Dashboards > New Dashboard > Add Visualization

2) Select Prometheus as the datasource

Panel 1 -- CPU Usage (Gauge):

        100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

* Visualization: Gauge
* Title: "CPU Usage %"
* Set thresholds: green < 60, yellow < 80, red >= 80

Panel 2 -- Memory Usage (Gauge):

        (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

* Visualization: Gauge
* Title: "Memory Usage %"

Panel 3 -- Container CPU Usage (Time Series):

        rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100

* Visualization: Time series
* Title: "Container CPU Usage"
* Legend: `{{name}}`

Panel 4 -- Container Memory Usage (Bar Chart):

        container_memory_usage_bytes{name!=""} / 1024 / 1024

* Visualization: Bar chart
* Title: "Container Memory (MB)"
* Legend: `{{name}}`

Panel 5 -- Disk Usage (Stat):

        (1 - node_filesystem_avail_bytes{mountpoint="/mnt/docker-desktop-disk"} / node_filesystem_size_bytes{mountpoint="/mnt/docker-desktop-disk"}) * 100
        
* Visualization: Stat
* Title: "Disk Usage %"

Save the dashboard as "DevOps Observability Overview".

        Running on Docker Desktop (WSL2), so Node Exporter reports the Linux VM's metrics rather than the Windows host's.

<img width="1551" height="839" alt="image" src="https://github.com/user-attachments/assets/a1458806-0b04-4671-911f-ebe917f2804d" />

---

Task 5: Auto-Provision Datasources with YAML

In production, you do not click through the UI to add datasources. You provision them with configuration files so the setup is repeatable.

Create the provisioning directory structure:

        mkdir -p grafana/provisioning/datasources
        mkdir -p grafana/provisioning/dashboards

Create `grafana/provisioning/datasources/datasources.yml`:

        apiVersion: 1
        
        datasources:
          - name: Prometheus
            type: prometheus
            access: proxy
            url: http://prometheus:9090
            isDefault: true
            editable: false

Update the Grafana service in `docker-compose.yml` to mount the provisioning directory:

          grafana:
            image: grafana/grafana-enterprise:latest
            container_name: grafana
            ports:
              - "3000:3000"
            volumes:
              - grafana_data:/var/lib/grafana
              - ./grafana/provisioning:/etc/grafana/provisioning
            environment:
              - GF_SECURITY_ADMIN_USER=admin
              - GF_SECURITY_ADMIN_PASSWORD=admin123
            restart: unless-stopped

Restart Grafana:

- docker compose up -d grafana

Check Connections > Data Sources -- Prometheus should already be there without any manual setup.

*Document*: Why is provisioning datasources via YAML better than configuring them manually through the UI?

* Repeatable: a new Grafana container gets the same data source automatically, even if its volume is deleted.
* Version controlled: changes live in Git, so you can review them, see who made them and roll them back.
* Consistent: dev, staging and production can use the same setup, with fewer manual mistakes such as a wrong URL.
* Automatable: it fits into CI/CD and infrastructure-as-code, with no clicking after deployment.
* Protected: editable: false stops accidental changes through the UI.

---

Task 6: Import a Community Dashboard

The Grafana community maintains thousands of pre-built dashboards. Import one for Node Exporter:

1) Go to Dashboards > New > Import

2) Enter dashboard ID: 1860 (Node Exporter Full)

3) Select your Prometheus datasource

4) Click Import

Explore the imported dashboard. It has dozens of panels covering CPU, memory, disk, network, and more -- all built on the same Node Exporter metrics you queried manually.

Try another one: Import dashboard ID 193 (Docker monitoring via cAdvisor). Select Prometheus as the datasource and explore container-level stats.

Your full `docker-compose.yml` should now have these services:

* `prometheus`
* `node-exporter`
* `cadvisor`
* `grafana`
* `notes-app` (from Day 73)

Verify all are running:

- docker compose ps

| NAME       |     IMAGE                               |COMMAND              |    SERVICE        | CREATED          |   STATUS                    |   PORTS                |    
|------------|-----------------------------------------|----------------------|---------------------|-------------------|------------------------------|-------------------|
| cadvisor    |    ghcr.io/google/cadvisor:v0.60.6     |/usr/bin/entrypoint…  | cadvisor        |About an hour ago   |Up About an hour (healthy)   |0.0.0.0:8080->8080/tcp | [::]:8080->8080/tcp |
| grafana      |   grafana/grafana-enterprise:latest   |/run.sh                |grafana         |8 minutes ago       |Up 8 minutes                 |0.0.0.0:3000->3000/tcp | [::]:3000->3000/tcp |
| node-exporter |  prom/node-exporter:latest           |/bin/node_exporter …   |node-exporter   |2 hours ago         |Up 2 hours                   |0.0.0.0:9100->9100/tcp | [::]:9100->9100/tcp |
| notes-app      | observability-stack-notes-app       |/bin/sh -c 'python …   |notes-app       |2 hours ago         |Up 2 hours                   |0.0.0.0:8000->8000/tcp | [::]:8000->8000/tcp |
| prometheus      |prom/prometheus:latest              |/bin/prometheus --c…   |prometheus      |2 hours ago         |Up 51 minutes                |0.0.0.0:9090->9090/tcp | [::]:9090->9090/tcp |

