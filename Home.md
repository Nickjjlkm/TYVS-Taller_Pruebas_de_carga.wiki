# Taller de Pruebas de Carga y Rendimiento

Nicolás Salazar. Servicio de registro de votantes (POST /register). Objetivo: medir latencia, throughput y errores bajo carga, y verificar que el resultado de negocio siga siendo correcto.

## Escenarios y modelo de carga

| Escenario | Carga | Duración |
|---|---|---|
| baseline | 20 VUs constantes | 5 min |
| load | 0 a 200 VUs | 14 min |
| stress | 200 a 600 VUs | 10 min |

Los tres usan modelo cerrado: se fija el número de usuarios y el throughput depende de lo rápido que responda el servicio. En el modelo abierto (arrival) se fija la tasa de peticiones.

## SLO

p95 menor a 300 ms, p99 menor a 800 ms, errores menores al 1% y resultado de negocio incorrecto menor al 1%.

## Ejecución

Script [register_voter_k6.js](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_de_carga/blob/master/perf/scripts/register_voter_k6.js) con [voters.csv](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_de_carga/blob/master/perf/data/voters.csv). Se reinicia el servicio entre corridas para que los ids no salgan DUPLICATED. Servicio y k6 en el mismo portátil. El pipeline [perf.yml](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_de_carga/blob/master/.github/workflows/perf.yml) corre baseline en cada PR y falla si no se cumplen los umbrales.

## Resultados

| Escenario | Peticiones | req/s | p95 k6 | p95 servidor | Máx | Errores | SLO |
|---|---|---|---|---|---|---|---|
| baseline | 56.557 | 199 | 0,52 ms | 0,23 ms | 48 ms | 0 | Cumple |
| load | 1.431.304 | 1.704 | 0,52 ms | 0,21 ms | 73 ms | 0 | Cumple |
| stress | 2.619.695 | 4.366 | 0,60 ms | 0,23 ms | 102 ms | 5 | Cumple |

Frente a baseline, el p95 queda igual en load y sube 15% en stress. Los JSON están en [perf/results](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_de_carga/tree/master/perf/results).

El p95 del servidor (Actuator) es unos 0,3 ms menor que el de k6 en todos los escenarios. Esa diferencia es red local, Tomcat y el cliente. Como el servidor no se degrada, el cuello no está en el código de /register.

## Defectos

Ver [defectos.md](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_de_carga/blob/master/defectos.md).

## Conclusiones y mejoras

El servicio cumple el SLO con mucho margen, pero el estrés no lo saturó: el script espera 100 ms entre peticiones, así que cada VU hace máximo 10 por segundo y el límite lo pone el cliente. Para encontrar el límite real hay que repetir con SLEEP_MS=0 o con el escenario arrival. Otras mejoras: subir server.tomcat.accept-count y correr k6 en otra máquina.

## Reflexión

La métrica más sensible fue el máximo, que pasó de 48 a 102 ms mientras el p95 casi no cambió. El principal cuello fue el propio generador de carga. Del diseño cambiaría el acceso a datos: cada operación abre una conexión JDBC nueva, y con una base real eso sería lo primero en fallar; lo arreglaría con un pool.
