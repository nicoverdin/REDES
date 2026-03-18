**¿Cómo nace un nuevo dominio?**

1. Lo compras en un "registrador DNS".
2. El registrador crea un registro NS y un registro A en los servidores TLD apuntando a la IP de tu servidor DNS.
3. En tu servidor, configuras los registros A para tu web (www) y MX para tu correo.

**Seguridad en el DNS:**
El protocolo original es muy antiguo y no tenía seguridad (se envía en texto plano).

- **DDoS (Denegación de Servicio):** Intentos de tumbar los Servidores Raíz inundándolos de tráfico. Afortunadamente, las cachés locales mitigan ese ataque casi por completo.
- **DNS Spoofing (Suplantación / Caché Poisoning):** Un ataque gravísimo. El atacante intercepta tu petición DNS y, si es más rápido que el servidor real y adivina el ID de transacción, te envía una respuesta falsa. Te hace creer que la IP de tu banco es la IP de su servidor malicioso para robarte las claves.
	- **Contramedida: DNSSEC**, un estándar que añade firmas criptográficas a los registros DNS para garantizar que la respuesta es auténtica.

**Flashcards Bloque 4:**

>[!FAQ]- ¿Cuáles son los pasos iniciales para crear un nuevo dominio?
>Registrar en nombre en el registrador DNS, el cual se encarga de crear los registros **A y NS en el servidor TLD** correspondiente.

>[!FAQ]- ¿Cómo mitiga la red los ataques DDoS dirigidos a los Servidores Raíz?
>Los servidores locales **cachean las IPs de los TLDs**, evitando así tener que enviar consultas continuamente a los servidores raíz.

>[!FAQ]- ¿En qué consiste un ataque de suplantación DNS (DNS Spoofing)?
>El atacante intercepta las peticiones (que no están protegidas) y devuelve **respuestas incorrectas** para redirigir el tráfico de la víctima a un servidor controlado por él.

>[!FAQ]- ¿Qué 3 cosas debe lograr el atacante para que el DNS Spoofing tenga éxito?
>1. Ser **más rápido** en su respuesta que el servidor real
>2. **Adivinar el ID** de transacción original
>3. La petición **no debe estar ya cacheada** por el DNS local.

>[!FAQ]- ¿Cuál es la principal contramedida contra el DNS Spoofing?
>El uso de DNSSEC, que proporciona servicios de autenticación mediante criptografía.
