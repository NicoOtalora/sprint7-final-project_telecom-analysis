# ConnectaTel: análisis y segmentación de clientes

Este proyecto analiza el comportamiento de uso de los clientes de ConnectaTel mediante información demográfica, datos de sus planes y métricas de actividad. El notebook incluye preparación de datos, análisis exploratorio, visualizaciones y segmentación para identificar oportunidades de mejora en la oferta de servicios.

## Objetivo del proyecto

Explorar los patrones de uso de llamadas y mensajes, describir los segmentos de clientes por edad y nivel de actividad, y formular recomendaciones que puedan orientar una revisión de los planes de ConnectaTel.

## Contenido del repositorio

- `S7 Version-Estudiante-Project-ConnectaTel.ipynb`: notebook principal con el flujo del análisis, las visualizaciones y las conclusiones.

## Datasets utilizados

El análisis utiliza tres archivos CSV ubicados en la carpeta `datasets/`:

- `plans.csv`: información de los planes disponibles.
- `users_latam.csv`: información de los usuarios.
- `usage.csv`: registros de uso de llamadas y mensajes.

## Etapas del análisis

- Diagnóstico y preparación de los datos.
- Análisis de las distribuciones de las variables de uso.
- Detección de valores extremos mediante boxplots y el método IQR; los valores plausibles se conservaron para el análisis.
- Creación de segmentos de clientes por nivel de uso y grupo de edad.
- Visualización de las distribuciones de los segmentos.
- Interpretación de hallazgos y elaboración de recomendaciones para el negocio.

## Resumen de segmentos

**Nivel de uso**, definido con base en la cantidad de llamadas y mensajes:

- **Uso medio:** 2,943 usuarios (73.58%). Menos de 10 llamadas y menos de 10 mensajes, siempre que no cumplan primero la condición de bajo uso.
- **Bajo uso:** 778 usuarios (19.45%). Menos de 5 llamadas y menos de 5 mensajes.
- **Alto uso:** 279 usuarios (6.98%). No cumplen las condiciones anteriores.

**Grupo de edad:**

- **Adulto:** 2,018 usuarios (50.45%).
- **Adulto Mayor:** 1,222 usuarios (30.55%).
- **Joven:** 760 usuarios (19.00%).

## ▶ Cómo revisar el notebook en GitHub

Abre `S7 Version-Estudiante-Project-ConnectaTel.ipynb` desde la página del repositorio. GitHub permite visualizar el notebook, incluidas sus celdas, gráficos y resultados.

## Guía breve de reproducción

1. Descarga o clona el repositorio.
2. Abre el notebook en un entorno compatible con Jupyter Notebook.
3. Confirma que el dataset esté en la ubicación indicada en las celdas de carga.
4. Ejecuta las celdas en orden.
5. Si guardas los datos en otra carpeta, actualiza en el notebook la ruta correspondiente.

## Recomendaciones derivadas del análisis

- Evaluar si los planes actuales responden a las necesidades del grupo mayoritario de uso medio.
- Considerar pruebas de activación para usuarios de bajo uso y medir sus resultados.
- Analizar con más detalle el segmento de alto uso y su plan contratado antes de diseñar beneficios adicionales.
- Cruzar edad, nivel de uso y plan para orientar futuras decisiones comerciales.
