# Correlación métrica → log → traza

Recorrido completo de diagnóstico con `tasaError=0.3` activado.

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` está en **Firing** (30.9 % en inventario y 18.2 % en pedidos) y el panel *Tasa de errores 5xx* supera el 5 % (ver [Alertas](Alertas)). Sabemos **que** algo falla, pero no en qué petición ni por qué.

## 2. El log de pedidos dice qué petición falló

```powershell
docker compose logs pedidos | Select-String ERROR | Select-Object -Last 2
```

```text
pedidos-1  | 2026-11-09T18:15:08.210Z ERROR 1 --- [pedidos] [nio-8081-exec-9] [8253d6376fc1916833cce18b691fa604-723aee1043481e75] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: El inventario respondió 500
```

- **traceId:** `8253d6376fc1916833cce18b691fa604`
- **spanId de pedidos:** `723aee1043481e75`

Pedidos solo sabe el **síntoma**: inventario le respondió 500.

## 3. El mismo traceId en inventario da la causa

```powershell
docker compose logs inventario | Select-String 8253d6376fc1916833cce18b691fa604
```

```text
inventario-1  | 2026-11-09T18:15:08.209Z ERROR 1 --- [inventario] [nio-8082-exec-5] [8253d6376fc1916833cce18b691fa604-55c36b1411c2a6c6] e.u.dyas.tienda.comun.ManejadorErrores : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

![Logs de pedidos e inventario](images/07-logs.png)

| | pedidos | inventario |
|---|---|---|
| Hora | 18:15:08.210 | 18:15:08.209 |
| traceId | `8253d6376fc1916833cce18b691fa604` | `8253d6376fc1916833cce18b691fa604` (el mismo) |
| spanId | `723aee1043481e75` | `55c36b1411c2a6c6` (distinto) |
| Mensaje | El inventario respondió 500 | Falla simulada en el servicio de inventario |

- **Mismo traceId:** es la misma petición; pedidos le pasó el traceId a inventario en el encabezado `traceparent`.
- **spanId distinto:** cada servicio registra su propio paso.
- Inventario falló **1 ms antes** que pedidos: primero falla inventario y después pedidos responde 503.

## 4. La traza muestra el recorrido

`http://localhost:16686/trace/8253d6376fc1916833cce18b691fa604`

![Traza con error](images/07-traza-error.png)

- Los **3 spans** tienen el ícono rojo de error: el error nació en inventario y se propagó hasta pedidos.
- El span de inventario muestra `error = true`, `exception = FallaSimuladaException`, `http.url = /api/inventario/teclado/reservas` y el evento con el mensaje y el stacktrace.
- Su **SpanID es `55c36b1411c2a6c6`**, exactamente el mismo que salió en el log de inventario: log y traza están conectados.

## Conclusión

| Paso | Señal | Qué nos dio |
|---|---|---|
| 1 | Métrica / alerta | **Que** hay un problema y qué tan grande es. |
| 2 | Log de pedidos | **En qué petición** (traceId) y el síntoma. |
| 3 | Log de inventario | **La causa**: falla simulada en inventario. |
| 4 | Traza en Jaeger | **El recorrido**: dónde nació el error y cómo se propagó. |
