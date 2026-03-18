El rendimiento de la web depende de cómo gestionamos la conexión TCP subyacente y el tiempo que tarda un paquete en ir y volver, conocido como **RTT (Rount-Trip Time)**.

- **HTTP/1.0 (No persistente):** Por cada imagen, script o documento que tenía la página web, se abría una conexión TCP nueva, se descargaba el objeto y se cerraba. Era lentísimo por la penalización de crear conexiones (1.5 RTT por cada triste imagen).
- **HTTP/1.1 (Persistente + Pipelining):** Revolucionó la web. La conexión TCP se mantiene abierta (*Keep-Alive*). Además, introdujo el Pipelining: el cliente puede lanzar varias peticiones de golpe sin esperar a que llegue la primera respuesta.
	- **El problema (Bloqueo HOL):** El servidor HTTP/1.1 está obligado a responder en estricto orden de llegada (FIFO). Si pides un vídeo gigante de 1GB y luego un texto de 1KB, el texto tiene que esperar a que acabe el vídeo. Esto se llama **Bloqueo HOL (Head-of-Line blocking)**.
- **HTTP/2 (Multiplexing):** Actualización masiva en 2015. Pasa a ser un protocolo binario. Divide los objetos en "frames" (trozos) y los **intercala (multiplexing)** por una sola conexión. Así, los objetos pequeños no se atascan detrás de los grandes, solucionando el bloqueo HOL.

>[!FAQ]- ¿Qué es el RTT (Round-Trip Time)?
>Es el tiempo que tarda un paquete en **ir y volver** del servidor.

>[!FAQ]- ¿Cómo funcionan las conexiones en HTTP/1.0?
>Son **no-persistentes:** la conexión TCP se establece y se cierra para cada objeto individual que se descarga.

>[!FAQ]- ¿Qué mejoras introdujo HTTP/1.1?
>Introdujo las **conexiones persistentes** (la conexión TCP no se cierra, enviando varios objetos por la misma) y el **pipelining**.

>[!FAQ]- ¿Qué es el Pipelining en HTTP/1.1?
>Permite al cliente enviar una nueva petición tan pronto como encuentra un objeto, **sin esperar** la respuesta de la petición anterior.

>[!FAQ]- ¿Qué es el Bloqueo HOL (Head-of-Line blocking)?
>Es un problema de HTTP/1.1 donde el servidor debe responder en orden (FIFO). Los objetos pequeños **tienen que esperar** detrás de los objetos grandes para ser enviados.

>[!FAQ]- ¿Cómo soluciona HTTP/2 el Bloqueo HOL?
>Utilizando **multiplexing**. Divide los objetos en **frames** que pueden ser **intercalados**, permitiendo que los objetos pequeños se devuelvan rápidamente sin esperar a los grandes.

>[!FAQ]- Otra novedad importante de HTTP/2 (Push)
>El servidor puede enviar (push) objetos **no solicitados** por adelantado al cliente.
