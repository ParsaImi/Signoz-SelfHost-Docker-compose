# Signoz Documantation

## Otel Collector Configuration Explanation


```yaml
connectors:
  signozmeter:
    metrics_flush_interval: 1h
    dimensions:
      - name: service.name
      - name: deployment.environment
      - name: host.name
```

This defines internal connectors that bridge different pipelines. The signozmeter connector collects metadata about the collector's own operation and forwards it to the meter pipeline.


--------------------------------------------------------------------------------
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  httpcheck:
    targets:
      - endpoint: http://negin-deploy-negin-app-1:3000
        method: GET
      - endpoint: http://negin-deploy-negin-app-1:3000/docs
        method: GET
      - endpoint: http://negin-deploy-negin-app-1:3000/api
        method: GET
    collection_interval: 10s
  prometheus:
    config:
      global:
        scrape_interval: 60s
      scrape_configs:
        - job_name: otel-collector
          static_configs:
            - targets:
                - localhost:8888
              labels:
                job_name: otel-collector
```

OLTP receiver:

This is your main telemetry ingestion point. It accepts OpenTelemetry Protocol data over both gRPC (port 4317) and HTTP (port 4318). These are the standard ports where your instrumented applications send traces, metrics, and logs. The 0.0.0.0 binding means it listens on all network interfaces.


HTTP Check Receiver:

his performs active monitoring - synthetic checks against your application endpoints every 10 seconds. It's hitting three endpoints on negin-app service: the root path, /docs, and /api. This generates uptime and response time metrics, essentially acting as a health checker.


Prometheus Receiver:

Scrapes Prometheus-format metrics. It's configured to scrape itself (localhost:8888) every 60 seconds, collecting the collector's own operational metrics like request rates, queue sizes, and processing times.

--------------------------------------------------------------------------------

```yaml
processors:
  batch:
    send_batch_size: 10000
    send_batch_max_size: 11000
    timeout: 10s
  batch/meter:
    send_batch_size: 20000
    send_batch_max_size: 25000
    timeout: 1s
  resourcedetection:
    # Using OTEL_RESOURCE_ATTRIBUTES envvar, env detector adds custom labels.
    detectors: [env, system]
    timeout: 2s
  signozspanmetrics/delta:
    metrics_exporter: signozclickhousemetrics
    metrics_flush_interval: 60s
    latency_histogram_buckets:
      [
        100us,
        1ms,
        2ms,
        6ms,
        10ms,
        50ms,
        100ms,
        250ms,
        500ms,
        1000ms,
        1400ms,
        2000ms,
        5s,
        10s,
        20s,
        40s,
        60s,
      ]
    dimensions_cache_size: 100000
    aggregation_temporality: AGGREGATION_TEMPORALITY_DELTA
    enable_exp_histogram: true
    dimensions:
      - name: service.namespace
        default: default
      - name: deployment.environment
        default: default
      # This is added to ensure the uniqueness of the timeseries
      # Otherwise, identical timeseries produced by multiple replicas of
      # collectors result in incorrect APM metrics
      - name: signoz.collector.id
      - name: service.version
      - name: browser.platform
      - name: browser.mobile
      - name: k8s.cluster.name
      - name: k8s.node.name
      - name: k8s.namespace.name
      - name: host.name
      - name: host.type
      - name: container.name
```
### Processors Section

batch Processors: 

The standard batch processor buffers telemetry data before sending it downstream. It sends batchesof 10,000 items or when 10 seconds elapse, whichever comes first. Maximum batch size is 11,000. This reduces network overhead and improves throughput.

batch/meter:

A specialized batch processor for meter data with more aggressive batching (20,000-25,000 items) and faster timeout (1s), optimized for high-volume meter metrics.

### Resource Detectin

resourcedetection:

Automatically enriches telemetry with system metadata. It detects environment variables (custom labels you set) and system information (hostname, OS, etc.) within 2 seconds. This adds valuable context to your observability data.

### Span Metrics Processor

signozspanmetrics/delta

This is a critical component that converts trace spans into RED metrics (Rate, Error, Duration). It generates histograms with custom latency buckets ranging from 100 microseconds to 60 seconds, enabling accurate percentile calculations. The delta aggregation temporality means it sends incremental values rather than cumulative totals. It maintains a 100,000-entry cache for cardinality management and includes experimental exponential histograms for better precision at scale.

--------------------------------------------------------------------------------

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133
  pprof:
    endpoint: 0.0.0.0:1777
```

### Extensions Section

Extensions provide auxiliary functionality. The health check endpoint (port 13133) allows load balancers and orchestrators to verify the collector is alive. The pprof endpoint (port 1777) enables Go runtime profiling for performance debugging.

--------------------------------------------------------------------------------

```yaml
exporters:
  clickhousetraces:
    datasource: tcp://clickhouse:9000/signoz_traces
    low_cardinal_exception_grouping: ${env:LOW_CARDINAL_EXCEPTION_GROUPING}
    use_new_schema: true
  signozclickhousemetrics:
    dsn: tcp://clickhouse:9000/signoz_metrics
  clickhouselogsexporter:
    dsn: tcp://clickhouse:9000/signoz_logs
    timeout: 10s
    use_new_schema: true
  signozclickhousemeter:
    dsn: tcp://clickhouse:9000/signoz_meter
    timeout: 45s
    sending_queue:
      enabled: false
```

### Exporters Section

Clickhouse Traces:

Sends trace data to ClickHouse on port 9000 into the signoz_traces database. The use_new_schema flag indicates it's using SigNoz's optimized schema. The low_cardinal_exception_grouping (environment variable) controls how exceptions are aggregated to prevent cardinality explosion.

signozclickhousemetrics:

Routes metrics to the `signoz_metrics` database in ClickHouse.

ClickHouse Logs:

Exports logs to signoz_logs database with a 10-second timeout. Also using the new schema.

ClickHouse Meter:

Handles high-cardinality meter data with a 45-second timeout. The sending queue is disabled, meaning it processes synchronously - if ClickHouse is slow, backpressure propagates upstream.

--------------------------------------------------------------------------------

```yaml
service:
  telemetry:
    logs:
      encoding: json
  extensions:
    - health_check
    - pprof
  pipelines:
    traces:
      receivers: [otlp]
      processors: [signozspanmetrics/delta, batch]
      exporters: [clickhousetraces, signozmeter]
    metrics:
      receivers: [otlp, httpcheck]
      processors: [batch]
      exporters: [signozclickhousemetrics, signozmeter]
    metrics/prometheus:
      receivers: [prometheus]
      processors: [batch]
      exporters: [signozclickhousemetrics, signozmeter]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [clickhouselogsexporter, signozmeter]
    metrics/meter:
      receivers: [signozmeter]
      processors: [batch/meter]
      exporters: [signozclickhousemeter]
```

### Service Selection:

telemetry:

The collector outputs its own logs in JSON format for structured logging.


### Pipelines:

This is where everything connects:

Traces Pipeline: OTLP receiver → span metrics processor (generates metrics from spans) → batch → exports to ClickHouse traces and signozmeter connector

Metrics Pipeline: OTLP and httpcheck receivers → batch → exports to ClickHouse metrics and signozmeter

Prometheus Metrics Pipeline: Prometheus receiver (self-scraping) → batch → same exporters

Logs Pipeline: OTLP receiver → batch → ClickHouse logs and signozmeter

Meter Pipeline: signozmeter connector → special batch processor → ClickHouse meter database


