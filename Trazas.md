# Trazas distribuidas con Jaeger

## Traza normal de POST /api/pedidos

En Jaeger: *Service* `pedidos`, *Span Name* `http post /api/pedidos`, **Find Traces**. La traza tiene **3 spans** de **2 servicios** con un solo traceId.

![Traza normal](images/05-traza-normal.png)

| Span | Servicio | Qué representa | Duración |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | La petición que llegó a pedidos (span raíz) | 2.7 ms |
| `http post` | pedidos | La llamada que pedidos le hace a inventario | 1.9 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | Esa misma llamada, vista desde inventario | 0.36 ms |

**Análisis:**
- El span de inventario es **hijo** del de pedidos aunque sean servicios distintos, porque pedidos le envía el traceId en el encabezado `traceparent`.
- **1.9 − 0.36 ≈ 1.5 ms** se pierden en la red y el manejo HTTP entre los dos contenedores.
- **2.7 − 1.9 = 0.8 ms** es el trabajo propio de pedidos.
- En condiciones normales pesa más la **comunicación entre servicios** que la lógica de cada uno.

## Traza lenta (latenciaMs=800)

```sh
curl.exe -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
```

Búsqueda con *Min Duration* = `500ms`:

![Traza lenta](images/05-traza-lenta.png)

| | Traza normal | Traza lenta |
|---|---|---|
| Duración total | 2.7 ms | **802 ms** |
| Span de inventario | 0.36 ms | **~800 ms** |

**Análisis:** la barra de inventario ocupa casi toda la traza. De los 802 ms, prácticamente 800 ms se pasan **dentro de inventario**; pedidos solo está esperando la respuesta. **El responsable de la lentitud es inventario.**

## ¿Sin trazas, cómo sabríamos dónde se fue el tiempo?

Con las métricas vimos que el p95 de **los dos** servicios subió a ~800 ms al mismo tiempo, así que no se sabía cuál era el culpable. Habría que comparar números a mano o agregar logs con tiempos en cada paso. Con dos servicios es posible; con diez sería adivinar. La traza lo muestra directamente en una sola petición.

## Grafo de arquitectura (System Architecture)

![pedidos → inventario](images/05-arquitectura.png)

- **pedidos → inventario (4842):** llamadas de pedidos a inventario que Jaeger vio en las trazas. Jaeger dibujó la arquitectura solo.
- **pedidos → pedidos (4854):** la relación entre el span raíz de pedidos y su span hijo `http post`, que son del mismo servicio.

> En Jaeger no aparecen trazas de `/actuator`: `TrazasConfig` las filtra para no llenar Jaeger con las lecturas de Prometheus y los healthchecks de Docker.
