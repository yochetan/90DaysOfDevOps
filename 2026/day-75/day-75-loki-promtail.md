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
