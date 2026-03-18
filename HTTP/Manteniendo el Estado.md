Como HTTP tiene amnesia (sin estado), ¿cómo sabe Amazon que tienes 4 cosas en el carrito o cómo sabe tu banco que ya has puesto tu contraseña? Usando mecanismo externos:

1. [[Cookies]]
2. [[Tokens de Autenticación (JWT)]]

**Flashcards Bloque 3:**

>[!FAQ]- ¿Por qué son necesarios mecanismos externos como Cookies o Tokens?
>Porque el protocolo HTTP **no tiene estado (es stateless)**. El servidor no mantiene información sobre peticiones anteriores de forma nativa.

>[!FAQ]- ¿Cuáles son los 4 componentes del uso de Cookies?
>1. Cabecera en la respuesta del servidor (*set-cookie*)
>2. Cabecera en la siguiente petición (*cookie*)
>3. Archivo almacenado en el navegador del cliente
>4. Base de datos en el backend del sitio web

>[!FAQ]- Diferencia entre Autenticación y Autorización
>- **Autenticación:** Comprobar que un usuario es quien dice ser
>- **Autorización:** Comprobar que el usuario ya autenticado tiene los permisos para realizar cierta acción.

>[!FAQ]- ¿Por qué los JWT rinden mejor que las Cookies tradicionales?
>Porque la cookies exigen que el servidor consulte su Base de Datos en cada petición para validar la sesión. Los tokens JWT son **sin estado** y están **firmados criptográficamente**, por lo que el servidor solo debe comprobar la firma matemáticamente.

>[!FAQ]- ¿Cómo se envía un Token JWT al servidor?
>Se envía dentro de la petición HTTP utilizando la cabecera: *Authorization: Bearer {Token}*.
