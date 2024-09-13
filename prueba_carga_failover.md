# Prueba de Carga durante Failover

## Objetivo
Verificar el comportamiento del sistema bajo carga durante un failover.

## Herramientas
- Python 3.7+
- Requests library
- Docker
- Docker Compose
- Locust (para pruebas de carga)

## Preparación
1. Asegúrese de tener instalado Python 3.7+ y pip.
2. Instale las dependencias necesarias:
   ```
   pip install requests docker locust
   ```

## Procedimiento

1. Asegúrese de que todos los servicios estén en funcionamiento:
   ```
   docker-compose up -d
   ```

2. Inicie el script de prueba de carga:
   ```
   python test/load_failover_test.py
   ```

3. El script realizará las siguientes acciones:
   - Iniciar una prueba de carga moderada con Locust.
   - Monitorear el rendimiento del sistema.
   - Provocar un failover deteniendo el servicio principal.
   - Continuar monitoreando el rendimiento durante y después del failover.
   - Analizar los tiempos de respuesta y tasas de error antes, durante y después del failover.

4. Observe la salida del script para ver los resultados de la prueba.

## Resultados Esperados
- El sistema debe mantener un rendimiento aceptable durante la carga moderada.
- Durante el failover, puede haber un breve período de incremento en los tiempos de respuesta o errores.
- Después del failover, el sistema debe estabilizarse y mantener un rendimiento similar al inicial.


## Resultados Obtenidos

| Type | Name         | # reqs | # fails | Avg (ms) | Min (ms) | Max (ms) | Med (ms) | req/s | failures/s |
|------|--------------|--------|---------|----------|----------|----------|----------|-------|------------|
| POST | /incidentes/ | 562    | 0 (0%)  | 52       | 8        | 73       | 52       | 6.50  | 0.00       |
|      | Aggregated   | 562    | 0 (0%)  | 52       | 8        | 73       | 52       | 6.50  | 0.00       |



Estadísticas finales:
Requests: 572
Fallos: 0
Tiempo de respuesta medio: 52.08 ms
Tiempo de respuesta máximo: 73.68 ms