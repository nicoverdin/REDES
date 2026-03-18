La base de datos DNS no guarda solo IPs, guarda diferentes **Tipos de Registros**:

- **Tipo A (Address):** La traducción simple. Conecta un nombre de dominio directamente con una dirección IPv4.
- **Tipo NS (Name Server):** Indica cuál es el servidor primario (autoritativo) responsable de un dominio concreto.
- **Tipo CNAME (Canonical Name):** Funciona como un "alias". Permite que varios nombres apunten a un mismo nombre principal.
- **Tipo MX (Mail Exchange):** Fundamental para el correo electrónico. Indica a qué servidor hay que enviarle los emails dirigidos a ese dominio.

**La importancia de la Caché:**
Hacer todo el proceso jerárquico cada vez sería lentísimo. Por eso, el DNS usa cachés a todos los niveles (Navegador, SO, DNS Local).

- Si la caché está "caliente", te saltas los servidores Raíz y TLD.
- **El TTL (Time To Live):** Es vital que las entradas de la caché **caduquen**. Si un servidor cambia de IP y la caché fuera permanente, el mundo entero seguiría leyendo la IP antigua. Un TTL típico es de 48 horas.

**Flashcards Bloque 3:**

>[!FAQ]- ¿Para qué sirve el registro DNS de Tipo A (Address)?
>Se utiliza para una resolución simple: traduce un nombre de dominio a una **dirección IP**.

>[!FAQ]- ¿Qué indica un registro de Tipo NS (Name Server)?
>Sirve para obtener el **servidor primario** (autoritativo) correspondiente a un dominio.

>[!FAQ]- ¿Para qué se usa un registro de Tipo CNAME?
>Sirve para crear **"alias"** (punteros) diferentes para un mismo dominio principal.

>[!FAQ]- ¿Qué función tiene el registro de Tipo MX?
>Permite obtener el **servicio de correo** asociado a un dominio.

>[!FAQ]- ¿Por qué las entradas de la cache DNS DEBEN caducar (tener un TTL)?
>Porque si no caducasen y una máquina cambiara su IP, los DNS proporcionarían **siempre respuestas incorrectas**. Un TTL típico es de 48 horas.

>[!FAQ]- ¿A qué niveles se cachean las traducciones DNS?
>Se cachean a varios niveles para reducir los tiempos de respuesta: en el **Navegador**, en el **Resolver (SO)** y en el **DNS local**.
