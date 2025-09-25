# Solución Taller: Introducción a RabbitMQ.


**Autor:** Cristian Javier Gómez Pérez  
**Código:** 202310427  

---

## Flujo Sending

**Pasos:**

1. Se establece la conexion con el servidor RabbitMQ

![Paso 1 ](Pruebas/Imagen1.png)

2. Se crea una cola con el mensaje de saludo donde se entregará el mensaje, para asegurarse de que el destinatario exista. 

![Paso 2 ](Pruebas/Imagen2.png)

3. Se hace que el mensaje pase por un intercambio, especificando a que cola se dirigira el mensaje. 

![Paso 3 ](Pruebas/Imagen3.png)

4. Por ultimo, se cierra la conexion, asegurando que el bufer de red se vacio y que el mensaje se entrego correctamente.

![Paso 4 ](Pruebas/Imagen4.png)


## Flujo Receiving

**Pasos:**

1. Al igual que en el flujo anterior se establece la conexion con el servidor RabbitMQ, y se crea una cola con el mensaje de saludo donde se entregará el mensaje.

![Paso 1 ](Pruebas/Imagen5.png)

2. Se define la funcion callback, la cual va a ser llamada por la libreria Pika, esta funcion escribe por consola el mensaje recibido.

![Paso 2 ](Pruebas/Imagen6.png)

3. Se le indica a RabbitMQ que la funcion callback va a recibir mensajes de la cola "hello".

![Paso 3 ](Pruebas/Imagen7.png)

4. Finalmente, se ingresa el programa a un bucle que espera datos y ejecuta devoluciones de llamadas cuando sea necesario, adicional captura KeyboardInterrupt durante el apagado del programa.

![Paso 4 ](Pruebas/Imagen8.png)


## Flujo Putting it all together

**Pasos:**

1. Asi queda el codigo completo del archivo send.py

![Paso 1 ](Pruebas/Imagen9.png)

2. Asi queda el codigo completo del archivo received.py

![Paso 2 ](Pruebas/Imagen10.png)

3. Finalmente, en la siguiente imagen se muestra ambos contenedores corriendo, donde en la shell a la derecha se ven los logs del receptor, donde primero se muestra el mensaje del estado de espera de un mensaje, luego, cuando se ejecuta el contenedor del emisor (shell de la izquierda) y este muestra el mensaje de envio correcto de mensaje, el receptor muestra que recibio el mensaje correctamente.

![Paso 3 ](Pruebas/Imagen11.png)