# NGINX Load Balancing, Docker Scaling and Grafana k6

Telkom University | Cloud Computing & Containerization

## 1. Prepare and start the local stack

Install Docker with Compose and the native k6 CLI. Test on your own machine only.
Run the commands from the directory holding `compose.yaml`:

```sh
docker version
docker compose version
k6 version
docker compose up -d --build --scale backend=2
docker compose ps
curl -fsS http://127.0.0.1:8080/health
```

Expected: one NGINX container, two backend containers and a successful health response.
The backend listens internally on port 5000. Only NGINX publishes a port, on loopback.

## 2. Check that both replicas respond

Bash (macOS/Linux or Git Bash):

```sh
for i in 1 2 3 4 5 6; do
  curl -fsS http://127.0.0.1:8080/
  printf '\n'
done
```

PowerShell (Windows):

```powershell
1..6 | ForEach-Object { curl.exe -fsS http://127.0.0.1:8080/ }
```

Check for two distinct values of `served_by_container_id`. After a scale change,
restart NGINX to refresh the upstream addresses in this lab's static configuration.
Check the active container IDs using `docker compose ps`. If a request fails or
one replica never appears, look at `docker compose logs --tail=60 loadbalancer backend`,
verify readiness and repeat the check before benchmarking.

## 3. Benchmark

Run A (one replica), then B (four replicas), from the host:

```sh
docker compose up -d --scale backend=1
docker compose restart loadbalancer
docker compose ps
curl -fsS http://127.0.0.1:8080/health
k6 run tests/stress_test.js
```

```sh
docker compose up -d --scale backend=4
docker compose restart loadbalancer
docker compose ps
curl -fsS http://127.0.0.1:8080/health
k6 run tests/stress_test.js
```

After each scale change, repeat the request check (try 12 requests for four replicas).
The client should not see IDs of removed containers. If a threshold fails, save
the result anyway. That is a measurement, not a reason to discard the run.
Compare requests per second, average and p95 latency, and failed request percentage.
Keep the machine, workload, k6 script and port constant between runs. Run each
scenario three times and report the median for each metric. Optional extension:
measure two replicas three times as a third scenario (nine runs total).
All replicas share the same Docker host; a CPU bottleneck can limit or reverse the benefit.

## 4. Individual assignment

Parse the last three NIM digits as X, the last two as Y, and the final digit as Z.
Use the instructor-issued opaque LAB_ID. Keep your full NIM and name out of API
responses and evidence.

| Setting | Formula | Suffix 123 |
| --- | --- | --- |
| Host port | 8000 + X | 8123 |
| CPU iterations | 150000 + 100 × X | 162300 |
| Initial replicas | 2 + (Z modulo 2) | 3 |
| Scaled replicas | 4 + (Z modulo 3) | 4 |
| Peak VUs | 30 + Y | 53 |
| Hold duration | 30 seconds | 30 seconds |

Copy `.env.example` to `.env` and set LAB_ID, HOST_PORT and WORK_ITERATIONS.
Optionally set `COMPOSE_PROJECT_NAME=cloud-<lab-id>` using lowercase letters, digits
and hyphens so this stack is separate from the demo. Run commands in this project's
directory. If you do not set a different Compose project name, take down the
demo first. Set the initial replica count and check /work before testing:

```sh
docker compose up -d --build --scale backend=3
docker compose restart loadbalancer
curl -fsS http://127.0.0.1:8123/work
```

Change the replica count to 1, your initial count and your scaled count for the
three scenarios. After each change, restart NGINX, wait for the health response
and verify the replica IDs. Run the same k6 script three times per scenario with
your parameters (nine runs). Choose a new JSON filename for each trial:

```sh
k6 run -e LAB_PORT=8123 -e LAB_ID=LAB-X42 -e PEAK_VUS=53 --summary-export=initial-01.json tests/stress_test.js
docker stats --no-stream
```

For the individual extension, use only your final NIM digit. Perform this
separately from the scheduled nine benchmark runs.

| Final NIM digit | Challenge |
| --- | --- |
| 0–1 | Compare round robin and least connections on the same local stack. |
| 2–3 | Stop one local replica, observe routing, then restore it. |
| 4–5 | Compare two CPU limits with the same replica count and k6 profile. |
| 6–7 | Compare two CPU iteration counts with other settings unchanged. |
| 8–9 | Compare steady and spike traffic on the same local stack. |

Submit source with `.env.example`, benchmark JSONs, sanitized screenshots, your
report and a 4–5 minute demonstration through Moodle. Include your lab ID,
chosen settings, evidence of multiple replica IDs and an explanation of the
performance change. Keep your full NIM and secrets out of screenshots and do
not submit raw `.env`. The authenticated Moodle submission records your identity.

| Metric | 1 replica, median | Initial replicas, median | Scaled replicas, median |
| --- | --- | --- | --- |
| Requests/sec | | | |
| Average latency (ms) | | | |
| p95 latency (ms) | | | |
| Failed requests (%) | | | |

Rubric: setup and routing 25%, lab ID and checks 20%, benchmark and analysis 35%,
challenge and demonstration 20%.

## 5. Clean up

```sh
docker compose down
```

## Optional: track Docker DNS changes without restarts

With NGINX Open Source 1.27.3 or newer, the upstream pool can follow Docker
DNS changes. Replace the existing upstream block with:

```nginx
upstream backend_cluster {
    zone backend_cluster 64k;
    resolver 127.0.0.11 valid=5s ipv6=off;
    server backend:5000 resolve;
}
```

Apply the configuration once, then scale up and down without a restart. Allow
time for DNS refresh and verify the IDs of every active replica. If an older
image cannot load this configuration, use the static upstream and explicit
restart method from the main lab.

## Official references

- Docker Compose: https://docs.docker.com/reference/cli/docker/compose/up/
- NGINX upstream configuration: https://nginx.org/en/docs/http/ngx_http_upstream_module.html
- k6 stages and thresholds: https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/ramping-vus/
- k6 thresholds: https://grafana.com/docs/k6/latest/using-k6/thresholds/

This kit runs one Gunicorn worker per replica. The Docker/k6 integration still
needs a run on a machine with both tools installed.
# Cloud-Coimputing-class-Docker-K6
