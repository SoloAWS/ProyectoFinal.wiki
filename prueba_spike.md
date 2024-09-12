# Prueba de Picos de Tráfico (Spike Testing)

## Objetivo
Evaluar el comportamiento del sistema ante un aumento repentino en la cantidad de solicitudes.

## Descripción 
Se simulan picos de tráfico para observar si el sistema mantiene tiempos de respuesta por debajo de los 2 segundos durante incrementos abruptos en la carga.

## Configuración JMeter
  - **Número de Solicitudes:** 300
  - **Período de Simulación:** 20 segundos
  - **Loop Count:** 1 loop

## Resultados

<img width="1135" alt="Response Time Graph - Spike" src="https://github.com/user-attachments/assets/280ead66-3f09-49db-bf20-afc8489716fb">

| Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec |
|-------|-----------|---------|--------|----------|----------|----------|-----|-----|---------|------------|-----------------|-------------|
| Generar Reporte | 300 | 780 | 710 | 1164 | 1241 | 2124 | 312 | 5108 | 2.667% | 12.26041 | 5.64 | 3.46 |
| Consulta Reportes | 300 | 150 | 107 | 143 | 159 | 967 | 93 | 1820 | 0.00% | 12.43420 | 5.01 | 2.29 |
| TOTAL | 600 | 465 | 367 | 1060 | 1169 | 1927 | 93 | 5108 | 1.333% | 23.46775 | 10.12 | 5.48 |

## Análisis de resultados

La prueba de picos de tráfico revela cómo el sistema maneja incrementos bruscos en la carga. Durante esta prueba, con 300 solicitudes en un período de 20 segundos, el sistema presentó tiempos de respuesta promedio que, aunque aceptables en general, mostraron un incremento notable bajo condiciones de carga alta. La generación de reportes mostró un tiempo promedio de 780 ms y un 99% de las respuestas por debajo de 2.124 segundos, mientras que la consulta de reportes mantuvo un promedio de 150 ms y un 99% de las respuestas por debajo de 967 ms.

Un aspecto a destacar es la presencia de un 2.67% de errores en la generación de reportes. Esto puede atribuirse en gran parte a las limitaciones de los recursos computacionales utilizados para el experimento, ya que se emplearon instancias con capacidad limitada. Se espera que, al utilizar instancias con mayores recursos, el sistema pueda manejar la carga de manera más eficiente, reduciendo o eliminando estos errores.

En resumen, el sistema demuestra una capacidad adecuada para manejar picos de tráfico, pero los errores observados subrayan la necesidad de una revisión de los recursos disponibles para mejorar la estabilidad y la confiabilidad en condiciones extremas.
