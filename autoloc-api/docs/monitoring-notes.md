# Monitoring notes

## Architecture
Spring Boot Actuator exposes health and metrics. Micrometer formats them for Prometheus. Prometheus scrapes /actuator/prometheus every 5 seconds and stores the metrics. Grafana reads from Prometheus and shows them in a dashboard.

## Metrics chosen
- jvm_memory_used_bytes: memory used by the JVM.
- process_cpu_usage: CPU used by the application.
- http_server_requests_seconds_count (rate): number of requests per second.
- jvm_threads_live_threads: number of live threads.

## Issue resolved
Prometheus initially showed the autoloc-api target as DOWN. I checked that the Spring Boot application was running and verified that the Actuator Prometheus endpoint was accessible. I also ensured that the Actuator endpoints were permitted in Spring Security. After correcting the configuration and refreshing Prometheus, the target status changed to UP.