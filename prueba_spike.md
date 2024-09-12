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
