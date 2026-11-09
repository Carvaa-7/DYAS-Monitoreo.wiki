# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software – Universidad de La Sabana (2026).

## Integrante

| Nombre | Correo institucional |
|---|---|
| David Carvajal | davidcave@unisabana.edu.co |

## Propósito

En este taller instrumentamos una tienda de dos servicios (`pedidos` e `inventario`, en Java 21 + Spring Boot 4.1) y la levantamos con Docker Compose junto a un stack de observabilidad:

- **Prometheus** recolecta las métricas y evalúa las alertas.
- **Grafana** muestra el dashboard *Tienda - Observabilidad*.
- **Jaeger** recibe las trazas distribuidas que envían los servicios por OpenTelemetry (OTLP).

El objetivo es poder responder con datos tres preguntas: **¿el sistema está bien?** (métricas y alertas), **¿dónde está el problema?** (trazas) y **¿qué pasó exactamente?** (logs con traceId).

## Cómo levantarlo

```sh
git clone https://github.com/Carvaa-7/DYAS-Monitoreo.git
cd DYAS-Monitoreo
mvn -B verify                 # 47 pruebas en verde y cobertura >= 80 %
docker compose up -d --build  # pedidos, inventario, Prometheus, Grafana y Jaeger
docker compose run --rm k6    # tráfico de prueba
```

Pruebas unitarias en verde (47 pruebas, 0 fallos):

![mvn verify](images/00-mvn-verify.png)

Los cinco contenedores arriba (los cuatro con healthcheck en *healthy*):

![docker compose ps](images/00-compose-ps.png)

## Contenido

1. [Arquitectura de observabilidad](Arquitectura-de-observabilidad)
2. [Métricas y PromQL](Metricas)
3. [Dashboard en Grafana](Dashboard)
4. [Trazas distribuidas](Trazas)
5. [Alertas](Alertas)
6. [Correlación métrica → log → traza](Correlacion)
7. [Reflexión final](Reflexion-final)
