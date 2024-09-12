# Análisis Consolidado

A partir de las pruebas realizadas, podemos confirmar que los principios SOLID, en particular el Principio de Responsabilidad Única (SRP), junto con la implementación de un servicio de caché, es una solución eficaz para asegurar que los reportes se generen en un máximo de dos segundos.

Las pruebas demostraron que la separación de responsabilidades entre la generación y consulta de reportes, con la consulta delegada al caché, optimiza significativamente el rendimiento del sistema. Los resultados muestran que la consulta de reportes se realiza de manera notablemente más rápida, lo que evidencia la efectividad de esta estrategia.

En las pruebas de carga, los tiempos de respuesta promedio para la consulta de reportes se mantuvieron consistentemente bajos. A pesar de los desafíos encontrados durante la prueba de resiliencia, donde fue necesario ajustar la lógica de los microservicios para reducir el timeout del servicio de caché, los tiempos de respuesta se mantuvieron dentro de los límites deseados.

Finalmente, vale la pena destacar que las pruebas realizadas superaron el umbral de carga esperado para los componentes de alta demanda (500 solicitudes por minuto). Dado que este componente está incluido en los entregables del MVP, optamos por realizar pruebas de estrés con un volumen mayor para evaluar el comportamiento del sistema. En conclusión, el sistema se comporta de manera adecuada, y en caso de que se requiera manejar solicitudes superiores a las especificadas en el enunciado, será necesario incrementar los recursos de las instancias de cómputo.