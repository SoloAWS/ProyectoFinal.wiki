# Experimento 1

## 1. Título del experimento:

| Atributo | Descripción |
|----------|-------------|
| Título | Recuperación rápida de incidentes mediante redundancia activa y CQRS |
| Propósito | Validar que el sistema puede recuperarse en menos de 10 segundos utilizando redundancia activa y CQRS |
| Resultados esperados | Confirmar que el sistema puede recuperar la operación en menos de 10 segundos tras detectar una falla en el 99% de las veces |
| Recursos requeridos | Python, FastAPI |
| Elementos de arquitectura involucrados | Gestión de incidentes (Comandos de Incidentes - Principal y Redundante), Receptor, API Gateway |
| Esfuerzo estimado | 23 horas |

## 2. Hipótesis de diseño:

|Hipótesis de diseño| |
|-----------------------|-----------------------------------|
| Punto de sensibilidad |   Tiempo de recuperación del sistema tras una falla (menos de 10 segundos) validando el uso de redundancia activa y CQRS||
|Historia de arquitectura asociada| Como **empresa registrada**, cuando **solicito un informe consolidado** dado que **el sistema está en operación normal**, quiero **que el reporte se genere en menos de 2 segundos** para **poder acceder a la información solicitada de manera rápida y oportuna**. Esto debe suceder **el 99.9% de las veces**.|
| Nivel de incertidumbre | Medio |

## 3. Estilos de arquitectura asociados:

| Estilo | Análisis |
|--------|----------|
| Microservicios | Favorece: Escalabilidad, Modificabilidad. Desfavorece: Puede introducir latencia adicional entre servicios |
|Capas|Favorece: Separación de responsabilidades, Mantenibilidad. Desfavorece: Puede aumentar la complejidad y el tiempo de respuesta si hay muchas capas|

## 4. Tácticas de arquitectura asociadas:

| Táctica | Descripción |
|---------|-------------|
| Múltiples copias (Caché) | Almacenar copias de reportes generados recientemente para reducir tiempo de respuesta |

## 5. Patrón de arquitectura asociadas:

| Patrón| Descripción |
|---------|-------------|
| Patrón SRP | Separar responsabilidades de generación y consulta de reportes para optimizar cada proceso |

## 7. Listado de componentes (Microservicios) involucrados:

| Componente | Propósito y comportamiento esperado | Tecnología Asociada |
|------------|-------------------------------------|---------------------|
| Generación de Reportes | Crear nuevos reportes y almacenarlos en caché | Python, Fast API |
| Consulta de Reportes | Recuperar reportes del caché o solicitar generación | Python, Fast API |
| Gestión de incidentes | Recuperar los incidentes de un cliente en particular | Python, Fast API |
| Caché de Reportes | Almacenar temporalmente reportes generados | Redis |
| API Gateway | Enrutar solicitudes a los servicios apropiados | Python, Fast API |

## 6. Listado de conectores involucrados:

| Conector | Comportamiento deseado | Tecnología Asociada |
|----------|------------------------|---------------------|
| REST API | Comunicación entre API Gateway y microservicios | HTTP/JSON |
| Caché | Acceso rápido a reportes almacenados | Redis Client |

## 7. Tecnología asociada con el experimento:

| Categoría | Tecnología |
|-----------|------------|
| Lenguajes de programación | Python |
| Plataforma de despliegue | Local/Docker |
| Caché | Redis |
| Herramientas de análisis | JMeter |
| Frameworks | FastAPI |

## 8. Distribución de actividades por integrante:

| Integrante | Tareas a realizar | Esfuerzo Estimado |
|------------|-------------------|-------------------|
| David | Configurar entorno de pruebas y herramientas de monitoreo | 5h |
| Daniela | Implementar lógica de caché en el servicio de Consulta de Reportes | 7h |
| Oscar | Desarrollar prueba de carga con JMeter | 6h |
| Sebastian | Implementar lógica de generación de reportes e integración con caché | 7h |

Este experimento permitirá validar si la arquitectura propuesta, utilizando el patrón SRP y la táctica de caché, puede cumplir con el requisito de generar reportes en menos de 2 segundos en el 99% de las solicitudes.