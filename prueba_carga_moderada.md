# Prueba de Carga con Incremento Moderado

## Objetivo
Evaluar el rendimiento del sistema bajo una carga moderada de usuarios concurrentes.

## Descripción 
Esta prueba simula un aumento progresivo de usuarios para observar el comportamiento del sistema con múltiples solicitudes simultáneas y verificar si el tiempo de respuesta se mantiene por debajo de los 2 segundos.

## Configuración JMeter
  - **Usuarios Concurrentes:** 650 threads
  - **Ramp-up:** 60 segundos
  - **Solicitudes por Usuario:** 1 solicitud por usuario
  - **Loop Count:** 1 loop

## Resultados
