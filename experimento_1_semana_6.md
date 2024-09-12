# Experimento 1
## Proposito

Validar que el sistema puede presentar reportes en menos de 2 segundos utilizando SRP y caché

## Configuración de ambiente

### Arquitectura
![image](https://github.com/user-attachments/assets/8ee869a2-8944-41f5-96a4-abbb8398e8d7)
### Despliegue AWS

#### API Gateway
![image (8)](https://github.com/user-attachments/assets/7936ff15-15bd-48c4-bf91-ceefdab1ed69)

#### Microservicios

![image (6)](https://github.com/user-attachments/assets/3f530a3f-14b6-4c18-9c3a-27dd445d4d54)

### ElastiCache

![image (7)](https://github.com/user-attachments/assets/648ab7b6-e253-4de3-a143-7d663276fe05)

## Pruebas

### Prueba de Carga con Incremento Moderado

Esta prueba de carga tiene como objetivo evaluar el rendimiento del sistema bajo una cantidad considerable de usuarios concurrentes (**650 threads**) que realizan una única solicitud. El ramp-up de **60 segundos** distribuye de manera gradual la carga (**1 loop**), simulando un aumento progresivo de usuarios, lo cual permite observar el comportamiento del sistema al gestionar múltiples solicitudes de manera simultánea. Cada usuario realiza solo una solicitud, evaluando si el tiempo de respuesta se mantiene por debajo de los 2 segundos.

#### Resultados

###Prueba de picos de tráfico (Spike Testing)

El objetivo de esta prueba fue evaluar el comportamiento del sistema ante un aumento repentino y significativo en la cantidad de solicitudes. Se simularon **300 solicitudes** distribuidas en un período de **20 segundos** (1 loop), lo que representa un escenario de pico de tráfico que podría ocurrir en un entorno real cuando múltiples usuarios acceden simultáneamente al sistema. Esta prueba buscaba observar si el sistema podía mantener tiempos de respuesta por debajo de los 2 segundos, incluso durante picos abruptos de carga, y cómo afectaba el rendimiento general sin comprometer la estabilidad.

#### Resultados

## Prueba de Soaking con Carga Moderada para Evaluar Estabilidad y Rendimiento del Sistema

Se realizó una prueba de soaking para evaluar la estabilidad y el rendimiento del sistema bajo una carga continua moderada. La prueba fue configurada con **20 threads**, un **ramp-up de 30** segundos y un **loop count de 180**, para simular una tasa de solicitudes constante. Esta configuración tiene como objetivo detectar posibles degradaciones en el rendimiento a largo plazo, al mantener una carga estable durante aproximadamente 3.5 minutos. La prueba permite observar cómo el sistema maneja la carga continua y verificar si se mantienen niveles aceptables de rendimiento y estabilidad durante el tiempo de ejecución.




