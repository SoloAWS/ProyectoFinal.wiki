# Prueba de Consistencia

## Objetivo
Asegurar que los datos se mantienen consistentes durante y después del failover.

## Herramientas
- Python 3.7+
- Requests library
- Docker
- Docker Compose

## Preparación
1. Asegúrese de tener instalado Python 3.7+ y pip.
2. Instale las dependencias necesarias si aún no lo ha hecho:
   ```
   pip install requests docker
   ```

## Procedimiento

1. Asegúrese de que todos los servicios estén en funcionamiento:
   ```
   docker-compose up -d
   ```

2. Ejecute el script de prueba:
   ```
   python test/consistency_test.py
   ```

3. El script realizará las siguientes acciones:
   - Crear un conjunto de incidentes antes de la falla.
   - Provocar un failover deteniendo el servicio principal.
   - Crear más incidentes después del failover.
   - Comparar los datos en ambos componentes (principal y redundante) para asegurar consistencia.

4. Observe la salida del script para ver los resultados de la prueba de consistencia.

## Resultados Esperados
- Todos los incidentes creados antes y después del failover deben estar presentes en ambos componentes.
- No debe haber discrepancias en los datos entre el componente principal y el redundante.

## Resultados Obtenidos
$ python test/consistency_test.py 
Creados 5 incidentes antes del failover
Servicio principal detenido.
Creados 5 incidentes después del failover
Servicio principal iniciado.
Prueba de consistencia exitosa: Todos los incidentes están presentes y son consistentes.