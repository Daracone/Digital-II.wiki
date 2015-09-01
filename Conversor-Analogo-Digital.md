El proceso de convertir una señal análoga a digital esta dividido en tres partes principales.

## Muestreo de la señal

A continuación se puede ver un ejemplo de una señal análoga cualquiera:

![](https://cloud.githubusercontent.com/assets/13931827/9619389/6428a764-50d5-11e5-8d80-89db56b6cb34.jpg)
[1]

En esta etapa se toman valores secuenciales de la señal análoga, de manera que se fracciona esta en varias partes, los valores obtenidos se denominan muestras. Para saber que tantas muestras se toman de la señal original se debe especificar una frecuencia de muestro, en este caso nos basaremos en el teorema Nyquist, este afirma que para lograr una señal digital de calidad( análoga en el proceso contrario) se debe tomar una frecuencia de muestreo de exactamente el doble de la frecuencia de la señal análoga[2]. 

En la siguiente imagen se puede ver la señal inicial muestreada.

![](https://cloud.githubusercontent.com/assets/13931827/9619428/c82845a8-50d5-11e5-9be5-048b8e14d866.jpg)
[1]

## Cuantización de la señal análoga

En este paso cada valor muestreado se convierte en un numero discreto el cual representa un valor de voltaje de la señal original, de esta manera se obtienen valores decimales de diferentes niveles, dependiendo del numero de bits que se utilicen para realizar la conversion, se puede tener un rango mas amplio de posibles numeros que tomara el valor muestreado.

Señal cuantizada:

![](https://cloud.githubusercontent.com/assets/13931827/9619554/c7ed38ae-50d6-11e5-9b88-a2d599df5fca.jpg)
[1] 

## Codificación

En esta ultima etapa se realiza la codificación de los valores enteros discretos a valores binarios, de forma que se mantiene la forma de la señal análoga, pero ahora esta discretizada. 

![](https://cloud.githubusercontent.com/assets/13931827/9619589/237e16a2-50d7-11e5-98e9-fa6235f4c21a.jpg)
[1]

En la imagen anterior se tiene la señal con los valores ya codificados en binario, para este caso solo fue necesario el uso de 3 bits, ya que el máximo valor fue 7, pero esto restringe en gran medida la forma de la señal ya que si se tuvieran una mayor cantidad de bits, existirían valores intermedios y de esta manera la forma de la señal original seria mas exacta en formato digital. 

En la siguiente figura se puede apreciar la diferencia entre realizar el muestreo con 4 bits y 8 bits.

![](https://cloud.githubusercontent.com/assets/13931827/9619714/56c7be04-50d8-11e5-87cf-14ee7ee357bb.jpg)
[3]


como se puede ver esta de mejor manera definida la señal de 8 bits.

## Bibliografia

# Imágenes
(1) Así funciona la conversión análoga digital, http://www.asifunciona.com/electronica/af_conv_ad/conv_ad_5.htm. Consultado: Agosto 2015.
(3) Teorema del muestreo, http://www.ccapitalia.net/reso/articulos/historia_sampler/historiasampler.htm. Consultado: Septiembre 2015.

## Datos

(2)Jose Luis Martin Gonzales, Problemas resueltos de electrónica digital, Delta, 2007 Capitulo 10.1, Teorema de Nyquist 
  


  