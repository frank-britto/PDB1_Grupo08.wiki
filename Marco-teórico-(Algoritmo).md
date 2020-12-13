#### Gamificación durante la ejecución de ejercicios físicos

En el área de rehabilitación, las técnicas de [machine learning](https://www.technologyreview.com/2018/11/17/103781/what-is-machine-learning-we-drew-you-another-flowchart/) (ML) suponen una nueva herramienta para los especialistas para monitorear el proceso de recuperación, anticipar resultados clínicos y ajustar la terapia de acuerdo a necesidades específicas del paciente ([Adans-Dester, et al., 2020](https://www.nature.com/articles/s41746-020-00328-w)). En resumen, medicina de precisión utilizando métodos de ML. En este contexto, el presente proyecto busca aplicar ML para discernir si el paciente está realizando los ejercicios de manera correcta. 

Una de las principales aplicaciones donde se observa cooperatividad entre métodos de gamificación y ML ha sido la educación, con el objetivo de mejorar el proceso de aprendizaje y obtener mejores resultados. En una investigación reciente, Dalmazzo & Ramirez ([2017](https://dl.acm.org/doi/10.1145/3139513.3139526)) desarrollaron un modelo que permitía reconocer el movimiento de los dedos en niños que aprendían a tocar el violín en un entorno gamificado basado en recompensas.

Otra de las aplicaciones donde se aplica ML a un entorno gamificado ha sido en la creación de los denominados [juegos serios](https://es.wikipedia.org/wiki/Juego_serio). Por ejemplo, Ciman et al, ([2016](https://link.springer.com/article/10.1007%2Fs00779-016-0968-y)) desarrollaron un juego serio mediante una aplicación que permitía identificar el número de escalones - análisis de datos del giroscopio integrado en el celular mediante ML - que subían los participantes del estudio y, mediante un entorno gamificado, animar a los participantes a utilizar las escaleras en vez del elevador.

Los ejemplos presentados resumen las dos aplicaciones en las que el presente proyecto basa la aplicación de ML para la gamificación de la actividad física de los pacientes, con el objetivo de asegurar la adherencia. Se utilizarán técnicas de reconocimiento de la actividad física para identificar el porcentaje de similitud de la ejecución de los ejercicios con respecto a videos de referencia aprobados por el fisioterapeuta. Así, si el paciente ejecuta de manera inadecuada los ejercicios, se le presentará un video con la ejecución correcta (retroalimentación en tiempo real). 

#### Requerimientos de diseño

En la tabla que se muestra a continuación se resumen los factores predictivos de la adherencia del paciente al programa de rehabilitación, clasificado según proponen Essery, et al (2016)


|  Percepción de la enfermedad|  Percepción sobre la terapia | Motivación  |  Estrés  | Apoyo social  |
|---|---|---|---|---|
| Percepción del estado de salud persona  | Número de ejercicios  | Intención de completar la terapia  | Experiencias pasadas negativas  | Percepción del apoyo por parte del fisioterapeuta |
| Percepción de la severidad de la enfermedad  | Resultados esperados (expectativas)  | Motivación personal  |   | Apoyo de amigos y familia  |
|   | Facilidad para realizar la terapia física  | Nivel de actividad física antes de la enfermedad  |   |   |
|   | Percepción sobre la habilidad para completar la terapia  |   |   |   |
##### Tabla elaborada a partir de la revisión sistemática presentada en [3]

En base a la cantidad de evidencia disponible, el presente proyecto considerará los siguientes factores predictivos como criterio de diseño:
* Percepciones respecto a la habilidad individual para poder ejecutar los ejercicios
* Motivación personal
* Intención de adherencia
* Percepción respecto al apoyo del fisioterapeuta
* Apoyo social

**Actualización:** por recomendación del equipo de trabajo, se considerará como criterio de diseño el **número de ejercicios** realizados por el paciente durante cada rutina.

El presente análisis se basó en la siguiente bibliografía:

[1] A. Khakpour and R. Colomo-Palacios, "Convergence of Gamification and Machine Learning: A Systematic Literature Review", Technology, Knowledge and Learning, 2020. Available: 10.1007/s10758-020-09456-4 [Accessed 13 December 2020].

[2] L. Sardi, A. Idri and J. Fernández-Alemán, "A systematic review of gamification in e-Health", Journal of Biomedical Informatics, vol. 71, pp. 31-48, 2017. Available: 10.1016/j.jbi.2017.05.011 [Accessed 13 December 2020].

[3] R. Essery, A. Geraghty, S. Kirby and L. Yardley, "Predictors of adherence to home-based physical therapies: a systematic review", Disability and Rehabilitation, vol. 39, no. 6, pp. 519-534, 2016. Available: 10.3109/09638288.2016.1153160 [Accessed 13 December 2020].