## Alternative N°1: Sense

The first proposal was dismiss due to the following reasons:
* The algorithm does not provide a visual feedback
* The created databases were too small for training the algorithm
* Deadline for the final presentation

**Note:** we encourage you to give it a try! Sense applies and end-to-end approach that captures some temporal features that common human pose estimation models don´t. For more information, check TwentyBN articles in Medium.

## Alternative N°2: Open Pose 

### Obtención de los keypoints

Inicialmente, se planteó extraer los *keypoints* del video de referencia y convertirlos a coordenadas dentro de un *frame*. El código se realizo de tal manera que se ignoran los posibles *keypoints* extraidos del espejo, aunque el filtro generado para ello no es del todo eficaz. Los *keypoints* extraidos se almacenaron en listas de acuerdo a la articulación que representaban (e.g) pecho = keypoints[0]. De esta forma, se tomaban como referencia para realizar una comparación directa de los *keypoints* extraidos de la webcam del paciente. Sin embargo, al utilizar coordenadas del *frame* del video de referencia y escalarlo a 432 x 368 - medidas de la pantalla del paciente -, nos encontramos con problemas puesto que la única coincidencia se daba cuando el paciente se encontraba realizando los ejercicios a la misma distancia que la persona en el video de referencia.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/keypoints_physio-min.gif)

### Función de probabilidad

En este contexto, se propuso almacenar la posición de las demás articulaciones con respecto al pecho que, para este ejercicio en particular, no presenta cambios significativos en sus coordenadas (punto fijo). Además, dicha distancia se ponderó con la probabilidad de que la detección de la articulación haya sido correcta. 

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/bodypart.PNG)

De esta forma, analizando los datos mostrados en la figura anterior, se creó un "array de distancias probables respecto al pecho". Se probó el mencionado enfoque y, al mostrarse efectivo para la presente aplicación, se siguió con la elaboración de una GUI preliminar. Los resultados finales se muestran a continuación.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/demo_final%20(1)%20(1).gif)

Para más detalles, el código completo se encuentra en el presente repositorio.

