# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad?

El **monitoreo** responde preguntas que ya sabíamos que íbamos a hacer: ¿el servicio está arriba?, ¿más del 5 % de las peticiones falla?, ¿el p95 pasa de 500 ms? En el taller eso son `up{job="tienda"}` y las dos reglas de `alertas.yml`: se configuran antes y avisan.

La **observabilidad** es poder responder preguntas **nuevas** con los datos que el sistema ya produce, sin cambiar el código. Cuando activé `latenciaMs=800`, la alerta `LatenciaP95Alta` se disparó para **pedidos y para inventario** casi al mismo tiempo (~800 ms los dos). El monitoreo solo decía "los dos están lentos". Para saber por qué tuve que hacer una pregunta que nadie había configurado: ¿en qué servicio se va el tiempo de esta petición? La traza en Jaeger lo respondió: casi todo el tiempo estaba en el span de inventario y pedidos solo esperaba. Con los errores pasó igual: la métrica decía "30.9 % de error" y el traceId en los logs me llevó a la causa exacta ("Falla simulada en el servicio de inventario").

En resumen: el monitoreo dice **que** algo está mal; la observabilidad permite averiguar **dónde y por qué**.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio esconde a los usuarios que peor la pasan. Si 95 peticiones tardan 10 ms y 5 tardan 2 s, el promedio es 110 ms: un número que parece aceptable pero que no describe a ningún usuario real, mientras 1 de cada 20 personas espera 2 segundos. El p95 dice "el 95 % tardó menos de X", así que habla directamente del grupo lento. Por eso los SLO y la alerta `LatenciaP95Alta` usan p95. Para calcularlo, Micrometer publica los *buckets* del histograma y PromQL los convierte en percentil con `histogram_quantile`.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son fallas del sistema. Un **404** (`tablet` no existe) y un **409** (`portatil` sin stock) son respuestas **correctas**: el servicio funcionó y le dijo la verdad al cliente. Un **5xx** sí significa que el servidor falló haciendo algo que debía poder hacer. Si contaran los 4xx, la alerta dependería de lo que hacen los usuarios (en mi práctica eran ~16 % del tráfico) y se dispararía sin que haya nada que arreglar. Una buena alerta debe tener una acción clara para el equipo. Igual los 4xx se siguen viendo en el dashboard y en `pedidos_total{resultado="sin_stock"}`, porque al negocio sí le interesa cuántas ventas se pierden.

## 4. ¿Qué pasaría con las trazas si InventarioClienteHttp usara RestClient.create()?

La llamada a inventario seguiría funcionando igual, pero la traza **se partiría en dos**. `RestClient.create()` crea un cliente sin la instrumentación que Spring Boot le agrega al `RestClient.Builder` inyectado. Entonces:

- No se crearía el span `http post` de la llamada saliente en pedidos.
- No se enviaría el encabezado `traceparent`, así que inventario crearía una traza **nueva** con otro traceId.

En Jaeger se verían dos trazas sueltas sin relación, y el grafo `pedidos → inventario` desaparecería. Se perdería justo lo que hice en las páginas de Trazas y Correlación: ver en qué servicio se va el tiempo y seguir un error de pedidos a inventario con el mismo traceId.

## 5. ¿Qué habría que agregar para la bonificación de observabilidad de la entrega 3?

1. **Instrumentar cada servicio** del proyecto: Actuator, `micrometer-registry-prometheus` y `spring-boot-starter-opentelemetry` (o el SDK de OpenTelemetry y un cliente de Prometheus si hay servicios en otro lenguaje).
2. **Prometheus** con los *targets* de nuestros servicios, todos en **UP**.
3. **Dashboard aprovisionado desde el repo** con throughput, tasa de error y latencia p95 de cada servicio, y una línea con el umbral de nuestro SLO del Corte 2.
4. **Al menos una métrica de negocio propia** de nuestro dominio, con su panel.
5. **Al menos una regla de alerta** sobre errores o latencia, con `for:` para no avisar por picos.
6. **Trazas que crucen al menos dos servicios**, usando siempre los clientes HTTP inyectados para no cortar la propagación.
7. **Logs con traceId** y, si se elige esa vía, centralizados con **Grafana Loki**.

Lo que más me llevo es que la observabilidad hay que meterla desde el inicio y versionarla como código: con este stack, cualquiera levanta los mismos dashboards y alertas con un solo `docker compose up`, como comprobé al recrear el stack y ver que mi panel seguía ahí.
