## Diagrama general del sensor óptico

El sistema de sensado esta compuesto por varias etapas, en la primera (F.P) se envía una señal que pasa a través de un mezclador y se envía por un láser óptico, este a su vez recibe de vuelta la señal modificada por el medio a través de un sensor óptico. La señal modificada se devuelve por el mezclador y es enviada hacia otro sensor óptico, este lee un valor predeterminado que va a servir como punto de referencia, después se realiza la diferencia entre la señal de referencia y la leída del ambiente, esta diferencia se envía a un sistema que traduce la señal óptica en pulsos de voltaje.

La salida del conversor es una señal sinusoidal sin sentido real, después de esto se tiene se tiene el bloque que representa el proyecto de la materia, este envía una señal con sentido( Temperatura, desgaste, etc.), que puede estar escalada, a través de comunicación wifi, la información actualiza una pagina web, en esta se realiza la conversión necesaria de escalamiento.

A continuación se puede ver el diagrama general.

![](https://cloud.githubusercontent.com/assets/13931827/9429888/2002e554-49a5-11e5-9efc-97f5dd0ec180.jpg)