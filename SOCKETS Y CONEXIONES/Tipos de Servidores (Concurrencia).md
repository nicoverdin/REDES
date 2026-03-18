Un servidor real debe de manejar miles de peticiones. ¿Cómo se organiza el código para lograrlo?

- [[Servidores Iterativos]]
- [[Servidores Concurrentes]]

**Flashcards Bloque 4:**

>[!FAQ]- ¿Qué es un Servidor Iterativo?
>Es un servidor mono-hilo o mono-proceso que **solo puede atender a un proceso a la vez**.

>[!FAQ]- ¿Qué es un Servidor Concurrente "Reactivo"?
>Es aquel que **crea un proceso o hilo nuevo** cada vez que recibe una conexión.

>[!FAQ]- ¿Cuál es el mayor riesgo de un Servidor Iterativo?
>Si no se limita el número máximo de procesos a crear, puede sufrir un ataque de **Denegación de Servicio (DoS)** por agotamiento de recursos.

>[!FAQ]- ¿Qué es un Servidor Concurrente con "Pool" (Pre-creados)?
>Es un servidor que dispone de un **grupo (pool) de procesos previamente creados** y listos para atender conexiones.

>[!FAQ]- Ventaja e Inconveniente del Pool FIJO de procesos
>- **Ventaja:** Es sencillo de implementar.
>- **Inconveniente:** No se adapta a la carga del sistema.

>[!FAQ]- Ventaja e Inconveniente del Poor DINÁMICO de procesos
>- **Ventaja:** Se adapta a la carga creando más procesos si los libres se están agotando.
>- **Inconveniente:** Es mucho más complejo de implementar.
