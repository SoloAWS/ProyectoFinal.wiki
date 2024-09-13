# Pruebas de Redundancia Activa y CQRS

## Objetivo
Validar la efectividad de la redundancia activa y el patrón CQRS en la recuperación rápida del sistema tras una falla.

## Configuración del Ambiente de Pruebas

1. Asegúrese de tener instalado Docker y Docker Compose.
2. Clone el repositorio del proyecto.
3. Navegue al directorio del proyecto.
4. Ejecute `docker-compose up --build` para iniciar todos los servicios.

## Pruebas a Realizar

1. [Prueba de Failover](prueba_failover.md)
2. [Prueba de Consistencia](prueba_consistencia.md)
3. [Prueba de Carga durante Failover](prueba_carga_failover.md)

## Ejecución de las Pruebas

Siga los enlaces a cada prueba para ver las instrucciones detalladas de ejecución y los resultados esperados.

## Análisis de Resultados

Después de ejecutar todas las pruebas, compile los resultados en el archivo [analisis_resultados.md](analisis_resultados.md).