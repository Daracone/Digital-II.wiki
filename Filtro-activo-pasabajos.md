## Filtro activo de primer orden

Se escogió un filtro activo de primer orden por dos razones que se mencionaran a continuación:

1. La señal que se desea desea dejar en la banda de paso es de frecuencia nula, por lo tanto no es necesario aumentar el grado del filtro para filtrar una frecuencia exacta, de esta manera solo se debe escoger una frecuencia de corte muy baja, de manera que aunque la pendiente de la zona de transición sea baja las altas frecuencia no pasen( ruido ).

2. Se pensó en un filtro activo por dos razones: la primera es que el sistema realimentado impide la variación del sistema ante cambios externos; la segunda es el acople de impedancias que se tiene con el amplificador operacional, ya que el amplificador tiene una impedancia de entrada alta y baja de salida.

### Diseño

Se propuso el siguiente diseño:

![](https://cloud.githubusercontent.com/assets/13931827/10125810/51136d68-6547-11e5-9217-d5d46d9d0183.jpg)

La función de transferencia de este sistema esta dada por la siguiente expresión:

