### Sense: Real-Time Action Recognition

**Sense** is a tool developed by [TwentyBN](https://20bn.com/) that uses neural networks for the recognition of human activities in an optimized way. It includes the following applications in their framework:
* Gesture recognition: recognizes more than 50 default gestures
* Recognition of physical activity: recognizes more than 50 exercises, indicating the degree of similarity with respect to correct execution
* Estimation of [MET](https://www.hsph.harvard.edu/nutritionsource/staying-active/) and total calories during exercise

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/fitness%20tracking.gif)

##### Recovered from the official repo for the Sense project

The interface also allows training the neural network presented by Sense in a simple way, taking advantage of the pre-defined models that can be downloaded for free from the official website of the company. For more details, check out the repository on Github: https://github.com/TwentyBN/sense

### Physiotools

Software designed for physiotherapy specialists. It comprises a library of exercises to perform at home and allows the user to create a routine and send it to their patient, or share it during a videoconference session. In addition, it offers an app to evaluate the patient's progress and remind him or her when and how to perform his or her exercises.

[![](http://img.youtube.com/vi/3brqTukxsp8/0.jpg)](http://www.youtube.com/watch?v=3brqTukxsp8 "")

More information in their website: https://www.physiotools.com/#

### Physio Pose

Tool developed with the objective of generating a virtual assistant during physiotherapy. It is based on the publication of [Schenider, et al] (https://arxiv.org/abs/1906.12171) (2019), in which the recognition of gestures in videos is detailed through the use of key points of the human body and a [DTW algorithm] (https://www.youtube.com/watch?v=_K1OsqCicBY). It presents the following applications within its interface:
* 2D real-time analysis of the execution of physical exercises (a test video is shown below)
* Creation of a 3D image from the patient's 2D video (still in development)
* Compare the degree of similarity between two videos

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/physiopose.gif)
##### Animación recuperada de https://medium.com/@_samkitjain/physio-pose-a-virtual-physiotherapy-assistant-7d1c17db3159

For more information: https://github.com/samkit-jain/physio-pose

### AlignAI

Mobile application developed during the hackathon [Hack Western 7] (https://hack-western-7.devpost.com/) developed in November, 2020. It uses an estimation model developed in Tensorflow to determine if the user is performing correctly determined exercise based on the pose you adopt. Generally speaking, it compares a reference pose (exercise performed correctly) and compares it with the data received from the cell phone camera in real time. The operation can be observed below.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/alignAI.gif)

The full operation of the app can be found in the following [link](https://www.youtube.com/watch?v=qTkxSWIwJk8&feature=youtu.be)

