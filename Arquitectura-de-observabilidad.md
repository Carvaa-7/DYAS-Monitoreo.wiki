# Arquitectura de observabilidad

## Diagrama

```mermaid
flowchart LR
    k6["k6 / curl"] -->|POST /api/pedidos| P["pedidos :8081"]
    P -->|"reserva + traceparent"| I["inventario :8082"]
    P -. "spans OTLP :4318 (push)" .-> J["Jaeger :16686"]
    I -. "spans OTLP :4318 (push)" .-> J
    PR["Prometheus :9090"] -->|"GET /actuator/prometheus cada 5 s (pull)"| P
    PR -->|"GET /actuator/prometheus cada 5 s (pull)"| I
    PR --> AL["Alertas: TasaDeErroresAlta y LatenciaP95Alta"]
    G["Grafana :3000"] -->|PromQL| PR
    G -->|traceId| J
```

Las flechas muestran quién inicia la comunicación: las métricas las **va a buscar** Prometheus (modelo *pull*) y las trazas las **envía** cada servicio a Jaeger (modelo *push*).

Grafo de dependencias que Jaeger armó solo a partir de las trazas:

![System Architecture en Jaeger](images/05-arquitectura.png)

## Qué hace cada componente

| Componente | Qué hace |
|---|---|
| **pedidos** | Recibe los pedidos y le pide a inventario que reserve las unidades. Cuenta cada pedido en la métrica `pedidos_total`. |
| **inventario** | Guarda el stock y lo publica en `inventario_stock`. Tiene un simulador de fallas. |
| **Actuator + Micrometer** | Miden las peticiones HTTP y la JVM y las exponen en `/actuator/prometheus`. |
| **OpenTelemetry** | Crea un *span* por operación y los envía a Jaeger; propaga el `traceparent` entre servicios. |
| **Prometheus** | Lee las métricas cada 5 s y evalúa las alertas. |
| **Grafana** | Dibuja el dashboard; está versionado en el repositorio. |
| **Jaeger** | Arma las trazas y muestra cuánto tardó cada paso. |
| **k6** | Genera tráfico para que haya datos. |

## Los tres pilares

| Pilar | Dónde se ve | Para qué sirve |
|---|---|---|
| Métricas | Prometheus / Grafana | Saber **que** algo anda mal. |
| Trazas | Jaeger | Saber **dónde**. |
| Logs | `docker compose logs` | Saber **qué** pasó. |

El **traceId** une los tres: sale en cada log y es el identificador de la traza en Jaeger.
