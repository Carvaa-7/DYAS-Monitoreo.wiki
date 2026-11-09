# Dashboard en Grafana

Dashboard **Tienda - Observabilidad** (http://localhost:3000) con tráfico generado por k6.

## Tráfico HTTP (método RED)

![Dashboard parte superior](images/04-dashboard.png)

| Panel | Qué se ve | Qué significa |
|---|---|---|
| **Peticiones por segundo** | inventario ~20 req/s, pedidos ~18 req/s | **Rate**: cuánto tráfico atiende cada servicio. |
| **Tasa de errores 5xx** | Línea plana en 0 % | **Errors**: no hay fallas del servidor. La línea roja es el umbral del 5 % de la alerta. |
| **Latencia p95** | pedidos ~3 ms, inventario ~1 ms | **Duration**: el pico al inicio es el calentamiento de la JVM. La línea roja es el umbral de 500 ms. |
| **Peticiones por endpoint y código** | Arriba los 200/201; abajo, cerca de cero, los 404 y 409 | Desglose por `uri` y `status`. Los 404/409 son errores del cliente (~8 % del tráfico). |

## Métricas de negocio y JVM (método USE)

![Dashboard parte inferior](images/04-dashboard-negocio-jvm.png)

| Panel | Qué se ve | Qué significa |
|---|---|---|
| **Pedidos por resultado (por minuto)** | ~500 confirmados por minuto y ~50 de cada error | Métrica propia `pedidos_total`. Cuadra con Prometheus (2518 en 5 min ≈ 500 por minuto). |
| **Stock del inventario** | teclado y mouse bajando desde ~50 K, audífonos ~30 K, monitor ~20 K, portátil en 0 | *Gauge* `inventario_stock`: baja con cada pedido confirmado. Portátil en 0 explica los 409. |
| **Memoria heap usada** | Forma de serrucho entre ~16 y ~80 MiB | **Utilización** de memoria: sube mientras se crean objetos y baja cuando pasa el recolector de basura de Java. |
| **Uso de CPU del proceso** | Menos de 1.5 % | **Utilización** de CPU: la carga de k6 es muy baja para los servicios. |

## Panel nuevo del equipo

Creamos el panel **Inventario: peticiones por segundo por endpoint** desde la interfaz de Grafana, lo exportamos como JSON (formato *Classic*) y reemplazamos el archivo `grafana/dashboards/tienda.json` del repositorio.

```promql
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

![Panel nuevo](images/04-panel-nuevo.png)

**Qué muestra:** el tráfico de inventario se divide en dos partes iguales de ~10 req/s: las consultas de stock que hace k6 (`/api/inventario/{producto}`) y las reservas que le pide pedidos (`/api/inventario/{producto}/reservas`). Sirve para ver qué parte de la carga de inventario viene de otro servicio.

**Evidencia de que quedó versionado:** después de `docker compose down -v` (que borra los datos de Grafana) y `docker compose up -d`, el panel siguió apareciendo, porque Grafana lo carga desde el archivo del repositorio:

![Panel después de recrear el stack](images/04-panel-recreado.png)
