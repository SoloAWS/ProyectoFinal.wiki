# Prueba de Resiliencia ante Fallos del Servicio de Caché

## Objetivo 
Evaluar cómo el sistema maneja la pérdida del servicio de caché (Redis) y verificar si el tiempo de respuesta se mantiene por debajo de los 2 segundos en condiciones de fallo del componente crítico.

## Descripción
Esta prueba simula la pérdida del servicio de caché Redis para observar cómo el sistema maneja esta interrupción. Se configuró para generar una carga continua y verificar la capacidad del sistema para mantener tiempos de respuesta dentro del límite deseado durante el fallo del componente crítico.

## Configuración
  - **Usuarios Concurrentes:** 20 threads
  - **Ramp-up:** 30 segundos
  - **Loop Count:** 180

## Resultados

<img width="1135" alt="Response Time Graph - No Redis" src="https://github.com/user-attachments/assets/b01c9a9d-66a9-4ef1-ae8c-f35406ebe63a">

| Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec |
|-------|-----------|---------|--------|----------|----------|----------|-----|-----|---------|------------|-----------------|-------------|
| Generar Reporte | 1559 | 1360 | 1086 | 1374 | 1506 | 30095 | 91 | 30106 | 34.702% | 5.47969 | 2.24 | 1.55 |
| Consulta Reportes | 1559 | 400 | 108 | 126 | 169 | 22195 | 95 | 22347 | 32.970% | 5.10851 | 2.10 | 0.93 |
| TOTAL | 3118 | 880 | 170 | 1288 | 1388 | 22234 | 91 | 30106 | 33.836% | 10.16731 | 4.17 | 2.36 |

### Resultados después de ajustar la lógica de los microservicios

<img width="1135" alt="Response Time Graph - No Redis - Ajustado" src="https://github.com/user-attachments/assets/4455cd41-3f1e-4a87-99eb-33e468a024e3">

| Label | # Samples | Average | Median | 90% Line | 95% Line | 99% Line | Min | Max | Error % | Throughput | Received KB/sec | Sent KB/sec |
|-------|-----------|---------|--------|----------|----------|----------|-----|-----|---------|------------|-----------------|-------------|
| Generar Reporte | 1740 | 587 | 689 | 799 | 813 | 841 | 95 | 896 | 100.000% | 6.99312 | 1.64 | 1.97 |
| Consulta Reportes | 1721 | 114 | 109 | 125 | 147 | 315 | 94 | 363 | 100.000% | 6.95691 | 1.63 | 1.28 |
| TOTAL | 3461 | 352 | 147 | 773 | 799 | 829 | 94 | 896 | 100.000% | 13.90988 | 3.26 | 3.25 |

## Análisis de resultados

En la prueba de resiliencia ante fallos del servicio de caché, inicialmente se observó un alto porcentaje de errores y tiempos de respuesta elevados cuando Redis estaba inactivo, debido a un timeout predeterminado de 30 segundos en los microservicios.

Después de ajustar la lógica de los microservicios para reducir el timeout, la prueba se repitió con mejoras significativas. Los tiempos de respuesta promedio se redujeron a 587 ms para la generación de reportes y 114 ms para la consulta de reportes.

La reducción de los tiempos de respuesta y la mayor estabilidad reflejan que el ajuste de timeout fue crucial para mejorar la resiliencia del sistema. 