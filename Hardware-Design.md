### Sketch of the proposed module

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/dise%C3%B1o1%20(1)%20(1).jpg)

### Electronics

In summary, we proposed to develop a circuit similar to the image below, coupling the thermistor, sound sensor LM393 (RR) and MAX3100 (HR and SPO2)


![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/hardware%20ear.png)
##### Imagen recuperada de https://scholar.sun.ac.za/bitstream/handle/10019.1/102943/bestbier_development_2017.pdf?sequence=1&isAllowed=y.

Based on the following [link](https://www.teachmemicro.com/max30100-arduino-heart-rate-sensor/), we made the following modifications before using the MAX3100 sensor. 

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/details.PNG)

The following image has the electronic components used.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/diagrama_pictorico.png)

### Arduino code

We implemented a Finite State Machine (FSM) for precised control in measurements and the establishment of safety ranges. The FSM is showed below.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/fsm.png)

### Adquisición de señales
Para asegurar la validez de la estimación de la frecuencia respiratoria mediante sensores, se plantea utilizar dos sensores: el termistor NTC103 y el sensor de sonido FC04-LM393. En resumen, el funcionamiento es el siguiente: mientras el termistor detecta los cambios de temperatura correspondientes a la inhalación y exhalación del paciente, el sensor de sonido se configuró - ajustando el potenciómetro - para detectar frecuencias mayores e iguales (ligeramente menores) a la del sonido de la exhalación. De esta manera, cuando el microcontrolador detecta un valor máximo de temperatura y este se corresponde con el valor de *HIGH* del sensor de sonido, se interpreta como una exhalación. 

Al inicio se planteó utilizar solo el sensor de temperatura; sin embargo, la señal obtenida es ruidosa. Considerando que el diseño de filtros aumenta el precio y tamaño en la placa, se consideró utilizar el sensor de sonido y acoplar su medición (como ya se detalló) a la señal de temperatura. Finalmente, con el objetivo de evitar falsos positivos, se diseño un filtro digital, de forma que se detecte solo el sonido de la exhalación por su frecuencia y su duración. Así, el microcontrolador evita un positivo cuando existan a la vez un valor máximo de temperatura y frecuencias altas de sonido (e.g) un ambiente ruidoso

Respecto a la frecuencia cardiaca y saturación de oxígeno, el sensor MAX30100 presenta evidencia sólida en su hoja de datos. Sin embargo, como se plantea una aplicación inusual - en el lóbulo de la oreja -, se evaluará la medida que pueda obtenerse del sensor respecto a un pulsioxímetro comercial *Pulse Oximeter JPD-500D*.

