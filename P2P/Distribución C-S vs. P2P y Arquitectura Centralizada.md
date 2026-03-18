**¿Cuánto se tarda en enviar un archivo de tamaño F a N nodos?**

- **Cliente-Servidor (C-S):** El servidor tiene que subir el archivo N veces. El tiempo total depende totalmente del ancho de banda de subida del servidor y crece linealmente con el número de clientes.
- **P2P:** El servidor original solo necesita subir **una copia** del archivo. A partir de ahí, la red utiliza el ancho de banda de subida de todos los nodos sumados para pasarse el archivo entre ellos.

[[El caso de Napster (Arquitectura Centralizada)]]

>[!FAQ]- En una red Cliente-Servidor, ¿de qué depende principalmente el tiempo de distribución de un archivo?
>Del **ancho de banda de subida del servidor**. El servidor tiene que subir el archivo N (número de nodos) veces de forma secuencial.

>[!FAQ]- ¿Por qué la distribución P2P escala mucho mejor que C-S?
>Porque el servidor solo necesita subir una copia, y a partir de ahí la tasa máxima de subida es la del servidor **MÁS la de todos los nodos juntos**.

>[!FAQ]- ¿Qué arquitectura P2P utilizaba Napster?
>Arquitectura **Centralizada**.

>[!FAQ]- ¿Qué quiere decir que Napster era "centralizado"?
>Que la transferencia de datos era descentralizada (nodo a nodo), pero la **búsqueda de información era centralizada** (dependía del servidor de descubrimiento).

>[!FAQ]- ¿Cuáles son las 3 desventajas de la arquitectura centralizada (tipo Napster)?
>1. Punto único de fallo
>2. Rendimiento limitado
>3. Problemas de copyright al tener el servidor constancia del contenido ilegal compartido
