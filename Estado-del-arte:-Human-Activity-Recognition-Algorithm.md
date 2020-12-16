### Sense: Real-Time Action Recognition
**Sense** es una herramienta desarrollada por la empresa [TwentyBN](https://20bn.com/) que utiliza redes neuronales para el reconocimiento de actividades de una forma optimizada. Comprende las siguientes aplicaciones dentro de su interfaz:
* Reconocimiento de gestos: reconoce más de 50 gestos predeterminados
* Reconocimiento de la actividad física: reconoce más de 50 ejercicios, indicando el grado de similitud respecto a la **ejecución correcta**
* Estimación del [MET](https://www.hsph.harvard.edu/nutritionsource/staying-active/) y de las calorías totales durante el ejercicio

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/fitness%20tracking.gif)

##### Funcionamiento del algoritmo utilizando la webcam. Recuperado del repositorio oficial de Sense

La interfaz permite también entrenar la red neuronal que presenta Sense de una manera sencilla, aprovechando los modelos pre definidos que pueden descargarse gratuitamente de la página oficial de la empresa. Para más detalles, revisar el repositorio en Github: https://github.com/TwentyBN/sense

### Physiotools

Software diseñado para especialistas en fisioterapia. Comprende una librería de ejercicios para realizar en casa y permite al usuario crear una rutina y enviársela a su paciente, o bien compartirla durante una sesión de videoconferencia. Además, ofrece una app para evaluar el progreso del paciente y recordarle cuando y cómo debe realizar sus ejercicios.

[![](http://img.youtube.com/vi/3brqTukxsp8/0.jpg)](http://www.youtube.com/watch?v=3brqTukxsp8 "")

Puede encontrarse más información en su página web oficial: https://www.physiotools.com/#

### Physio Pose

Herramienta desarrollada con el objetivo de generar un asistente virtual durante la fisioterapia. Se basa en la publicación de [Schenider, et al](https://arxiv.org/abs/1906.12171) (2019), en la cual se detalla el reconocimiento de gestos en videos mediante el uso de puntos clave del cuerpo humano y un [algoritmo DTW](https://www.youtube.com/watch?v=_K1OsqCicBY). Presenta las siguientes aplicaciones dentro de su interfaz:
* Análisis 2D en tiempo real de la ejecución de los ejercicios físicos (se muestra a continuación un video de prueba)
* Creación de una imagen en 3D a partir del video 2D del paciente (aún en desarrollo)
* Comparar el grado de similitud entre dos videos

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/physiopose.gif)
##### Animación recuperada de https://medium.com/@_samkitjain/physio-pose-a-virtual-physiotherapy-assistant-7d1c17db3159

Para más información, revisar el repositorio en Github: https://github.com/samkit-jain/physio-pose

### AlignAI

Aplicación móvil desarrollada durante la hackaton [Hack Western 7](https://hack-western-7.devpost.com/) desarrollada en Noviembre, 2020. Utiliza un modelo de estimación elaborado en Tensorflow para determinar si el usuario está realizando correctamente determinado ejercicio en base a la pose que adopte. En líneas generales, compara una pose de referencia (ejercicio ejecutado correctamente) y la compara con los datos recibidos de la cámara del celular en tiempo real. A continuación se puede observar el funcionamiento.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/alignAI.gif)

El funcionamiento completo de la app puede encontrarse en el siguiente [enlace](https://www.youtube.com/watch?v=qTkxSWIwJk8&feature=youtu.be)

