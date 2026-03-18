Para acelerar Internet y no saturar los enlaces de acceso de empresas y universidades, se usan las **Cachés Web (Servidores Proxy)**.

**¿Cómo funciona?**
El navegador de un usuario en la UAM no pide la web directamente al servidor de Google. Se la pide a la caché local de la UAM. Si la caché ya tiene la página guardada de un usuario anterior, se la devuelve al instante. Si no la tiene, la caché sale a Internet, la descarga, guarda una copia y se la da al usuario.

**Ventajas:** Reduce drásticamente el tiempo de respuesta (menos saltos de red) y ahorra muchísimo ancho de banda en el enlace de salida de la organización.

**El problema de la actualización (GET Condicional):** Para no entregar páginas obsoletas, la caché (o el propio navegador) preguntan al servidor: "Oye, dame este archivo SOLO si ha cambiado desde ayer".
- Si no ha cambiado, el servidor devuelve un *304 Not Modified*.
- Si ha cambiado, devuelve un *200 OK* con el archivo nuevo.

**Flashcards Bloque 4:**

>[!FAQ]- ¿Qué es una Caché Web (Servidor Proxy)?
>Un servidor local que intercepta las peticiones de los clientes. Si tiene el objeto guardado, lo devuelve; si no, lo pide al servidor original, lo guarda para el futuro y se lo da al cliente.

>[!FAQ]- ¿Cuáles son las dos principales ventajas de una Caché Web?
>1. **Reduce los tiempos de respuesta** al estar más cerca del cliente.
>2. **Reduce el tráfico** y libera el ancho de banda en el enlace de salida de la organización.

>[!FAQ]- ¿Qué es un GET condicional?
>Es un mecanismo para no descargar recursos repetidos. La caché o el navegador pide un objeto **solo si ha sido modificado** desde la última vez que lo descargó.

>[!FAQ]- ¿Qué cabecera HTTP se utiliza para hacer un GET condicional?
>*If-modified-since: \<fecha>*

>[!FAQ]- ¿Qué responde el servidor si el objeto NO ha sido modificado?
>Devuelve el código de estado *HTTP/1.1 304 Not Modified* y NO incluye el archivo en el cuerpo del mensaje, ahorrando así datos.
