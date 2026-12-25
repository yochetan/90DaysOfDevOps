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
