#### Respiratory rate: temperature sensor

At the beggining, we proposed the use of the 135 Series of [NTC Thermistors](https://www.ti.com/lit/ds/symlink/lm35.pdf), chosen due to its encapsulation and its precision in measurements. However, when carrying out tests by inhaling and exhaling directly on the sensor, a slow response to temperature changes was obtained (precision too low for the presente project), as you can see in the following figure.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/LM35.png)

After this initial test, we used a [103 Series NTC Thermistor](https://www.murata.com/~/media/webrenewal/support/library/catalog/products/thermistor/ntc/r44e.ashx) of 10kΩ. For the test, we create a plastic support for the sensor at 1 cm from the mouth. Then, 10 cycles of inhalation and exhalation were done at a mild-low frequency. The adquisition of data was made with an Arduino UNO.

##### Hardware implementation
![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/arduino_test.PNG)

##### Result
![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/prueba1.png)

#### Respiratory rate: sound sensor

**(old)** To estimate the respiratory rate, the Arduino code seek for a "match" between the detection of sound from the LM393 and the increase in temperature captured by the thermistor. In this way, we can detect the patient´s exhalation.

As a proof of concept, we install the LM393 to a pin in GND, one to the Arduino UNO energy source and one in a digital pin. The signal sound was read as *HIGH* when sound is detected and *LOW* if its is not detected. We adjust the potentiometer integrated in the sensor (trial and error) until the exhalation sound´s frequency was detected.

##### Result
![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/lm393.PNG)

For better visualization, the results were obtained from an Excel spreadsheet.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/excel2.png)

#### Pulse oximetry: MAX30100 sensor

To detect the heart rate and oxygen saturation, we used the MAX30100 sensor. Following the indications from its [datasheet (https://datasheets.maximintegrated.com/en/ds/MAX30100.pdf), we obtained the following result using the sensor in the index finger of the dominant hand of one member of the team.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/MAX3100.PNG)

Once we validate the correct functionality of the sensor, we compare the result from measuring heart rate and oxygen saturation between the MAX30100 sensor located in the earlobe and a commercial pulse oximeter (Pulse Oximeter JPD-500D). To obtain more precise readings, we adjust the sensor with a clip to the earlobe. Data adquired from this sensor was send via Bluetooth to a smartphone for better visualization.


![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/bluetooth.PNG)

For data analysis, measurements were exported from the Arduino UNO into an Excel spreadsheet.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/excel1.png)

From the image above, we can observe an imprecise measurement during the first 5 seconds, which is correlated with the image where data is being sent via Bluetooth to the smartphone. This detail will be taken into consideration for the code implementation in C++.

