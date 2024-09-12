# Experimento 1

## Propósito

Validar que el sistema puede presentar reportes en menos de 2 segundos utilizando SRP (Single Responsibility Principle) y caché.

## Configuración del Ambiente

### Arquitectura

![Arquitectura](https://github.com/user-attachments/assets/8ee869a2-8944-41f5-96a4-abbb8398e8d7)

### Despliegue en AWS

#### API Gateway

![API Gateway](https://github.com/user-attachments/assets/7936ff15-15bd-48c4-bf91-ceefdab1ed69)

#### Microservicios

![Microservicios](https://github.com/user-attachments/assets/3f530a3f-14b6-4c18-9c3a-27dd445d4d54)

#### ElastiCache

![ElastiCache](https://github.com/user-attachments/assets/648ab7b6-e253-4de3-a143-7d663276fe05)

## Pruebas

### Prueba de Carga con Incremento Moderado

**Objetivo:** Evaluar el rendimiento del sistema bajo una carga moderada de usuarios concurrentes.

- **Configuración:**
  - **Usuarios Concurrentes:** 650 threads
  - **Ramp-up:** 60 segundos
  - **Solicitudes por Usuario:** 1 solicitud por usuario
  - **Loop Count:** 1 loop

- **Descripción:** Esta prueba simula un aumento progresivo de usuarios para observar el comportamiento del sistema con múltiples solicitudes simultáneas y verificar si el tiempo de respuesta se mantiene por debajo de los 2 segundos.

- **Resultados:**
  - [Incluir resultados aquí]

### Prueba de Picos de Tráfico (Spike Testing)

**Objetivo:** Evaluar el comportamiento del sistema ante un aumento repentino en la cantidad de solicitudes.

- **Configuración:**
  - **Número de Solicitudes:** 300
  - **Período de Simulación:** 20 segundos
  - **Loop Count:** 1 loop

- **Descripción:** Se simulan picos de tráfico para observar si el sistema mantiene tiempos de respuesta por debajo de los 2 segundos durante incrementos abruptos en la carga.

- **Resultados:**
  - [Incluir resultados aquí]

### Prueba de Soaking con Carga Moderada para Evaluar Estabilidad y Rendimiento

**Objetivo:** Evaluar la estabilidad y el rendimiento del sistema bajo una carga continua moderada.

- **Configuración:**
  - **Usuarios Concurrentes:** 20 threads
  - **Ramp-up:** 30 segundos
  - **Loop Count:** 180
  - **Duración Aproximada:** 3.5 minutos

- **Descripción:** La prueba de soaking simula una tasa de solicitudes constante para detectar posibles degradaciones en el rendimiento a largo plazo y verificar la estabilidad del sistema.

- **Resultados:**
  - [Incluir resultados aquí]
