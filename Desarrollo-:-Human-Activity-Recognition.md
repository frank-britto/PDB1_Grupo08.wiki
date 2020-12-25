### Comparación del estado del arte
|   Algoritmo  |   Ventaja  |  Desventaja   |     
|  ---   | ---    | ---    |  
|  Sense   |  Posibilidad de personalización gracias a su modelo pre entrenado. Open source. Latencia mínima  |  Algoritmo de "fitness tracking": no está optimizado para ejercicios de rehabilitación  |     
|   AlignAI  |  Retroalimentación en tiempo real por colores. Latencia mínima   |   Código fuente no disponible  |     
|   Physio Pose  |  Permite comparar dos videos. Optimizado para un ejercicio de rehabilitación en particular: **extensión de rodilla** (sentado)  |  No está optimizado para su uso en tiempo real. Latencia moderada   |     
|   Physiotools  |  Videos diseñados para su fácil entendimiento, para que el paciente pueda seguirlos. La interfaz es *user-friendly*   |  Software de paga. La interacción con el paciente es unilateral (i.e) el paciente solo observa el video. La retroalimentación depende del fisioterapeuta presente en la sesión   |   

### Alternativa N°1. Adaptación del algoritmo Sense

Se propone aprovechar el modelo pre entrenado que ofrece el algoritmo Sense para entrenar un módulo similar que sea capaz de reconocer los ejercicios que realiza el paciente y determinar la similitud que existe respecto a un video de referencia. Dicho video sería la correcta ejecución del ejercicio, previamente aprobado por el fisioterapista, o enviado por el mismo.

La presente alternativa funcionaría de acuerdo al siguiente diagrama.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/Alternativa%201.PNG)

En el repositorio de [Sense](https://github.com/TwentyBN/sense) se encuentra dos aplicaciones de la red neuronales diseñadas para dispositivos iOS. Por tanto, comenzamos revisando si alguna de dichas aplicaciones contenía al menos un ejercicio presente en la guía de rehabilitación física en la que se basa el presente proyecto (ver [aquí](https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19)). Revisando en [video de prueba](https://drive.google.com/file/d/1f1y0wg7Y1kpSBwKSEFx1TDoD5lGA8DtQ/view) que se encuentra en el repositorio, no se encontró coincidencia. Por lo tanto, se decidió aprovechar el modelo pre entrenado que presenta Sense y utilizar videos de Youtube, Vimeo y videos grabados por los integrantes, previamente aprobados por los especialistas en rehabilitación que asesoraron este proyecto, para generar una aplicación que identifique si el usuario está realizando de manera correcta o no los ejercicios físicos de acuerdo a su rutina.

**Elección y pre procesamiento de los videos**

De la guía de rehabilitación física de pacientes post COVID-19 mencionada anteriormente, se seleccionaron los siguientes ejercicios para las pruebas preliminares del algoritmo.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/ejercicios_prueba_concepto.PNG)

##### Figuras recuperadas de https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19

Se seleccionaron videos de Youtube, Vimeo y grabaciones propias. Además, se consideraron los videos de la [Fundación del Pulmón del Reino Unido](https://www.blf.org.uk/support-for-you/keep-active/exercise-video) y el [Instituo Guttmann](https://www.guttmann.com/) por recomendación de las asesoras del proyecto. De dichas fuentes, se extrajeron videos y, después de validarlos con especialistas en fisioterapia, se consiguieron **3 videos** para **Rotación Cervical** y **12 videos** para **Extensión de rodilla**. 

De acuerdo al repositorio de Sense, para poder utilizar el modelo pre-entrenado, se debe generar una carpeta que presenta la siguiente estructura.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/pre_procesamiento%20videos.PNG)

##### Figura recuperada del repositorio oficial de Sense

**Rotación cervical:** se utilizaron 2 videos para *videos_train* y 1 video para *videos_valid*

**Extensión de rodilla:** se utilizaron 8 videos para *videos_train* y 4 videos para *videos_valid*

Las carpetas pueden descargarse en el siguiente enlace a Google Drive: https://drive.google.com/drive/folders/1UnaLQercbV2BafoT1gXd00lwLq7i5rqT?usp=sharing

**Entrenamiento de la red neuronal**

Los detalles para el entrenamiento de la red neuronal pueden encontrarse en el siguiente enlace a Google Colab: https://colab.research.google.com/drive/1IQM_mssD4G0Up5b_nO2q0HqKIDA3gW_l?usp=sharing

### Alternativa N°2. Reconocimiento de gestos y posturas utilizando Open Pose

Se propone modificar el algoritmo Open Pose para su funcionamiento con Tensorflow en vez de Caffe, según los repositorios: https://github.com/ildoonet/tf-pose-estimation & https://github.com/tensorlayer/hyperpose; con la misma funcionalidad que el algoritmo Sense descrito anteriormente.

La presente alternativa funcionaría de acuerdo al siguiente diagrama.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/diagrama_open_pose.PNG)

**Prueba de concepto: imágenes**

El código utilizado en esta sección puede encontrarse en PDB1_Grupo/Algoritmo/tf-pose-estimation/demo.py. Para familiarizarse con las librerías, se procedió a realizar una prueba de concepto con una foto ('bautista.jpg') y a obtener los *keypoints* como pixeles de la imagen.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/open_pose_proof.PNG)

**Procesamiento de videos**

A continuación, se procedió a procesar un video donde se muestra un ejercicio de rehabilitación. De la guía mencionada anteriormente, se seleccionó el ejercicio "Flexión de hombros con peso ligero". El video utilizado se encuentra en el siguiente [enlace](https://www.youtube.com/watch?v=O6v7A5oIAfY)

[![](http://img.youtube.com/vi/hpHOWhvi6ck/0.jpg)](http://www.youtube.com/watch?v=hpHOWhvi6ck "")

**Diseño de GUI**

La siguiente figura detalla los elementos de la GUI que brindará retroalimentación en tiempo real al paciente, de acuerdo a si está realizando los ejercicios físicos de la manera adecuada o no.

