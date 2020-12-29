#### Tiempo de recuperación: frecuencia cardiaca, frecuencia respiratoria y saturación de oxígeno

La función pulmonar y la fuerza de los músculos involucrados en la respiración se ve afectada en sobrevivientes a la UCI. Por lo tanto, se recomienda el monitoreo de la función pulmonar, la capacidad de difusión y la fuerza de los músculos inspiratorios y espiratorios ([Smith, et al., 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7188154/)). Esta información le permite al terapista adecuar la terapia física de modo que se adecue a las necesidades específicas del paciente. 

Para un primer prototipo, se propone la pulsioximetría aplicada para obtener el **tiempo de recuperación** del paciente, respecto a su frecuencia cardiaca (FC) y la saturación de oxígeno (SPO2). Es decir, cuanto tiempo demoran los signos vitales del paciente en volver a su estado basal. Asimismo, se busca acoplar al mismo parámetro la frecuencia respiratoria (FR). De esta manera, el terapista podrá conocer el impacto de determinados ejercicios en su paciente.

#### Pulsioximetría

El principio físico detrás del pulsioxímetro convencional es la [foto-pletismografía](https://www.nytimes.com/2020/04/24/well/live/coronavirus-pulse-oximeter-oxygen.html)(PPG) en áreas periféricas del cuerpo. Por lo tanto, una condición (ya sea ambiental o fisiológica) que altere la perfusión puede comprometer la fiabilidad de los resultados ([Mase, Micarelli & Strapazzon, 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7596679/)). En consecuencia, se propone cambiar de lugar a la sonda de medición. Entre las alternativas más comunes se encuentran el lóbulo de la oreja y la frente, o bien aplicar calor o una crema vasodilatadora al dedo. ([Ascha, et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6138536/)). En esta ocasión, se seleccionó  al lóbulo de la oreja para el diseño del dispositivo, basado en la revisión del estado del arte (Mase, Micarelli & Strapazzon, 2020)([Bestbier & Fourie, 2018](https://ieeexplore.ieee.org/document/8363196))([Shavini, s.f](http://shavini.georgetown.domains/pulseoxi.html))([Ravi, Kumar & Sridharan,2017](https://www.hackster.io/aditi/aditi-affordable-diagnostic-thermal-incubator-236ef5))

Las siguiente imágenes ejemplifican el módulo que se desea desarrollar para el presente proyecto.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/ear_oximeter.PNG)

##### Pulsioxímetro en el lóbulo de la oreja. Imágenes recuperadas de https://www.hackster.io/aditi/aditi-affordable-diagnostic-thermal-incubator-236ef5 (izquierda), http://shavini.georgetown.domains/pulseoxi.html / https://pexdesign.de/en/pulse-oximeter-en/ (derecha)

#### Frecuencia respiratoria

Como alternativas para la medición de la frecuencia respiratoria, se encuentran los algoritmos de estimación de la frecuencia respiratoria (RR) a partir de un ECG o PPG ([Charlton, et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5390977/)), técnicas de PPG ([Hoilet, et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6448578/)), señales Wifi ([Adib, et al., 2015](http://www.mit.edu/~fadel/papers/vitalradio-paper.pdf)) y mediante estimación de la frecuencia a través de sensores ([Esteban,2016](https://repositorio.uniandes.edu.co/bitstream/handle/1992/14223/u729648.pdf?sequence=1))([Bhatttacharya, Bandyopadhyay & Kalaivani, 2017](https://ieeexplore.ieee.org/document/8203633))([Massaroni, et al., 2019](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6413190/)). De acuerdo a los requerimientos de diseño definidos para este proyecto y evaluando el presupuesto del mismo, se decidió optar por la última opción para la estimación de la frecuencia cardiaca. En base a la revisión sistemática realizada por ([Jayatilleka & Halgamugee, 2020](https://findanexpert.unimelb.edu.au/scholarlywork/1480028-internet-of-things-in-healthcare--smart-devices--sensors--and-systems-related-to-diseases-and-health-conditions)), se propone utilizar un sensor de temperatura y, de forma complementaria, un sensor de sonido para realizar dicha estimación.

* Respecto al sensor de temperatura, se plantea obtener los cambios de temperatura correspondientes a la inspiración y espiración mediante el uso de un termistor. La presente técnica se basa en el sistema elaborado por ([Patel, et al., 2015](https://ui.adsabs.harvard.edu/abs/2015AIPC.1665f0007P/abstract)) y busca obtener una gráfica similar a la que se presenta a continuación.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/temperature%20(1).png)

##### Recuperado de https://ui.adsabs.harvard.edu/abs/2015AIPC.1665f0007P/abstract

* Respecto al sensor de sonido, se plantea utilizar el sensor de sonido LM393 y ajustar su sensibilidad para la detección del sonido realizado por una espiración. La presente medida se acoplará a los cambios de temperatura medidos por el termistor para estimar con mayor precisión la frecuencia respiratoria.

**Actualización:** por pruebas preliminares posteriores, se encontró que el uso del termistor para el presente proyecto no era costo-efectivo por la cantidad y complejidad de filtros analógicos que debían implementarse para obtener una señal fidedigna. Se decidió utilizar únicamente el sensor de sonido con un ajuste manual en su potenciómetro y filtros digitales (ver [Pruebas preliminares](https://github.com/frank-britto/PDB1_Grupo08/wiki/Pruebas-preliminares-:-Signos-vitales))

