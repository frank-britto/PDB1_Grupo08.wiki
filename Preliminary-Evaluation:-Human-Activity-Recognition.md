## Alternative N°1: Sense

The first proposal was dismiss due to the following reasons:
* The algorithm does not provide a visual feedback
* The created databases were too small for training the algorithm
* Deadline for the final presentation

**Note:** we encourage you to give it a try! Sense applies an end-to-end approach that captures some temporal features that common human pose estimation models don´t. For more information, check TwentyBN articles in Medium.

## Alternative N°2: Open Pose 

### Obtaining keypoints

Initially, we considered extracting the * keypoints * from the reference video and convert them to coordinates within a * frame *. The code was made in such a way that the possible * keypoints * extracted from a mirror or any reflection were ignored, although the filter generated for this is not entirely efficient. The extracted * keypoints * were stored in arrays according to the articulation they represented (e.g) chest = keypoints[0]. In this way, they were taken as a reference to make a direct comparison of the * keypoints * extracted from the patient's smartphone camera. However, when using coordinates of the * frame * of the reference video and scaling it to 432 x 368 - measurements of the patient's screen -, we encountered problems since the only coincidence was when the patient was performing the exercises at the same distance as the person in the reference video.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/keypoints_physio-min.gif)

### Probability function

In this context, we normalized the position of other joints with respect to the chest, which, for at least a set of exercises, does not presented significant changes in its coordinates - some sort of fixed point. Furthermore, this distance was weighted with the probability that the joint detection was correct, which is part of the output of the Open Pose algorithm.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/bodypart.PNG)

In this way, analyzing the data shown in the previous figure, an "array of probable distances from the chest" was created. We tested this approach and, as it proved effective for the present application, the development of a preliminary GUI was continued. The final results are shown below.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/demo_final%20(1)%20(1).gif)

For more details, code is available in the repo.

