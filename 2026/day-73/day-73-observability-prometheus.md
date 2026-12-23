Task 1: Understand Observability

Research and write short notes on:

1) What is observability? How is it different from traditional monitoring?

* Monitoring tells you when something is wrong (alerts, thresholds)
* Observability tells you why something is wrong (explore, query, correlate)

2) The three pillars of observability:

* Metrics -- numerical measurements over time (CPU usage, request count, error rate). Tools: Prometheus, Datadog, CloudWatch
* Logs -- timestamped text records of events (application output, error messages). Tools: Loki, ELK Stack, Fluentd
* Traces -- the journey of a single request across multiple services. Tools: OpenTelemetry, Jaeger, Zipkin

3) Why do DevOps engineers need all three?

* Metrics tell you what is broken (high error rate on /api/users)
* Logs tell you why it broke (stack trace showing a database timeout)
* Traces tell you where it broke (the payment service call took 12 seconds)

4) Draw or describe this architecture -- this is what you will build over the next 5 days:

        [Your App] --> metrics --> [Prometheus] --> [Grafana Dashboards]
        [Your App] --> logs    --> [Promtail]   --> [Loki] --> [Grafana]
        [Your App] --> traces  --> [OTEL Collector] --> [Grafana/Debug]
        [Host]     --> metrics --> [Node Exporter] --> [Prometheus]
        [Docker]   --> metrics --> [cAdvisor] --> [Prometheus]
