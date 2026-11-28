# homelavv

Distributed host monitoring with a central HTTP API and web dashboard. The service collects current resource snapshots from multiple hosts.

## Architecture

The backend uses Java 21 and Spring Boot 3.5.16. Spring Integration MQTT and Eclipse Paho subscribe to `homelab/+/metrics` with QoS 1 and automatic reconnection through a Mosquitto broker. Python agents submit metrics over HTTP rather than MQTT. Both ingestion paths share a storage service backed by a `ConcurrentHashMap`, keyed by device ID, retaining the latest snapshot and server-side timestamp.

The JavaScript dashboard polls `/api/devices` and `/api/system` every five seconds. Devices become stale after 30 seconds. The Python agent uses psutil to collect CPU utilization, memory used in MB and root filesystem utilization. Its default device ID is the hostname and its default interval is five seconds.

Both ingestion paths accept this payload:

```json
{"deviceId":"server-01","cpu":12.5,"memoryUsedMb":2048,"diskUsedPercent":42}
```

| Method | Endpoint |
|---|---|
| POST | `/api/metrics` |
| GET | `/api/devices` |
| GET | `/api/devices/{deviceId}` |
| GET | `/api/system` |
| GET | `/ping` |

## Deployment

```bash
git clone https://github.com/tobitchz/homelavv.git
cd homelavv
docker compose up --build -d
```

The dashboard is available at `http://localhost:8080`; MQTT uses port 1883. The container build uses Eclipse Temurin 21 and the broker uses Mosquitto 2.

To run without containers, install Java 21 and start an MQTT broker:

```bash
./mvnw clean package
./mvnw spring-boot:run
```

`MQTT_BROKER_URL` defaults to `tcp://localhost:1883`.

## Agent

```bash
python3 -m pip install -r requirements-agent.txt
python3 monitor_agent.py --server-url http://SERVER_IP:8080/api/metrics --interval 5 --device-id server-01
```

The corresponding environment variables are `MONITOR_URL`, `MONITOR_INTERVAL` and `MONITOR_DEVICE_ID`.

## Tests

```bash
./mvnw test
python3 -m unittest discover -s tests
```

## Limitations

Metrics are stored in memory without historical persistence and are lost on restart. Component online indicators are static. HTTP ingestion is unauthenticated and the MQTT broker permits anonymous connections; deploy only on trusted networks.
