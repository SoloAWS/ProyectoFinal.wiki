# Prueba de Soaking con Carga Moderada para Evaluar Estabilidad y Rendimiento

## Objetivo 
Evaluar la estabilidad y el rendimiento del sistema bajo una carga continua moderada.

## Descripción:
La prueba de soaking simula una tasa de solicitudes constante para detectar posibles degradaciones en el rendimiento a largo plazo y verificar la estabilidad del sistema.

## Configuración JMeter:
  - **Usuarios Concurrentes:** 20 threads
  - **Ramp-up:** 30 segundos
  - **Loop Count:** 180

## Resultados

<img width="1135" alt="Response Time Graph - Soak" src="https://github.com/user-attachments/assets/c516e9a0-eec9-4008-a434-a4c65c746b3e">

| Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec |
|-------|-----------|---------|--------|----------|----------|----------|-----|-----|---------|------------|-----------------|-------------|
| Generar Reporte | 1836 | 995 | 1077 | 1338 | 1459 | 2135 | 93 | 2189 | 3.214% | 6.16300 | 2.82 | 1.74 |
| Consulta Reportes | 1836 | 114 | 107 | 117 | 133 | 325 | 94 | 384 | 0.109% | 6.16780 | 2.49 | 1.14 |
| TOTAL | 3672 | 555 | 165 | 1240 | 1338 | 1926 | 93 | 2189 | 1.661% | 12.28028 | 5.28 | 2.87 |


## Análsis de resultados

La prueba de soaking con carga moderada demostró que el sistema mantiene una estabilidad razonable y rendimiento aceptable bajo carga continua. Con 20 usuarios concurrentes y 180 ciclos de solicitud, el sistema mostró tiempos de respuesta promedio de 995 ms para la generación de reportes y 114 ms para la consulta de reportes. Sin embargo, se observó un 3.21% de errores en la generación de reportes, lo que se atribuye a las instancias de cómputo con recursos limitados utilizadas en el experimento. A pesar de esto, el throughput de 12.28 transacciones por segundo sugiere que el sistema maneja bien la carga. Para reducir los errores y mejorar el rendimiento, utilizaremos instancias con mayores recursos.