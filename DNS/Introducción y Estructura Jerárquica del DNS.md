El problema base es simple: las máquinas usan Direcciones IP para comunicarse, pero los humanos usamos nombres. Necesitamos un traductor.

**¿Por qué no usar un único servidor centralizado para todo Internet?**
Porque no escalaría. Sería un punto único de fallo (si se cae, se cae Internet), y el volumen de tráfico sería inmanejable.

La solución fue crear **DNS (Domain Name System)**, una base de datos **distribuida** y **jerárquica**.
Utiliza el puerto **53 UDP** para consultas de clientes y el **53 TCP** para transferencias entre servidores.

[[La Jerarquía DNS]]

**Flashcards Bloque 1:**

>[!FAQ]- ¿Qué es DNS y qué puertos utiliza?
>Domain Name System. Es una base de datos distribuida y jerárquica. Utiliza el puerto **53 UDP** (cliente-servidor) y **53 TCP** (servidor-servidor).

>[!FAQ]- ¿Por qué DNS NO es un sistema centralizado?
>Porque no escalaría: supondría un **punto único de fallo** (crítico para Internet) y el volumen de tráfico sería inmanejable.

>[!FAQ]- Nombra 3 servicios básicos que ofrece el DNS
>1. Traducción nombre a IP
>2. Host aliasing (múltiples nombres para un mismo host)
>3. Distribución de carga (varias IPs corresponden al mismo nombre)

>[!FAQ]- ¿Cuál es la función de los Servidores Raíz (Root Servers)?
>Son el último recurso cuando no se conoce otro servidor. Almacenan las IPs de los servidores TLD. Hay **13 servidores lógicos** a nivel mundial gestionados por la ICANN.

>[!FAQ]- ¿Qué son los Servidores TLD y qué almacenan?
>**Top Level Domains**. Almacenan las IPs de los **servidores primarios** de todos los subdominios de su zona.

>[!FAQ]- ¿Qué son los Servidores Primarios (Authoritative)?
>Son los servidores finales de un dominio. Almacenan las IPs reales de los hosts de su dominio.
