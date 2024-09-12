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

<img width="1135" alt="Response Time Graph - No Redis - Ajustado" src="https://github.com/user-attachments/assets/4455cd41-3f1e-4a87-99eb-33e468a024e3">

