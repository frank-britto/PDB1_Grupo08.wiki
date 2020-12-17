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
  