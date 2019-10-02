# SOLINDAR: ANTEPROYECTO

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/motor%20a%20pasos%20con%20sensores.PNG)

## Requerimientos Técnicos:
* El proyecto consistirá en la fabricación de un SONAR LIDAR 2D 
* Rango de 30mm a 80mm (Determinados por el sensor infrarrojo) 
* Resolución angular (dependerá del cono de emisión de ambos sensores y el paso del motor) 
* Frecuencia de actualización más rápida permitida por el hardware. 
* Deben obligatoriamente calcular los errores en las mediciones: cuantización, muestreo, tolerancia de los sensores. Indicar cómo se propagan los errores hacia la lectura final 
* Protocolo de comunicaciones: Entre todos los grupos deben acordar un protocolo común para la transmisión de datos desde el microcontrolador a la PC. Grupos con proyectos similares deberán intercambiar datos. 
* Modo con filtrado de datos incluido en microcontrolador 
* Interfaz de usuario donde se pueda: 
1.  seleccionar la vista SONAR / LIDAR / FUSIÓN 
2.  Saber la posición actual del sistema 
3.  Observar el mapa 2D 
4.  Guardar los datos en un log
* El proyecto debe incluir la elaboración de una aplicación para usuarios en un lenguaje de alto nivel. Se recomienda LabVIEW, MATLAB, Processing o Python. Considere que en el proyecto B requerirá el uso de comunicación TCP/IP
* Se utilizará GitHub como sistema de control de versiones del desarrollo de firmware, software y hardware. Se les hará llegar una plantilla con la distribución del repositorio.
* Todos los informes y la documentación del proyecto será entregada a través de la wiki del repositorio.
* Documentar con videos y material audiovisual y agregar a la wiki de git-hub


## MOTOR A PASOS

## SONAR

El sensor ultrasonido SRF04, es un sensor de distancias capaz de detectar objetos y calcular la distancia a la que se encuentra en un rango de 3 a 300 cm.   
![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/ultrasonico%20SRF04.png)

Funciona emitiendo impulsos de ultrasonidos que viajan a la velocidad del sonido hasta alcanzar un objeto, entonces el sonido es reflejado y captado de nuevo por el receptor de ultrasonidos. Lo que hace el controlador incorporado es emitir una ráfaga de impulsos ya continuación empieza a contar el tiempo que tarda en llegar el eco. Este tiempo se traduce en un pulso de eco de anchura proporcional a la distancia a la que se encuentra el objeto.
![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/funcionamiento%20del%20sensor%20ultrasonico.png)
![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/tabla%20con%20especificaciones%20del%20sensor%20SRF04.png)
## LINDAR

El Sharp GP2D12 es un sensor medidor de distancias por infrarrojos que indica mediante una salida analógica la distancia medida. La tensión de salida varia de forma no lineal cuando se detecta un objeto en una distancia entre 10 y 80 cm. La salida esta disponible de forma continua y su valor es actualizado cada 32 ms.

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Infrarrojo%20GP2D12.PNG)
![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/tabla%20y%20grafica%20con%20especificaciones%20del%20infrarrojo%20GP2D12.png)

### FUNCIONAMIENTO COMBINADO DEL SONAR Y LINDAR

## PROTOCOLO DE COMUNICACIÓN 