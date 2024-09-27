# Lecciones Aprendidas del Proyecto 1

## 1. Selección de Tecnologías

La elección cuidadosa de tecnologías fue crucial para el éxito del proyecto. Aprendimos que:

- Es importante considerar no solo las capacidades técnicas, sino también la curva de aprendizaje del equipo y el soporte a largo plazo de las tecnologías.
- La alineación de las tecnologías con los requisitos del proyecto y los atributos de calidad es fundamental.
- La flexibilidad y escalabilidad de las tecnologías elegidas impactan significativamente en la capacidad del proyecto para adaptarse a cambios futuros.

## 2. Automatización de Experimento

La automatización del experimento utilizando Docker Compose fue uno de nuestros mayores aciertos en este proyecto. Esto nos permitió:

- Crear un ambiente de desarrollo consistente y fácilmente replicable.
- Facilitar la ejecución repetida de pruebas, mejorando la confiabilidad de los resultados.
- Reducir significativamente el tiempo de configuración y la posibilidad de errores humanos.
- Mejorar la capacidad del equipo para iterar rápidamente sobre el diseño y la implementación.

### Docker Compose utilizado:

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v2.5
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--accesslog=true"
      - "--tracing.jaeger=true"
      - "--tracing.jaeger.samplingServerURL=http://jaeger:5778/sampling"
      - "--tracing.jaeger.localAgentHostPort=jaeger:6831"
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    depends_on:
      - jaeger
    networks:
      - app-network

  jaeger:
    image: jaegertracing/all-in-one:1.35
    environment:
      - COLLECTOR_ZIPKIN_HOST_PORT=:9411
      - COLLECTOR_OTLP_ENABLED=true
    ports:
      - "5775:5775/udp"
      - "6831:6831/udp"
      - "6832:6832/udp"
      - "5778:5778"
      - "16686:16686"
      - "14250:14250"
      - "14268:14268"
      - "14269:14269"
      - "9411:9411"
    networks:
      - app-network

  comandos_principal:
    build: ./comandos_incidentes_principal
    environment:
      - JAEGER_AGENT_HOST=jaeger
      - JAEGER_AGENT_PORT=6831
      - JAEGER_SERVICE_NAME=comandos_principal
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.comandos_principal.rule=PathPrefix(`/incidentes`)"
      - "traefik.http.services.comandos_principal.loadbalancer.server.port=8001"
    depends_on:
      - db
      - jaeger
    networks:
      - app-network

  comandos_redundante:
    build: ./comandos_incidentes_redundante
    environment:
      - JAEGER_AGENT_HOST=jaeger
      - JAEGER_AGENT_PORT=6831
      - JAEGER_SERVICE_NAME=comandos_redundante
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.comandos_redundante.rule=PathPrefix(`/incidentes`)"
      - "traefik.http.services.comandos_redundante.loadbalancer.server.port=8002"
    depends_on:
      - db
      - jaeger
    networks:
      - app-network

  consultas:
    build: ./consultas_incidentes
    environment:
      - JAEGER_AGENT_HOST=jaeger
      - JAEGER_AGENT_PORT=6831
      - JAEGER_SERVICE_NAME=consultas
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.consultas.rule=PathPrefix(`/consultas`)"
      - "traefik.http.services.consultas.loadbalancer.server.port=8003"
    depends_on:
      - db
      - jaeger
    networks:
      - app-network

  db:
    image: postgres:13
    environment:
      POSTGRES_USER: username
      POSTGRES_PASSWORD: password
      POSTGRES_DB: incidentes_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    networks:
      - app-network

volumes:
  postgres_data:

networks:
  app-network:
    driver: bridge
```

### Descripción de los Servicios Utilizados


![diagrama](https://github.com/user-attachments/assets/d4386886-bb1b-4005-956b-c846cb33e34a)

1. Traefik: Proxy reverso y balanceador de carga

   ![image](https://github.com/user-attachments/assets/e77d1a7c-25b3-418d-a399-66f3bc1a08b2)
   - Gestiona el enrutamiento de solicitudes a los servicios apropiados.
   - Proporciona un dashboard para monitoreo.

2. Jaeger: Sistema de rastreo distribuido

   ![image](https://github.com/user-attachments/assets/05251ac7-6002-44cb-937c-1c5947f536d9)
   - Permite el seguimiento de solicitudes a través de múltiples servicios.
   - Ayuda en la identificación de cuellos de botella y problemas de rendimiento.

3. Comandos Principal y Redundante: Servicios de gestión de incidentes
   - Implementan la lógica de negocio para el manejo de incidentes.
   - Utilizan un enfoque de redundancia para mejorar la disponibilidad.

4. Consultas: Servicio de consulta de incidentes
   - Proporciona endpoints para la recuperación de información sobre incidentes.

5. PostgreSQL: Base de datos relacional
   - Almacena los datos de incidentes y otra información relevante del sistema.

La implementación de estos servicios en contenedores Docker, orquestados por Docker Compose, nos permitió crear un ambiente de desarrollo y pruebas altamente reproducible. Esto facilitó enormemente la ejecución de nuestros experimentos de arquitectura y la validación de nuestras decisiones de diseño.

La capacidad de levantar todo el ambiente con un simple comando `docker-compose up` demostró ser invaluable para la productividad del equipo y la consistencia de los experimentos.

## 3. Definición de Requisitos de Calidad

La definición clara y precisa de los requisitos de calidad fue fundamental:

- Ayudó a guiar las decisiones de diseño y arquitectura desde el inicio del proyecto.
- Permitió crear escenarios de calidad concretos que sirvieron como criterios de evaluación objetivos.
- Facilitó la comunicación entre el equipo técnico y los stakeholders sobre las expectativas del sistema.
- Sirvió como base para la definición de pruebas y métricas de éxito del proyecto.

## 4. Refinamiento de Modelos

El proceso iterativo de refinamiento de modelos de arquitectura fue muy valioso:

- Permitió una evolución gradual del diseño, incorporando nuevos insights a medida que se profundizaba en el problema.
- Ayudó a identificar y resolver inconsistencias o problemas potenciales temprano en el proceso de diseño.
- Mejoró la comunicación dentro del equipo y con los stakeholders al proporcionar representaciones visuales claras de la arquitectura.
- Facilitó la trazabilidad entre los requisitos, las decisiones de diseño y la implementación final.

## 5. Selección de Patrones y Tácticas

La selección cuidadosa de patrones arquitectónicos y tácticas de diseño fue crucial:

- Permitió abordar los requisitos de calidad de manera sistemática y probada.
- Proporcionó un vocabulario común para discutir soluciones de diseño dentro del equipo.
- Ayudó a anticipar y mitigar potenciales problemas de diseño basados en la experiencia documentada en los patrones.
- Facilitó la justificación de decisiones de diseño ante los stakeholders.

## 6. Internacionalización y Localización

La consideración temprana de la internacionalización y localización demostró ser muy beneficiosa:

- Evitó costosas refactorizaciones posteriores al considerar estos aspectos desde el inicio del diseño.
- Mejoró la escalabilidad del proyecto para abordar mercados globales.
- Forzó al equipo a pensar en la flexibilidad y adaptabilidad del diseño desde las etapas iniciales.
- Proporcionó una ventaja competitiva al hacer que el producto sea más accesible para una audiencia global.