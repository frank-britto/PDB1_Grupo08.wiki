#### Frecuencia respiratoria: sensor de temperatura

Al inicio, se planteó el uso de un [sensor LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf), elegido en base al encapsulado que presenta y la precisión de sus resultados. Sin embargo, al realizar pruebas inspirando y espirando de manera directa en el sensor, se obtuvo una respuesta lenta a los cambios de temperatura - baja precisión para la presente aplicación -, como puede observarse en la siguiente gráfica.

![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/LM35.png)

Posteriormente, se planteó el uso de un [termistor NTC 103](https://www.murata.com/~/media/webrenewal/support/library/catalog/products/thermistor/ntc/r44e.ashx) de 10kΩ. Para la prueba, se colocó plástico frente al mismo y se acomodó a 1 cm de la boca. Luego, se realizaron 10 respiraciones de intensidad media-baja. La captura de datos se realizó mediante un Arduino UNO.

##### Implementación del hardware
![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/arduino_test.PNG)

##### Resultado
![](https://github.com/frank-britto/PDB1_Grupo08/blob/main/Im%C3%A1genes/prueba1.png)

#### Frecuencia respiratoria: sensor de sonido

Para estimar la frecuencia respiratoria, se busca que la detección de un sonido por parte del sensor LM393 coincida con un aumento de temperatura medido por el termistor. De esta forma, se estaría detectando una espiración del paciente. 

Como prueba, se instaló el sensor con un pin a GND, uno a la alimentación del Arduino UNO y el último a un pin digital. La señal de sonido del sensor será de *HIGH* cuando se detecte algún sonido y *LOW* si no se detecta. Además, se ajustó el potenciómetro integrado en el sensor (prueba y error) hasta que se detecte solo el sonido de la espiración, mas no el de la inspiración.

