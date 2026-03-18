Cuando escribes una URL en el navegador, se desencadena una búsqueda a contrarreloj.

**El Flujo (Ejemplo: Buscar www.rediris.es: desde la UAM)**

1. El navegador pregunta al **Resolver** (un proceso del Sistema Operativo).
2. El Resolver pregunta al **Servidor DNS Local** de tu red (en este caso el de la UAM).
3. Si el DNS Local no tiene la respuesta en su caché, inicia la búsqueda.
4. Pregunta al **Servidor Raíz**: *"¿Quién lleva los .es?"* El Raíz responde con la IP del Servidor TLD de .es.
5. Pregunta al **Servidor TLD (.es)**: *"¿Quién lleva rediris.es?"* El TLD responde con la IP del Servidor Primario de RedIRIS.
6. Pregunta al **Servidor Primario de RedIRIS**: *"¿Cuál es la IP exacta de www?"* El primario devuelve la IP final.
7. El DNS Local le entrega la IP y la guarda en su caché.

**Tipos de Consultas en el proceso:**
- **Consulta Recursiva:** El cliente le dice al DNS Local: *"Búscame esto, no me importa cómo, devuélveme solo el resultado final"*. (Paso 1 del flujo anterior).
- **Consultas Iterativas:** El DNS Local hace el trabajo sucio. Va preguntando a los servidores jerárquicos, y estos, en lugar de buscar la respuesta por él, le dicen: *"Yo no lo sé, pero pregúntale a esta otra IP"*. (Pasos del 3 al 6).

**Flashcards Bloque 2:**

>[!FAQ]- ¿Qué es el "Resolver" en el contexto de DNS?
>Es el **proceso local** (del Sistema Operativo) que se encarga de recibir las peticiones de resolución DNS de las aplicaciones (como el navegador).

>[!FAQ]- ¿En qué consiste una consulta recursiva?
>El servidor (normalmente el DNS Local) asume toda la carga de la búsqueda y se encarga de devolver la **respuesta final** al cliente.

>[!FAQ]- ¿En qué consiste una consulta iterativa?
>El servidor consultado no busca la respuesta final, sino que devuelve la IP de **otro servidor al que debes preguntar**.

>[!FAQ]- Resumen del flujo completo de resolución (sin caché)
>1. Cliente pregunta al DNS Local (Recursiva)
>2. DNS Local pregunta al Raíz (Iterativa) y este devuelve el TLD
>3. NDS Local pregunta al TLD y este devuelve el Primario
>4. DNS Local pregunta al Primario y ofrece la IP final.

