# Alertas

Reglas definidas en `prometheus/alertas.yml` (no se modificaron):

| Alerta | Condición | for | Severidad |
|---|---|---|---|
| `TasaDeErroresAlta` | Más del 5 % de las peticiones de un servicio terminan en 5xx | 30 s | crítica |
| `LatenciaP95Alta` | El p95 de la latencia de un servicio supera 500 ms | 30 s | advertencia |

Ciclo de una alerta: **Inactive** → se cumple la condición → **Pending** → se sigue cumpliendo durante `for` → **Firing** → deja de cumplirse → **Inactive**.

## Estado inicial: Inactive

![Alertas inactivas](images/06-alertas-inactive.png)

## TasaDeErroresAlta

```sh
curl.exe -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
```

La alerta pasó a **Firing** con una instancia por servicio:

![TasaDeErroresAlta en Firing](images/06-errores-firing.png)

| Servicio | Value | Significado |
|---|---|---|
| inventario | 0.309 | 30.9 % de sus peticiones terminan en 5xx (simulamos 30 %) |
| pedidos | 0.182 | 18.2 %: pedidos responde 503 cuando inventario le falla |

Pedidos no tiene errores simulados: el error **se propaga** desde inventario. Su porcentaje es menor porque solo los `POST /api/pedidos` llaman a inventario.

Panel **Tasa de errores 5xx** en el mismo intervalo, por encima de la línea roja del 5 %:

![Panel de errores](images/06-panel-errores.png)

## LatenciaP95Alta

```sh
curl.exe -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
```

Esta llamada reemplaza la configuración completa: la tasa de error vuelve a 0. Inventario pasó primero a **Firing** y pedidos estaba en **Pending** unos segundos detrás, porque solo se pone lento como consecuencia:

![Latencia Pending y Firing](images/06-latencia-pending-firing.png)

Poco después las dos instancias en **Firing** (inventario 0.80 s, pedidos 0.797 s). En la misma captura `TasaDeErroresAlta` ya volvió a **Inactive** sola:

![LatenciaP95Alta en Firing](images/06-latencia-firing.png)

Panel **Latencia p95**: salta de ~0 a ~800 ms, por encima de la línea de 500 ms. Las dos líneas van superpuestas porque pedidos es lento por culpa de inventario:

![Panel de latencia](images/06-panel-latencia.png)

## De vuelta a Inactive

```sh
curl.exe -s -X DELETE http://localhost:8082/api/fallas
```

Después de 1–2 minutos (lo que tarda la ventana `[1m]` en olvidar los datos anteriores) las dos alertas volvieron a **Inactive**:

![Alertas inactivas al final](images/06-alertas-inactive-final.png)
