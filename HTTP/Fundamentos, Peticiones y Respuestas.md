HTTP fue diseñado por Tim Berners-Lee en 1989. Es un protocolo de nivel de aplicación basado en texto que sigue un esquema **Cliente-Servidor**.

La regla de oro de HTTP es que **NO tiene memoria (es "Stateless")**. El servidor web atiende a una petición, entrega el archivo y se olvida de ti instantáneamente. No sabe si le pediste algo hace 5 segundos o si es tu primera vez.

1. [[Formato de la Petición (Request)]]
2. [[Métodos (Verbos) más importantes]]
3. [[Códigos de Respuesta]]

**Flashcards Bloque 1:**

>[!FAQ]- ¿Por qué se dice que HTTP es "sin estado" (stateless)?
>Porque el servidor Web **no mantiene información** sobre peticiones anteriores ni sabe a quién pertenece cada una.

>[!FAQ]- ¿Cuáles son las partes estructurales de una Petición HTTP?
>1. Línea de petición (método, URL, versión)
>2. Cabeceras
>3. Línea en blanco
>4. Cuerpo

>[!FAQ]- Diferencias clave entre GET y POST
>**GET** obtiene un recurso y puede enviar datos codificando los parámetros en la propia URL (menos seguro).
>**POST** envía datos codificados de forma oculta en el cuerpo del mensaje.

>[!FAQ]- ¿Qué hace el método HEAD?
>Obtiene **solo las cabeceras** de un recurso, sin descargar el cuerpo.

>[!FAQ]- ¿Qué indican las familias de códigos 2xx, 3xx, 4xx y 5xx?
>**2xx:** Éxito
>**3xx**: Redirección
>**4xx:** Error del cliente
>**5xx:** Error del servidor

>[!FAQ]- Códigos a memorizar: 200, 301, 400, 404, 500
>200: OK
>301: Moved permanently
>400: Bad request
>404: Not found
>500: Internal Server Error
