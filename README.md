# practicas-m1-radiografia

## 1. Problema
|Pregunta|Respuesta|
|---|---|
|¿Qué organización es y a qué se dedica?| **J²E SPORT INTELLIGENCE** <br> Centro Deportivo Especializado. <br> CCTV para la medición de métricas de comportamiento deportivo|
|¿Qué decisión o qué problema quiere resolver con los datos?| Poder tener un registro del comportamineto de los desportistas en un centro de entrenamiento|
|¿Qué pasaba antes, sin Big Data?|Se hacia el trbajo a ojo humano o se grababa y se veia pero sin todas las metricas y lo metadatos|

## 2. Datos
|Pregunta|Respuesta|
|---|---|
|¿Qué datos usa y de qué fuentes salen?|videos metadateados que salen de camaras instaladas para tal fin|
|¿De qué familia es cada uno: estructurado, semiestructurado o no estructurado?| **No estructurados:** grabaciones de vídeo e imágenes obtenidas mediante cámaras CCTV. <br><br> **Semiestructurados:** metadatos generados mediante algoritmos de visión artificial como YOLO, exportados en formato JSON. <br><br> **Estructurados:** datos procesados y normalizados, almacenados en bases de datos relacionales o archivos CSV para su posterior análisis estadístico.|
|¿Cuáles de las 5 V pesan más en este caso, y por qué? Si encontráis cifras de volumen o de velocidad, incluidlas con su fuente. Si no las hay, haced una estimación como las de clase, explicando de dónde sale cada número.| Valor, Volumen... **fuente**: https://huggingface.co/datasets/MCG-NJU/SportsMOT|

## 3. Tecnología
| Pregunta | Respuesta |
|---|---|
| ¿Qué capas del ecosistema intervienen: fuentes, ingesta, almacenamiento, procesamiento, análisis? | Todas las capas del ecosistema Bigdata. <br><br> **Fuentes:** captura de imágenes, vídeos y generación de metadatos mediante visión artificial. <br><br> **Ingesta:** recepción de datos en tiempo real. <br><br> **Almacenamiento:** conservación de vídeos y metadatos históricos. <br><br> **Procesamiento:** limpieza, transformación y agregación de datos. <br><br> **Análisis:** identificación de patrones de comportamiento deportivo y comercial. <br><br> **Visualización:** representación de resultados mediante cuadros de mando. |
| ¿Qué herramientas o plataformas usa, si se sabe? Si no se sabe, ¿cuáles serían razonables? | Existen soluciones comerciales como Avigilon, o nos podemos adaptar según proyecto marcas y licencias. Para J²E Sport Intelligence se propone un ecosistema tecnológico compuesto por: <br><br> **YOLO11:** modelo de visión artificial disponible en Hugging Face para la detección y seguimiento de deportistas. <br><br> **Apache Kafka:** ingesta de metadatos en tiempo real. <br><br> **Apache Hadoop HDFS:** almacenamiento distribuido de vídeos y datos históricos. <br><br> **MongoDB:** almacenamiento de metadatos semiestructurados. <br><br> **Apache Spark:** procesamiento distribuido de datos. <br><br> **Apache Hive:** consultas SQL sobre datos históricos almacenados en HDFS. <br><br> **Microsoft Power BI:** visualización de indicadores deportivos, empresariales y de marketing digital. |

## 4. Análisis
>¿Qué tipo de análisis es: descriptivo, diagnóstico, predictivo o prescriptivo? Puede ser más de uno.
-A INVESTIGAR

>¿En qué peldaño de la escalera dato, información, conocimiento y decisión se crea el valor?
-Decisión

## 5. Valor
>¿Qué gana la organización? ¿Y las personas: clientes, pacientes, ciudadanos?
-Poder conocer mejor a sus deportistas en general. Y los usuarios para poder mejorar su rendimiento

>¿Cómo se mide ese valor? Si hay cifras públicas, con su fuente.
-A INVESTIGAR

## 6. Riesgos
>¿Hay datos personales? ¿Alguno de categoría especial?
-Si, imagenes de personas que son de categroría especial

>¿Qué principios del RGPD son más importantes en este caso?
-Limitación de la finalidad, Integridad y confidencialidad y Responsabilidad proactiva

>¿Puede haber sesgos? ¿A quién podrían perjudicar?
- Sí, si el modelo se entrena con videos como SportsMOT (Retransmisiones profesionales) y falla en pistas reales debido a las luces, ángulos, edades, morfologías o deportes distintos, perjudicaria sobre todo a los atletas y al criterio del entrenador.  
>¿Qué pasa si el sistema se equivoca?
-A malas decisiones profesionales de los atletas y sus entrenadores
-Puede pasar por alto una fátiga o sobrecarga o modificar la carga de un atleta sin justificación, provocando malas decisiones si no se contrasta con expertos. 
