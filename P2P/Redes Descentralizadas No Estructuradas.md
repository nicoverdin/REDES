Para evitar que las autoridades cerraran un servidor central, nacieron las redes **100% descentralizadas**.

Dentro de estas, las **No Estructuradas** (como Gnutella o Bitcoin) se auto-organizan creando conexiones aleatorias entre los nodos.

- **Ventajas:** Son extremadamente robustas frente a caídas de nodos y muy fáciles de construir porque no imponen ningún protocolo de orden.
- **Desventajas:** La búsqueda de información es ineficiente. Como no hay estructura, si buscas un archivo, tienes que hacer **Flooding (inundamiento)**.

[[Gnutella]]

**Flashcards Bloque 3:**

>[!FAQ]- ¿Qué caracteriza a las redes P2P No Estructuradas?
>No imponen una topología específica; los nodos se auto-organizan estableciendo conexiones aleatorias entre ellos.

>[!FAQ]- Ventaja principal de las redes No Estructuradas
>Son fáciles de construir y **extremadamente robustas**, ya que todos los nodos tienen el mismo papel y no hay puntos de fallo.

>[!FAQ]- Inconveniente principal: ¿Qué es el "Flooding" (inundación)?
>Es el mecanismo de búsqueda donde la consulta se propaga a **todos los vecinos**, generando un **elevado tráfico** de señalización y limitando el rendimiento.

>[!FAQ]- En Gnutella, ¿qué mensajes se intercambian para localizar un archivo?
>El nodo envía un *QUERY* a sus vecinos (que se reenvía en cadena). Quien tiene el archivo responde con un *QUERY_HIT* (que contiene su IP y puerto) haciendo el camino inverso.

>[!FAQ]- Tras recibir un *QUERY_HIT* en Gnutella, ¿cómo se descarga el archivo?
>El nodo inicial establece conexión TCP directa con el destino y le encía un *HTTP GET* estándar.
