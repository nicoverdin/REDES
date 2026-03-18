La capa de transporte ofrece dos servicios principales, y programar para cada uno es completamente distinto.

- [[UDP (User Datagram Protocol)]]
- [[TCP (Transmission Control Protocol)]]

**Flashcards Bloque 3:**

>[!FAQ]- ¿Cuáles son las características del servicio TCP?
>Es un servicio **confiable, orientado a conexión**, e incluye **control de flujo y control de congestión**.

>[!FAQ]- ¿Cuáles son las características del servicio UDP?
>Es un servicio **no confiable y no orientado a conexión**.

>[!FAQ]- ¿Qué ocurre cuando un servidor TCP llama al método accept?
>El servidor se **bloquea** esperando hasta que llega una nueva conexión. Al recibirla, **crea un NUEVO socket** dedicado exclusivamente para ese cliente.

>[!FAQ]- ¿Qué métodos utiliza UDP para enviar y recibir datos en código?
>Utiliza **sendto()** y **recvfrom()**, ya que cada datagrama debe incluir la dirección IP y el puerto de destino.

>[!FAQ]- ¿Qué métodos exclusivos utiliza TCP para establecer la conexión?
>El servidor utiliza **listen()** para establecer la cola de espera y **accept()** para aceptar clientes. El cliente utiliza **connect()** para iniciar la comunicación.

>[!FAQ]- ¿En TCP, quíen inicia la conexión?
>El **cliente** siempre inicia la conexión, para lo cual el proceso servidor debe estar ya corriendo y a la escucha.
