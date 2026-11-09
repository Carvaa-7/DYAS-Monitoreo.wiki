# Métricas y PromQL

## Targets

Los dos servicios aparecen en **UP** dentro del job `tienda` (2/2 up). Prometheus lee sus métricas cada 5 segundos.

![Targets en UP](images/03-targets.png)

## Consulta 3 – Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 3](images/03-consulta3.png)

**Resultado:** inventario ≈ **20 req/s**, pedidos ≈ **18.3 req/s**.

**Interpretación:** es el *throughput* de cada servicio en el último minuto, sin contar las lecturas de Prometheus. k6 hace 10 iteraciones por segundo; inventario recibe 2 peticiones por iteración (consulta de stock y reserva). Pedidos recibe un poco menos porque el `GET` del pedido solo se hace cuando el pedido quedó creado.

## Consulta 5 – Errors (fracción de errores 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Sin fallas el resultado es **"Empty query result"**:

![Consulta 5 sin errores](images/03-consulta5-sin-errores.png)

**Interpretación:** no es un error de la consulta. Como no hay ninguna petición con código 5xx, no hay nada que dividir y Prometheus no devuelve nada. Los 404 y 409 no cuentan porque son errores del cliente.

Con `tasaError=0.3` activado, la misma expresión (la usa la alerta `TasaDeErroresAlta`) dio **30.9 %** en inventario y **18.2 %** en pedidos (columna *Value*):

![Consulta 5 con errores](images/06-errores-firing.png)

## Consulta 6 – Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![Consulta 6](images/03-consulta6.png)

**Resultado:** pedidos ≈ **3.5 ms**, inventario ≈ **1 ms**. El 95 % de las peticiones tardó menos que eso. Pedidos tarda más porque espera a inventario. El pico inicial es el calentamiento de la JVM. Ambos muy por debajo del umbral de 500 ms.

## Consulta 7 – Pedidos por resultado (métrica de negocio)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![Consulta 7](images/03-consulta7.png)

| Resultado | Pedidos en 5 min |
|---|---|
| confirmado | ≈ 2518 |
| sin_stock | ≈ 240 |
| producto_inexistente | ≈ 242 |

**Interpretación:** de cada 13 productos que elige k6, 11 tienen stock, 1 no tiene y 1 no existe; por eso ~85 % se confirma. Esta métrica no la da Spring: la escribe el equipo en `PedidoService` con un `Counter`, y es la que le importa al negocio.
