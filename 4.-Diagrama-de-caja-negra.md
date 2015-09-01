## Características generales

La señal que se obtiene después de la etapa de sensado tiene forma sinusoidal y su amplitud es alrededor de 400 mV, así que después de esta parte se tiene un periférico que se encuentra conectado al microprocesador LM32, este se encarga de realizar la conversion analoga-digital, despues de esto se requiere un filtro activo que halle el valor RMS de la señal. Al tener un valor interpretable, se requiere de un modulo para enviar la informacion via WIFI a la pagina web, por ultimo en la misma pagina se realiza la conversion de la señal DC al valor que se quiere medir (Temperatura).

# Diagrama de caja negra

![](https://cloud.githubusercontent.com/assets/13931827/9429921/4f577dc8-49a6-11e5-8656-b815736373f0.jpeg)