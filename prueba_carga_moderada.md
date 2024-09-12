# Prueba de Carga Alta con Incremento Moderado

## Objetivo
Evaluar el rendimiento del sistema bajo una carga alta con un incremento moderado de usuarios concurrentes.

## Descripción 
Esta prueba simula un aumento progresivo de usuarios para observar el comportamiento del sistema con múltiples solicitudes simultáneas y verificar si el tiempo de respuesta se mantiene por debajo de los 2 segundos.

## Configuración JMeter
  - **Usuarios Concurrentes:** 650 threads
  - **Ramp-up:** 60 segundos
  - **Solicitudes por Usuario:** 1 solicitud por usuario
  - **Loop Count:** 1 loop

## Resultados

<img width="2241" alt="Response Time Graph - Basica" src="https://github.com/user-attachments/assets/f75c2ea7-3b8f-4959-af30-60b730ad4fe9">



| Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec |
|-------|-----------|---------|--------|----------|----------|----------|-----|-----|---------|------------|-----------------|-------------|
| Generar Reporte | 650 | 438 | 384 | 513 | 652 | 1631 | 334 | 1936 | 0.000% | 10.81963 | 5.01 | 3.05 |
| Consulta Reportes | 650 | 107 | 107 | 114 | 118 | 131 | 94 | 176 | 0.000% | 10.86411 | 4.38 | 2.01 |
| TOTAL | 1300 | 272 | 176 | 459 | 513 | 1087 | 94 | 1936 | 0.000% | 21.24391 | 9.20 | 4.96 |

## Análisis de resultados

Los resultados de la prueba de carga con un incremento moderado proporcionan una visión detallada del rendimiento del sistema bajo condiciones de uso simultáneo. Con 650 usuarios concurrentes y un tiempo de ramp-up de 60 segundos, el sistema mostró un rendimiento aceptable con tiempos de respuesta promedio para la generación de reportes y consulta de reportes significativamente por debajo del umbral de 2 segundos. 

La generación de reportes tuvo un tiempo de respuesta promedio de 438 ms, con un 99% de las respuestas por debajo de 1.631 segundos, mientras que la consulta de reportes mantuvo un promedio de 107 ms y un 99% de las respuestas por debajo de 131 ms. La tasa de errores fue del 0%, lo que indica que no hubo fallos durante la prueba. 

Estos resultados confirman que el sistema cumple con el requisito de generar y consultar reportes en menos de 2 segundos en un escenario de carga moderada, validando así la efectividad de la arquitectura implementada.

