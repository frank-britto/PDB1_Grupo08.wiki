#### Comparación del estado del arte
|   Algoritmo  |   Ventaja  |  Desventaja   |     
|  ---   | ---    | ---    |  
|  Sense   |  Posibilidad de personalización gracias a su modelo pre entrenado. Open source. Latencia mínima  |  Algoritmo de "fitness tracking": no está optimizado para ejercicios de rehabilitación  |     
|   AlignAI  |  Retroalimentación en tiempo real por colores. Latencia mínima   |   Código fuente no disponible  |     
|   Physio Pose  |  Permite comparar dos videos. Optimizado para un ejercicio de rehabilitación en particular: **extensión de rodilla** (sentado)  |  No está optimizado para su uso en tiempo real. Latencia moderada   |     
|   Physiotools  |  Videos diseñados para su fácil entendimiento, para que el paciente pueda seguirlos. La interfaz es *user-friendly*   |  Software de paga. La interacción con el paciente es unilateral (i.e) el paciente solo observa el video. La retroalimentación depende del fisioterapeuta presente en la sesión   |   

#### Alternativa N°1. Adaptación del algoritmo Sense

Se propone aprovechar el modelo pre entrenado que ofrece el algoritmo Sense para entrenar un módulo similar que sea capaz de reconocer los ejercicios que realiza el paciente y determinar la similitud que existe respecto a un video de referencia. Dicho video sería la correcta ejecución del ejercicio, previamente aprobado por el fisioterapista, o enviado por el mismo.

La presente alternativa funcionaría de acuerdo al siguiente diagrama.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/Alternativa%201.PNG)

En el repositorio de [Sense](https://github.com/TwentyBN/sense) se encuentra dos aplicaciones de la red neuronales diseñadas para dispositivos iOS. Por tanto, comenzamos revisando si alguna de dichas aplicaciones contenía al menos un ejercicio presente en la guía de rehabilitación física en la que se basa el presente proyecto (ver [aquí](https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19)). Revisando en [video de prueba](https://drive.google.com/file/d/1f1y0wg7Y1kpSBwKSEFx1TDoD5lGA8DtQ/view) que se encuentra en el repositorio, no se encontró coincidencia. Por lo tanto, se decidió aprovechar el modelo pre entrenado que presenta Sense y utilizar videos de Youtube, Vimeo y videos grabados por los integrantes, previamente aprobados por los especialistas en rehabilitación que asesoraron este proyecto, para generar una aplicación que identifique si el usuario está realizando de manera correcta o no los ejercicios físicos de acuerdo a su rutina.

**Elección y pre procesamiento de los videos**

De la guía de rehabilitación física de pacientes post COVID-19 mencionada anteriormente, se seleccionaron los siguientes ejercicios para las pruebas preliminares del algoritmo.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/ejercicios_prueba_concepto.PNG)

##### Figuras recuperadas de https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19

Se seleccionaron 20 videos por cada tipo de ejercicio. A continuación se enlistan los criterios de inclusión y post edición de los videos:
* Duración de entre 10 y 15 segundos
* Fondo estático (i.e) que no exista interferencia entre la cámara y la persona realizando el ejercicio. Idealmente, se realizaría con un fondo de color (e.g una pared)
* Calidad:
* Sin efectos especiales o texto 
* La ejecución de los ejercicios debe ser similar entre los videos. Se intenta que tanto la postura como la velocidad y el gesto técnico guarden relación entre sí

De acuerdo al repositorio de Sense, se debe generar una carpeta que presenta la siguiente estructura.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/pre_procesamiento%20videos.PNG)

##### Figura recuperada del repositorio oficial de Sense

Se crearon tres carpetas, cuyo contenido incluye:
* **Primera carpeta:** orientada a la creación de un algoritmo especializado en la detección de la flexión de la rodilla
* **Segunda carpeta:** orientada a la creación de un algoritmo especializado en la detección de la rotación cervical
* **Tercera carpeta:** orientada a la creación de un algoritmo que pueda discernir cuando el paciente está realizando los ejercicios anteriores

Las tres carpetas pueden descargarse en el siguiente enlace a Google Drive: https://drive.google.com/drive/folders/1UnaLQercbV2BafoT1gXd00lwLq7i5rqT?usp=sharing

**Entrenamiento de la red neuronal**

Los detalles para el entrenamiento de la red neuronal pueden encontrarse en el siguiente enlace a Google Colab: https://colab.research.google.com/drive/1IQM_mssD4G0Up5b_nO2q0HqKIDA3gW_l?usp=sharing

#### Alternativa N°2. Reconocimiento de gestos y posturas utilizando Open Pose

  