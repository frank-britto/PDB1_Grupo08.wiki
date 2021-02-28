### State of the art analysis
|   Algorithm  |   Advantage  |  Disadvantage   |     
|  ---   | ---    | ---    |  
|  Sense   |  Possibility of customization thanks to its pre-trained model. Open source. Minimal latency  |  "Fitness tracking" algorithm: not optimized for rehabilitation exercises  |     
|   AlignAI  |  Real-time color feedback. Minimal latency   |   Source code not available  |     
|   Physio Pose  |  Allows the comparison of two videos. Optimized for a particular rehabilitation exercise: ** knee extension ** (seated)  |  It is not optimized for real-time use. Moderate latency   |     
|   Physiotools  |  Videos designed for easy understanding, so that the patient can follow them. The interface is * user-friendly *   |  Paid software. Interaction with the patient is unilateral (i.e) the patient only watches the video. Feedback depends on the physiotherapist present in the session   |   

### Alternative N°1. Modification of Sense algorithm

We propose to take advantage of the pre-trained model offered by the Sense algorithm to train a similar module that is capable of recognizing the exercises performed by the patient and determining the similarity that exists with respect to a reference video. That video corresponds to the correct execution of the exercise; a video previously approved by the physiotherapist, or sent by him or her.

The present alternative would work according to the following diagram.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/Alternativa%201.PNG)

In the [Sense](https://github.com/TwentyBN/sense) repository you will find two neural network applications designed for iOS devices. Therefore, we started by reviewing whether any of these applications contained at least one exercise present in the physical rehabilitation guide on which this project is based (see [here](https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID 19)). After watching this [test video](https://drive.google.com/file/d/1f1y0wg7Y1kpSBwKSEFx1TDoD5lGA8DtQ/view) found in the repository, we didn´t find a coincidence. Therefore, we decided to take advantage
of the pre-trained model presented by Sense and use videos from YouTube, Vimeo and videos recorded by the members of the team, to generate an application that identifies if the user is performing the physical exercises correctly or not according to your routine.  

**Filtering y pre processing of the videos**

From the physical rehabilitation guide for post COVID-19 patients mentioned before, we selected the following exercises for a preliminary test of the algorithm.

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


