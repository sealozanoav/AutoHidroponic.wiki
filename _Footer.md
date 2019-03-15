# Sensor de PH-4502C

## Circuito:

## Calibración del sensor:

El potenciómetro más cercano al conector BNC de la sonda se encarga de regular el offset, mientras que el otro potenciómetro es el límite de pH.

### Offset:  El rango de medida de la sonda oscila entre valores negativos y positivos. El 0 representa un pH de 7.0. Así pues, se aplica un valor de offset al valor medido por la sonda, de tal manera que el ADC solo tendrá que tomar muestras de valores positivos de tensión. Por lo tanto, forzaremos un pH de 7.0 desconectando la sonda del circuito y cortocircuitando la parte externa del conector BNC con la interior. 
 
### Límite de pH: Este potenciómetro es para establecer una valor del límite del circuito sensor de pH que hace que el LED rojo se encienda y la señal de pin Do se ponga en ON.
      
Además tenemos que calcular la conversión del voltaje que nos dará el sensor de pH para lo que necesitaremos dos valor de referencia de pH y medir el voltaje que devuelve el sensor en el pin Po. Lo más recomendable es utilizar una solución se calibración en sobre, también las hay en líquido pero es más fácil conservar las de sobre. Estas soluciones se venden en diferentes valores aunque los más comunes son  pH 4.01, pH 6.86 y pH 9.18.

Para calibrar el sensor se utilizaron dos soluciones en sobre de pH 4.01 y de pH 6.86, con las cuales se obtuvieron valores de tensión de 3.054 V y 2,532 V respectivamente.

A partir de estos datos y teniendo en cuenta que el sensor es lineal, tomamos el valor de pH como la variable dependiente, y el valor de tensión como la variable independiente, formulamos la ecuación de una recta de la siguiente manera:

Yo=6.86 pH, Y1= 4.01,  Xo=2.532V, X1= 3.045 V

m= (Y1-Yo)/(X1-Xo)= (4.01-6.86)/(3.045-2.532)= -5.55555

b=Yo-mX1=6.86-(-5.55555)*2.532= 20.92667

A continuación procedemos a conectar el sensor por medio de una entrada ADC, una alimentación de 5 V, y dos Gnd que están separadas en el circuito del sensor, pero se pueden usar como la misma.

Código:

Consiste en tomar 10 muestras por medio de la entrada analógica, ordenarlas, y descartar los datos atípicos (la muestra más baja y la más alta en este caso). A continuación se calcula el valor medio con las muestras restantes convirtiendo el valor de tensión medido en una variable llamada PhVol.

Después, haciendo uso de la ecuación característica de nuestro sensor, obtenemos una variable llamada pHValue (variable dependiente) a partir de la variable pHVol (variable independiente). Y por último imprimimos el valor obtenido.



