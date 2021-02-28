#### Recovery time: heart rate, respiratory rate and oxigen saturation

Lung function and the strength of the muscles involved in breathing are affected in ICU survivors due to their prolonged stay specially in mechanical ventilation. Therefore, monitoring the lung function, diffusion capacity and strength of inspiratory and expiratory muscles is recommendes ([Smith, et al., 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7188154/)). This information allows the rehabilitation team to optimize physical therapy to meet the specific needs of the patient. 

For the low functionality prototype, the application of pulse oximetry is proposed to obtain the **recovery time** of the patient, regarding his or her heart rate (HR) and oxigen saturation (SPO2). That is, measuring how long it takes for the patient´s vital signs to return to their baseline state. Likewise, we seek to couple the respiratory rate (RR) to the same parameter. In this way, the therapist will be able to know how the exercise routine affects the patient.

#### Pulse oximetry

The physical principle behind the conventional pulse oximeter is [photoplethysmography](https://www.nytimes.com/2020/04/24/well/live/coronavirus-pulse-oximeter-oxygen.html) (PPG) in peripheral areas of the body. Therefore, a condition, either environmental or physiological) that alters perfusion can compromise the reliability of measurements ([Mase, Micarelli & Strapazzon, 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7596679/)). Consequently, and aiming to improve also patient´s comfort when using a device while doing exercise, we proposed to relocate the measurement probe. Common alternatives include the earlobe and forehead, or the complementing the finger measurement with the application of heat or a vasodilator cream ([Ascha, et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6138536/)). On this occasion, the earlobe was selected for the design of the device, based on the review of the state of the art (Mase, Micarelli & Strapazzon, 2020)([Bestbier & Fourie, 2018](https://ieeexplore.ieee.org/document/8363196))([Shavini, s.f](http://shavini.georgetown.domains/pulseoxi.html))([Ravi, Kumar & Sridharan,2017](https://www.hackster.io/aditi/aditi-affordable-diagnostic-thermal-incubator-236ef5)) and preliminary user-experience surveys with a focus group.

The following images exemplify the module that will be developed in the presente project.


![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/ear_oximeter.PNG)


##### Earlobe pulse oximeter. Images recover from https://www.hackster.io/aditi/aditi-affordable-diagnostic-thermal-incubator-236ef5 (left), http://shavini.georgetown.domains/pulseoxi.html / https://pexdesign.de/en/pulse-oximeter-en/ (right)

#### Respiratory rate (old)

As alternatives for the measurement of respiratory rate, there are algorithms for estimating respiratory rate (RR) from an EKG or PPG ([Charlton, et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5390977/)), PPG techniques ([Hoilet, et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6448578/)), WiFi signals ([Adib, et al., 2015](http://www.mit.edu/~fadel/papers/vitalradio-paper.pdf)) and by stimating the frequency through sensors ([Esteban,2016](https://repositorio.uniandes.edu.co/bitstream/handle/1992/14223/u729648.pdf?sequence=1))([Bhatttacharya, Bandyopadhyay & Kalaivani, 2017](https://ieeexplore.ieee.org/document/8203633))([Massaroni, et al., 2019](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6413190/)). According to the design requirements defined for this project and evaluating our budget, the last option was chosen for estimating the respiratory rate. Based on the systematic review carried out by ([Jayatilleka & Halgamugee, 2020](https://findanexpert.unimelb.edu.au/scholarlywork/1480028-internet-of-things-in-healthcare--smart-devices--sensors--and-systems-related-to-diseases-and-health-conditions)), we propose to use a temperature sensor and complement its measurements with a sound sensor to perform the respiratory rate estimation.

* Regarding the temperature sensor, we propose to obtain the temperature changes corresponding to inspiration and expiration thought the use of a NTC thermistor. This technique is based on the system developed by ([Patel, et al., 2015](https://ui.adsabs.harvard.edu/abs/2015AIPC.1665f0007P/abstract)) and seeks to obtain a graph similar to the one presented below.


![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/temperature%20(1).png)

##### Recover from https://ui.adsabs.harvard.edu/abs/2015AIPC.1665f0007P/abstract

* Regarding the sound sensor, we propose to use the LM393 sound sensor and adjust its sensitivity to detect the sound made by exhalations. This measurements will be coupled with the temperature changes measured by the thermistor to estimate the respiratory rate. 

#### Respiratory rate (new)

By subsequent preliminary tests, we found that the use of the thermistor for the present project was not cost-effective due to the quantity and complexity of the filters that had to be implemented to obtain a reliable signal. We decided to use only the sound sensor with a manual adjustment in its potintiometer and the implementation of digital filters. (see [Pruebas preliminares](https://github.com/frank-britto/PDB1_Grupo08/wiki/Pruebas-preliminares-:-Signos-vitales))

