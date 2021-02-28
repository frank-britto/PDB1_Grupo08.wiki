### Sketch of the proposed module

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/dise%C3%B1o1%20(1)%20(1).jpg)

### Electronics

In summary, we proposed to develop a circuit similar to the image below, coupling the thermistor, sound sensor LM393 (RR) and MAX3100 (HR and SPO2)


![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/hardware%20ear.png)
##### Recovered from https://scholar.sun.ac.za/bitstream/handle/10019.1/102943/bestbier_development_2017.pdf?sequence=1&isAllowed=y.

Based on the following [link](https://www.teachmemicro.com/max30100-arduino-heart-rate-sensor/), we made the following modifications before using the MAX3100 sensor. 

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/details.PNG)

The following image has the electronic components used.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/diagrama_pictorico.png)

### Arduino code

We implemented a Finite State Machine (FSM) for precised control in measurements and the establishment of safety ranges. The FSM is showed below.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/fsm.png)



