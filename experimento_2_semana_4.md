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
|Historia de arquitectura asociada| Como usuario final, cuando creo un nuevo incidente y el sistema falla, quiero que el sistema se recupere en menos de 10 segundos para poder continuar utilizando la aplicación sin interrupciones significativas. Esto debe suceder el 99.9% de las veces.|
| Nivel de incertidumbre | Medio |

## 3. Estilos de arquitectura asociados:

| Estilo | Análisis |
|--------|----------|
| Microservicios | Favorece: Escalabilidad, Disponibilidad. Desfavorece: Introduce complejidad en la gestión de fallas |
|Capas|Favorece: Separación de responsabilidades, Mantenibilidad. Desfavorece: Puede aumentar la complejidad y el tiempo de respuesta si hay muchas capas|

## 4. Tácticas de arquitectura asociadas:

| Táctica | Descripción |
|---------|-------------|
| Redundancia activa | Permite la recuperación rápida del sistema al tener instancias redundantes en operación simultánea. Si una falla, la otra toma su lugar sin interrumpir el servicio |

## 5. Patrón de arquitectura asociadas:

| Patrón| Descripción |
|---------|-------------|
| Patrón SRP | Separar las responsabilidades de comandos y consultas para mejorar la escalabilidad y permitir una recuperación rápida en caso de fallas en los comandos |

## 7. Listado de componentes (Microservicios) involucrados:

| Componente | Propósito y comportamiento esperado | Tecnología Asociada |
|------------|-------------------------------------|---------------------|
| Comandos de Incidentes (Principal) | Procesar comandos relacionados con la creación y actualización de incidentes | Python, Fast API |
| Comandos de Incidentes (Redundante) | Suplir al principal en caso de falla para asegurar la disponibilidad | Python, Fast API |
| Receptor | Redirigir comandos al componente activo (principal o redundante) | Integrado en API Gateway |
| API Gateway | Enrutar solicitudes a los servicios apropiados | Python, Fast API |

## 6. Listado de conectores involucrados:

| Conector | Comportamiento deseado | Tecnología Asociada |
|----------|------------------------|---------------------|
| REST API | Comunicación entre API Gateway y microservicios | HTTP/JSON |
| Redundancia | Asegurar la continuidad del servicio en caso de falla | Configuración de red en el API Gateway |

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