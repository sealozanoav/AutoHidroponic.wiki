# Especificaciones 

A continuación se presentan las especificaciones de los sensores utilizados en el proyecto, así como su respectivo funcionamiento.

# Sensor de PH-4502C

## Funcionamiento:

El pH es una medida de acidez o alcalinidad de una disolución, la escala de pH varía entre 0 y 14. El pH indica la concentración de iones hidrógeno [H]+ presentes en determinadas disoluciones. Se puede cuantificar de forma precisa mediante un sensor que mide la diferencia de potencial entre dos electrodos: un electrodo de referencia (de plata/cloruro de plata) y un electrodo de vidrio que es sensible al ion de hidrógeno. Esto es lo que formará la sonda. 

## Sonda con conector BNC:

![](https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-15%20at%2002.36.16.jpeg)

Además hay que utilizar un circuito electrónico para acondicionar la señal adecuadamente y que podamos usar este sensor con un microcontrolador.

## Circuito

![](https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-15%20at%2001.19.58.jpeg)

A continuación se muestran las especificaciones del circuito del sensor.

![](https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-15%20at%2002.21.21.jpeg)

El circuito tiene 6 pines distribuidos así.

![](https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-15%20at%2002.21.21(1).jpeg)




## Calibración del sensor:

El potenciómetro más cercano al conector BNC de la sonda se encarga de regular el offset, mientras que el otro potenciómetro es el límite de pH.

* Offset:  El rango de medida de la sonda oscila entre valores negativos y positivos. El 0 representa un pH de 7.0. Así pues, se aplica un valor de offset al valor medido por la sonda, de tal manera que el ADC solo tendrá que tomar muestras de valores positivos de tensión. Por lo tanto, forzaremos un pH de 7.0 desconectando la sonda del circuito y cortocircuitando la parte externa del conector BNC con la interior. 
 
* Límite de pH: Este potenciómetro se utiliza para establecer un valor límite en el circuito sensor de pH que enciende el LED rojo, haciendo que la señal de pin Do se ponga en ON.
      
Además, tenemos que calcular la conversión de tensión que nos brindará el sensor de pH, para lo cual necesitaremos dos valores de referencia en pH, midiendo la tensión que devuelve el sensor en el pin Po. Para estos valores de referencia, fueron utilizadas dos soluciones de calibración en sobre, cuyos valores fueron de pH 4.01 y pH 6.86.

Al sensar y medir los valores de tensión con un multímetro, fueron obtenidos valores de tensión de 3.045 V y 2,532 V para las soluciones de pH 4.01 y pH 6.86 respectivamente.

![]( https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-14%20at%2018.20.56.jpeg)

A partir de estos datos y teniendo en cuenta que el sensor es lineal, tomamos el valor de pH como la variable dependiente, y el valor de tensión como la variable independiente, y formulamos la ecuación de una recta de la siguiente manera:

* Yo=6.86 pH
* Y1=4.01 pH
* Xo=2.532 V
* X1=3.045 V

* m=(Y1-Yo)/(X1-Xo)= (4.01-6.86)/(3.045-2.532)= **-5.5555**

* b=Yo-mX1=6.86-(-5.5555)*2.532= **20.9267**

Obteniendo así la ecuación _**Y = -5.55555*X + 20.9267**_

![](https://github.com/sealozanoav/AutoHidroponic/blob/master/WhatsApp%20Image%202019-03-15%20at%2002.41.22.jpeg)

A continuación, procedemos a conectar el sensor por medio de una entrada ADC, una alimentación de 5 V, y dos Gnd que están separadas en el circuito del sensor, pero que en realidad son la misma tierra.

## Código:

Consiste en tomar 10 muestras por medio de la entrada analógica, ordenarlas, y descartar los datos atípicos (la muestra más baja y la más alta en este caso). A continuación se calcula el valor medio con las muestras restantes convirtiendo el valor de tensión medido en una variable llamada PhVol.

Después, haciendo uso de la ecuación característica de nuestro sensor, obtenemos el pHValue (variable dependiente) a partir del pHVol (variable independiente), y por último imprimimos el valor obtenido.



