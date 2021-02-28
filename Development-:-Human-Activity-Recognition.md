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

In the [Sense](https://github.com/TwentyBN/sense) repository you will find two neural network applications designed for iOS devices. Therefore, we started by reviewing whether any of these applications contained at least one exercise present in the physical rehabilitation guide on which this project is based (see [here](https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19)). After watching this [test video](https://drive.google.com/file/d/1f1y0wg7Y1kpSBwKSEFx1TDoD5lGA8DtQ/view) found in the repository, we didn´t find a coincidence. Therefore, we decided to take advantage
of the pre-trained model presented by Sense and use videos from YouTube, Vimeo and videos recorded by the members of the team, to generate an application that identifies if the user is performing the physical exercises correctly or not according to your routine.  

**Filtering y pre processing of the videos**

From the physical rehabilitation guide for post COVID-19 patients mentioned before, we selected the following exercises for a preliminary test of the algorithm.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/ejercicios_prueba_concepto.PNG)

##### Figures recovered from https://www.researchgate.net/publication/342313532_Protocolos_y_Recomendaciones_de_Medicina_Fisica_y_Rehabilitacion_para_Pacientes_con_COVID-19

Videos from Youtube, Vimeo and own recordings were selected. In addition, videos from the [UK Lung Foundation] (https://www.blf.org.uk/support-for-you/keep-active/exercise-video) and the [Guttmann Institute] ( https://www.guttmann.com/), on the recommendation of the project´s consultants, were included. Videos were extracted from these sources and, after validating them with physiotherapy specialists, ** 3 videos ** were obtained for ** Cervical Rotation ** and ** 12 videos ** for ** Knee Extension **.

According to the Sense repository, for using the pre-trained model, we should generate a folder with the following structure.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/pre_procesamiento%20videos.PNG)

##### Figure recovered from the oficial Sense repository

**Cervical Rotation:** 2 videos for *videos_train* and 1 video for *videos_valid*

**Knee Extension:** 8 videos para *videos_train* and 4 videos for *videos_valid*

These preliminary databases can be downloaded from the following Google Drive folder: https://drive.google.com/drive/folders/1UnaLQercbV2BafoT1gXd00lwLq7i5rqT?usp=sharing

**Neural network training**

The details can be found in the following Google Colab notebook: https://colab.research.google.com/drive/1IQM_mssD4G0Up5b_nO2q0HqKIDA3gW_l?usp=sharing

### Alternative N°2. Pose and gesture recognition using Open Pose

We proposed to modify the Open Pose algorithm to work with Tensorflow Version 2.x instead of Caffe, according to the repositories: [tf-pose-estimation](https://github.com/ildoonet/tf-pose-estimation) and [hyperpose](https://github.com/tensorlayer/hyperpose); with the same functionality as the Sense algorithm described above.

The present alternative would work according to the following diagram.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/diagrama_open_pose.PNG)

**Proof of concept: images**

The code used in this section can be found in PDB1_Group / Algorithm / tf-pose-estimation / demo.py. To become familiar with the libraries, we proceeded to carry out a proof of concept with a photo ('bautista.jpg') and to obtain the coordinates the *keypoints* in pixels.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/open_pose_proof.PNG)

**Video processing**

Next, a video was processed showing a rehabilitation exercise. From the above mentioned guide, the exercise "Light Weight Shoulder Curl" was selected. The video used is in the following [link] (https://www.youtube.com/watch?v=O6v7A5oIAfY)

[![](http://img.youtube.com/vi/hpHOWhvi6ck/0.jpg)](http://www.youtube.com/watch?v=hpHOWhvi6ck "")


