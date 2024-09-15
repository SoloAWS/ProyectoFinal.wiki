# Experimento 2

## Propósito

Validar que el sistema puede recuperarse en menos de 10 segundos utilizando redundancia activa y CQRS.

## Repositorio Experimento 2

En este enlace se encuentra el código utilizado en los microservicios de prueba: https://github.com/SoloAWS/experimento-2

## Configuración del Ambiente

1. Asegúrese de tener instalado Docker y Docker Compose.
2. Clone el repositorio del proyecto.
3. Navegue al directorio del proyecto.
4. Ejecute `docker-compose up --build` para iniciar todos los servicios.

Video demostración:

[![Video Experimento 2](https://www.youtube.com/watch?v=orJqUUksX5o)

### Arquitectura

![Modelos-Disponibilidad EC010 V2 drawio](https://github.com/user-attachments/assets/fa6f9ed3-0a7b-4f37-b120-3f7b07c1683b)

## Pruebas a Realizar

1. [Prueba de Failover](prueba_failover)
2. [Prueba de Consistencia](prueba_consistencia)
3. [Prueba de Carga durante Failover](prueba_carga_failover)

## Ejecución de las Pruebas

Siga los enlaces a cada prueba para ver las instrucciones detalladas de ejecución y los resultados esperados.

## Análisis de Resultados

Después de ejecutar todas las pruebas, compile los resultados en el archivo [analisis_resultados](analisis_resultados_exp2).



