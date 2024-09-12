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
