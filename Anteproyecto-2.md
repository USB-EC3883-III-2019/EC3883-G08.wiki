# Introducción: 
El nuevo proyecto consiste en utilizar la estructura motor-micro-sensores como “torre” para enviar y recibir mensajes infrarrojos a través de diferentes “torres” hasta que dicho mensaje alcance su destino final. La idea es que una torre en modo “master” codifique una trama que contenga el mensaje, además de las direcciones por las que debe pasar el mismo. Para enviar se utilizará un emisor de infrarrojo y para recibir un receptor, colocados en la base del motor que gira.

# Zonas: 
Se conoce la posición del motor por los grados que realiza en cada paso, así que se separará el arco total realizable en un conjunto de zonas definidas por rangos angulares. En total el mensaje debe contener 4 direcciones, o zonas por las cuales debe ser enviado el mensaje y la última dirección que lo recibe es a quien estaba dirigido inicialmente.
Modo “Master”: Es la torre que codifica, por lo tanto debe ser capaz de escoger la cantidad de torres por la cual pasará el mensaje, definir las direcciones de las torres, escoger el mensaje a enviar, y finalmente recibir el mensaje de vuelta.
Modo “Esclavo”: Primeramente recibe el mensaje, lo desencapsula y elimina del mismo los bits correspondientes a su propia dirección, de manera que solamente resten las direcciones restantes,  y muestra el mensaje recibido antes de reenviarlo a la siguiente torre.

# Trama: 
El protocolo del mensaje a enviar consiste de 4 bytes estructurados de la siguiente manera:

![](https://github.com/USB-EC3883-III-2019/EC3883-G08/blob/master/docs/tramaP2.PNG)

El mensaje M a enviar consiste máximo en 8 bits, mientras que Z1, Z2, Z3 y Z4 son las zonas por las cuales se enviará el mensaje, por ende, el mensaje no puede pasar por más de 5 torres. Es importante destacar que las zonas son distintas para cada torres como se puede observar en el diagrama, ya que un mensaje que envía una torres por su zona 1, puede ser recibido por la zona 2 de otra torre, y así sucesivamente, por lo que la emisión del mensaje se debe hacer conociendo las zonas de cada torre por la que circulará el mensaje. 
