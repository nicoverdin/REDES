En una arquitectura P2P, todos los nodos son iguales y se comunican directamente entre sí. Los nodos se conectan de forma intermitente y cambian de IP, lo que hace que la gestión de red sea muy compleja. Ejemplos clásicos son BitTorrent (archivos), Bitcoin (criptomonedas) y Skype(VoIP).

Para que una red P2P funcione, necesita resolver tres operaciones básicas:

1. **Registro (Bootstrap):** Es el proceso por el que un nodo nuevo se une a la red. Hay dos soluciones:
	1. **Servidor de descubrimiento público:** Un servidor central te da una lista inicial de IPs de otros nodos. Es un punto único de fallo y permite al atacante mapear la red.
	2. **Lista embedida:** El propio software trae una lista de nodos "habituales" guardada en su código, pero requiere actualizaciones frecuentes.
2. **Búsqueda (Lookup):** La información se divide en "chunks" (trozos). Esta operación consiste en localizar qué nodo tiene cada trozo que necesitas.
3. **Descarga (Retrieval):** Te conectas directamente a los nodos que tienen la información y descargas los trozos, habitualmente de varios nodos a la vez.

**Flashcards Bloque 1:**

>[!FAQ]- ¿Qué define fundamentalmente a una red P2P?
>Cada cliente es **también un servidor** (los nodos son todos iguales) y se comunican directamente entre sí.

>[!FAQ]- ¿Cuáles son las 3 operaciones básicas de una red P2P?
>1. **Registro** (Bootstrap)
>2. **Búsqueda** de información (Lookup)
>3. **Descarga** de información (Retrieval)

>[!FAQ]- ¿Qué es el "Bootstrap" o Registro?
>Es el proceso por el que un **nodo nuevo se une a la red**.

>[!FAQ]- ¿Qué dos soluciones existen para el Registro (Bootstrap) en P2P?
>1. **Servidor de descubrimiento público**.
>2. **Lista de nodos embedidos** directamente en el código del software.

>[!FAQ]- ¿Por qué la información en P2P suele dividirse en "chunks"?
>Porque los trozos son más fáciles de intercambiar y almacenar de forma distribuida, permitiendo descargar de **distintos nodos a la vez**.
