# OpenTelemetry Collector Benchmark

This project documents the setup, configuration, and execution of a benchmark test for the OpenTelemetry Collector.

The goal is to measure the ingestion throughput and resource utilization of the Collector under various load conditions.

## Architecture

Two benchmarking strategies were implemented to simulate different load patterns:

- **Scenario A (Human Simulation)**: Uses **Locust** (from the OTel Demo) to simulate users interacting with a web service. This generates realistic traces but is heavy on the generator's CPU.

- **Scenario B (Stress Test)**: Uses **Telemetrygen** (official OTel tool) to blast raw synthetic traces directly at the Collector. This is the recommended method for capacity planning and stress testing.

## Components

- **System Under Test (SUT):** `otel/opentelemetry-collector-contrib` configured with a **nop** (no-operation) exporter.

- **Load Driver:**

  - **Functional:** https://opentelemetry.io/docs/demo/services/load-generator/

  - **Stress:** https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/cmd/telemetrygen

- **Dummy Target:** Nginx (Alpine) configured to return 200 OK to all requests (*required only for Scenario A*).

## Phase 1: Setup & Build

**1. Network Setup**

Create a bridge network for container name resolution.

```
docker network create otel-bench-net
```

**2. Configuration Files**

- `config.yaml`: Configures the collector to receive OTLP data and discard it via `nop` exporter

- `nginx.conf`: Configures Nginx to return 200 OK for Locust's API calls.


**3. Build Load Generator (Locust)**

*Required only if using Scenario A.*

```
git clone [https://github.com/open-telemetry/opentelemetry-demo.git](https://github.com/open-telemetry/opentelemetry-demo.git)

docker build -t otel-bench-gen -f src/load-generator/Dockerfile .
```

## Phase 2: Running the Benchmarks

**Start the Collector (SUT)**

*This container runs permanently for both scenarios.*

```
docker run -d \
  --name bench-collector \
  --network otel-bench-net \
  -p 4317:4317 \
  -p 4318:4318 \
  -p 8888:8888 \
  -v $(pwd)/config.yaml:/etc/otelcol-contrib/config.yaml \
  otel/opentelemetry-collector-contrib:latest \
  --config=/etc/otelcol-contrib/config.yaml
```

### Scenario A: Locust (Functional Testing)

Run the dummy target and the Locust load generator.

```
docker run -d --name bench-target --network otel-bench-net -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro nginx:alpine

docker run -d --name bench-loadgen --network otel-bench-net -p 8089:8089 \
  -e LOCUST_HOST="http://bench-target:80" \
  -e OTEL_EXPORTER_OTLP_ENDPOINT="http://bench-collector:4317" \
  -e OTEL_SERVICE_NAME="load-generator" \
  otel-bench-gen
```

**Access UI:** http://localhost:8089

**Input Parameters:**

- Total Users: 2,000 (Simulated concurrent users)

- Spawn Rate: 100 (Users added per second)

**Observations:**

![Alt Text](img/loadgen.png)

As seen in the `docker stats` output:

  - **Generator Bottleneck:** Despite simulating 2,000 users, the `bench-loadgen` container is consuming **58.83% CPU** just to generate ~500 requests per second. The overhead of simulating user "think time" and Python execution limits throughput.

  - **SUT Idle:** The `bench-collector` is sitting at 0.21% CPU.

  - **Conclusion:** Locust is excellent for modeling user behavior, but it cannot generate the raw volume required to stress the Collector.

### Scenario B: Telemetrygen (Stress Testing)

Run the Go-based Telemetrygen tool.

```
docker run --rm \
  --network otel-bench-net \
  --name telemetrygen \
  ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  traces \
  --otlp-endpoint bench-collector:4317 \
  --otlp-insecure \
  --duration 30s \
  --rate 10000 \
  --workers 100
```

Flags explained:

- `traces`: Specifies the signal type to generate (can also be metrics or logs).

- `--otlp-endpoint`: The target collector address.

- `--rate`: Number of spans to generate per second.

- `--workers`: Concurrency level.

**Input Parameters:**

  - Rate: 10,000 (Spans generated per second)

  - Workers: 100 (Concurrent Goroutines)

**Observations:**

![Alt Text](img/telemetrygen.png)

As seen in the `docker stats` output:

  - **High Throughput:** The `telemetrygen` container is utilizing **540.25% CPU** (leveraging multiple cores), successfully pushing the target 10k spans/sec.

  - **SUT Utilization:** The `bench-collector` usage spiked to **56.73% CPU**.

  - **Conclusion:** We successfully shifted the load to the System Under Test. The collector is now doing significant work processing the incoming spans.

## Monitoring & Verification

**1. Collector Internal Metrics**

Metrics can be accessed at http://localhost:8888/metrics.

**Key Metrics:**

- `otelcol_receiver_accepted_spans_total`: Total spans successfully processed. In a 30s stress test, this should jump by millions.

- `otelcol_receiver_refused_spans_total`: CRITICAL. If this number rises, the collector has reached its limit (CPU/Memory saturation) and is dropping data.

**2. Resource Usage**

```
docker stats bench-collector
```

## References

- **Colelctor Installation**: https://opentelemetry.io/docs/collector/installation/
- **Collector Configuration:** https://opentelemetry.io/docs/collector/configuration/
- **Internal Telemetry:** https://opentelemetry.io/docs/collector/internal-telemetry/
- **No-op Exporter**: https://github.com/open-telemetry/opentelemetry-collector/tree/main/exporter/nopexporter
- **Load Generator**: https://opentelemetry.io/docs/demo/services/load-generator/
- **Load Generator Source:**: https://github.com/open-telemetry/opentelemetry-demo/tree/main/src/load-generator
- **Telemetrygen:**: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/cmd/telemetrygen