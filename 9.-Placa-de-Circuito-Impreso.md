Para realizar la PCB (Printed Circuit Board) empleamos el entorno de software KiCad, que pone a disposición distintas aplicaciones necesarias para la generación del circuito impreso como son: Eesquema, Pcbnew y Cvpcb. A continuación, se muestra una imagen de la vista principal del programacon las principales herramientas empleadas. 

![principal](https://cloud.githubusercontent.com/assets/13935007/11635223/4c746b30-9ce3-11e5-8aad-2c7d33b89838.png)

1. Eeschema - Electronic Schematic Editor.
2. Pcbnew - Printed Circuit Board Editor.
3. PCB Footprint Editor.
4. Lista de archivos del proyecto.

## Esquemático

Para realizar la PCB en primer lugar pulsamos el botón Editor del esquemático (Eesquema) en el cual se abre un lienzo sobre el cual debemos definir nuestros componentes y como se encuentran conectados. En la siguiente imagen se muestra de forma general el esquemátio resultante.

![esquematico](https://cloud.githubusercontent.com/assets/13935007/11640661/bade84a2-9d01-11e5-9db5-0b440f9c1303.png)

Ahora, se muestra más detalladamente las conexiones realizadas:

1. Terminales 

   a) Terminales de alimentación. Se conectan a una fuente de +9/-9 V.

![conex3](https://cloud.githubusercontent.com/assets/13935007/11641154/b9ce1f16-9d04-11e5-9de9-c1bd0ed82034.png)

   b) Terminales para el ESP8266, a través de las cuales llegan las señales desde la FPGA que son enviadas al dispositivo.

![conex2](https://cloud.githubusercontent.com/assets/13935007/11641155/b9cef4e0-9d04-11e5-8532-493d2e92efd9.png)

   c) Terminales para la LCD, a través de las cuales llegan las señales desde la FPGA que son enviadas al dispositivo.

![conex1](https://cloud.githubusercontent.com/assets/13935007/11641153/b9b8d458-9d04-11e5-891e-5087cffda2fd.png)

   d) Terminales varias. 
   Las terminales TX y RX son empleadas para controlar el ESP8266 y provienen de la FPGA. La terminal de 3.3 V se emplea 
   para alimentar el mismo dispositivo. Las terminales de E y RS se conectan a la LCD a terminales que tienen el mismo 
   nombre y se emplean para enviar señales desde la FPGA. DO, CLK y RS, son señales necesarias para la comunicación entre 
   la FPGA y el conversor análogo digital ADC0831.

![conex0](https://cloud.githubusercontent.com/assets/13935007/11641152/b99a84e4-9d04-11e5-91ab-dc27d8a89089.png)


2. Switches. Se emplean para controlar la alimentación proveniente de la fuente de +9 y -9 V. Los Power Flag son una indicación de que lo que está conectado a esos puntos se emplea como fuente de alimentación.

![fuente](https://cloud.githubusercontent.com/assets/13935007/11641037/018b71a6-9d04-11e5-9aa5-9c0c6c5de36d.png)


3. Regulador de 5 V. 

![fuente1](https://cloud.githubusercontent.com/assets/13935007/11641954/2f2c55d0-9d09-11e5-96a5-0adf00af3dcd.png)

4. LCD.

![lcd](https://cloud.githubusercontent.com/assets/13935007/11641970/446129a8-9d09-11e5-8db6-b3b8c628af8e.png)

5. ADC0831 y LM324 que coniene los amplificadores operacionales empleados para la amplificación y el filtro activo.

![lmadc](https://cloud.githubusercontent.com/assets/13935007/11642042/cb77aae8-9d09-11e5-8fa3-8db139787b72.png)

 
## cvPcb 

En el Editor del esquemático seleccionamos el boton de la aplicación cvPcb en el cual seleccionamos un footprint para cada componente que es un modelo que permite la visulaización en 3D, además de si es requerido la simulación en Spice. Por último, generamos el netlist el cual es un fichero que contiene las conexiones entre los componentes que va a ser empleado en el diseño como tal de la PCB además de los footprints.

## Pcbnew

Después de esto, en la ventana principal del programa pulsamos la aplicación Pcbnew, que es el editor de la placa de circuito impreso e importamos el netlist generado, que ya contiene los modelos respectivos de cada componente. En esta aplicación, organizamos el circuito y trazamos los caminos de cobre que conectan los componentes. En la siguiente imagen se muestra el circuito listo para su impresión en la placa.

![pcb0](https://cloud.githubusercontent.com/assets/13935007/11643030/62aa3412-9d0f-11e5-9239-1530956e0ab1.png)
![pcb1](https://cloud.githubusercontent.com/assets/13935007/11643210/6f339bdc-9d10-11e5-9ccc-b67c31bb7b9d.png)

La visulaización en 3D la podemos observar a continuación:

![3d0](https://cloud.githubusercontent.com/assets/13935007/11643134/df9c8704-9d0f-11e5-8e6f-185f517fcb84.png)
![3d1](https://cloud.githubusercontent.com/assets/13935007/11643065/8f3e1b42-9d0f-11e5-9ac5-950a885edc05.png)
![3d2](https://cloud.githubusercontent.com/assets/13935007/11643066/8f578c08-9d0f-11e5-9b3d-2f647c738bc3.png)

Por último en el menú File->Plot, generamos los archivos pdf necesarios para realizar la impresión. 

