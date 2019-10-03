# SOLINDAR: ANTEPROYECTO

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/motor%20a%20pasos%20con%20sensores.PNG)

## Requerimientos Técnicos:
* El proyecto consistirá en la fabricación de un SONAR LIDAR 2D 
* Rango de 30mm a 80mm (Determinados por el sensor infrarrojo) 
* Resolución angular (dependerá del cono de emisión de ambos sensores y el paso del motor) 
* Frecuencia de actualización más rápida permitida por el hardware. 
* Cálculo de errores en las mediciones: cuantización, muestreo, tolerancia de los sensores. Indicar cómo se propagan los errores hacia la lectura final 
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

El motor de pasos es un dispositivo electromecánico capaz de convertir pulsos eléctricos en desplazamientos angulares discretos. En el caso del proyecto se cuenta con un motor de rotor de imán permanente unipolar de 6 cables. El funcionamiento unipolar es más simple que el caso bipolar porque utilizan un cable común a la fuente de alimentación y posteriormente se van colocando las otras conexiones a tierra. 

![Configuración unipolar](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Configuracion%20Unipolar.jpg)

Para generar los desplazamientos angulares (pasos) se van activando los pines de las bobinas en secuencia para que los bobinados desplacen el rotor magnético; el motor a utilizar cuenta con dos bobinas y 4 pines de activación y la secuencia determinada para hacer los pasos se encuentra en la siguiente figura.

![Secuencia de 4 fases](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Secuencia%20pasos.jpg)

Si la secuencia es cumplida de arriba hacia abajo genera una rotación en sentido horario, si se sigue la secuencia de abajo hacia arriba gira en sentido contrario. El motor utilizado realiza 42 pasos por revolución, lo cual implica que en cada paso el motor avanza 8.57 grados. Para tomar más muestras y tener una mejor medición de los sensores se trabajará con el motor a medio paso, lo cual implica usar una secuencia de 8 pasos en lugar de 4. 

![Secuencia de medio paso](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Secuencia%20medio%20paso.jpg)

Se espera girar el motor en un rango entre 180 grados y 270 grados para utilizar los sensores infrarrojo y ultrasónico en una buena cantidad de posiciones, que permitan tener mayor precisión en el proceso de medición. El máximo ángulo de giro sería 270 grados y trabajar con medios pasos implica que cada uno hará un desplazamiento de 4.28 grados, por lo tanto para determinar la posición de giro a la que se encuentra el motor se debe tomar en cuenta la posición inicial y la cantidad de pasos realizados. Para transmitir el ángulo es necesario reservar una cantidad de bits equivalente a la división entre el grado de giro y el número del ángulo de desplazamiento (a medio paso, igual a 4.28), aproximadamente igual a 63, por lo que 6 bits serán suficientes para llevar un registro de la posición del motor.


## SONAR

El sensor ultrasonido SRF04, es un sensor de distancias capaz de detectar objetos y calcular la distancia a la que se encuentra en un rango de 3 a 300 cm.   

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/ultrasonico%20SRF04.png)

El trigger activa al sensor generando un pulso corto de 10uS a la entrada del disparador para comenzar el rango. El SRF04 enviará una ráfaga de ultrasonido de 8 ciclos a 40 kHz y elevará su línea de eco alto. Luego escucha un eco, y tan pronto como detecta uno, baja la línea de eco nuevamente. Al cronometrar el pulso es posible calcule el rango en cm. Si no se detecta nada después de los 18ms, el SRF04 bajara su línea de eco de todos modos después de unos 36mS. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/funcionamiento%20del%20sensor%20ultrasonico.png)

El pulso de Echo es proporcional a la distancia, la anchura del pulso se mide en uS, y para obtener la distancia en cm, se debe dividir entre 58. La data que se obtiene del sensor ultrasónico, se debe almacenar en 9 bits, ya que el máximo es 300 que en binario es: 100101100. Y el mínimo es 3, que en binario seria 000000011.

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/tabla%20con%20especificaciones%20del%20sensor%20SRF04.png)

El circuito de acondicionamiento del sensor es el siguiente:

![Acondicionamiento SONAR](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Acondicionamiento%20Ultrasonido.JPG)


## LINDAR

El Sharp GP2D12 es un sensor medidor de distancias por infrarrojos que indica mediante una salida analógica la distancia medida. La tensión de salida varia de forma no lineal cuando se detecta un objeto en una distancia entre 10 y 80 cm. La salida esta disponible de forma continua y su valor es actualizado cada 32 ms.

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Infrarrojo%20GP2D12.PNG)

Como se puede observar, la curva característica del sensor es exponencial, cuya fórmula se puede expresar como: d=aV^b, para determinar las contantes se parte del voltaje que se obtiene al medir un objeto a distintas distancias conocidas y se hace un sistema de ecuaciones. 

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/tabla%20y%20grafica%20con%20especificaciones%20del%20infrarrojo%20GP2D12.png)

El valor máximo de voltaje que se obtendrá de este sensor en la medida mínima de 10cm es de 2.25V y para poder representarlo se usará la máxima resolución del ADC, es decir, se necesitarán 12 bits para enviar la data obtenida. 
El circuito de acondicionamiento del sensor es el siguiente:

![Acondicionamiento Infrarrojo](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/Acondicionamiento%20Infrarrojo.JPG)


## Fusión: SOLINDAR
El proyecto consiste en realizar un sistema que acople los dispositivos explicados anteriormente que permita la realización de un mapa 2D con los datos obtenidos por los sensores a lo largo del giro del motor. A la vez se requiere la realización de una GUI que permita la visualización de dicho mapa, pero que también presente la opción de ver el mapa con el aporte de cada sensor por su cuenta, y guarde los datos del mismo, incluyendo la posición actual del sistema.


## PROTOCOLO DE COMUNICACIÓN 
Para el protocolo de comunicación usaremos el siguiente entramado:
![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/entramado.PNG)

El envío de la data será realizado por bluetooth, con un ancho de banda de 500kbps.
