#### Recovery time: heart rate, respiratory rate and oxigen saturation

Lung function and the strength of the muscles involved in breathing are affected in ICU survivors due to their prolonged stay specially in mechanical ventilation. Therefore, monitoring the lung function, diffusion capacity and strength of inspiratory and expiratory muscles is recommendes ([Smith, et al., 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7188154/)). This information allows the rehabilitation team to optimize physical therapy to meet the specific needs of the patient. 

For the low functionality prototype, the application of pulse oximetry is proposed to obtain the **recovery time** of the patient, regarding his or her heart rate (HR) and oxigen saturation (SPO2). That is, measuring how long it takes for the patient´s vital signs to return to their baseline state. Likewise, we seek to couple the respiratory rate (RR) to the same parameter. In this way, the therapist will be able to know how the exercise routine affects the patient.

#### Pulse oximetry

The physical principle behind the conventional pulse oximeter is [photoplethysmography](https://www.nytimes.com/2020/04/24/well/live/coronavirus-pulse-oximeter-oxygen.html) (PPG) in peripheral areas of the body. Therefore, a condition, either environmental or physiological) that alters perfusion can compromise the reliability of measurements ([Mase, Micarelli & Strapazzon, 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7596679/)). Consequently, and aiming to improve also patient´s comfort when using a device while doing exercise, we proposed to relocate the measurement probe. Common alternatives include the earlobe and forehead, or the complementing the finger measurement with the application of heat or a vasodilator cream ([Ascha, et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6138536/)). On this occasion, the earlobe was selected for the design of the device, based on the review of the state of the art (Mase, Micarelli & Strapazzon, 2020)([Bestbier & Fourie, 2018](https://ieeexplore.ieee.org/document/8363196))([Shavini, s.f](http://shavini.georgetown.domains/pulseoxi.html))([Ravi, Kumar & Sridharan,2017](https://www.hackster.io/aditi/aditi-affordable-diagnostic-thermal-incubator-236ef5)) and preliminary user-experience surveys with a focus group.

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

