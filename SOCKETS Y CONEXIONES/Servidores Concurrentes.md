Pueden manejar múltiples conexiones simultáneamente.

- **Reactivos:** Crean un hilo o un proceso **nuevo cada vez** que reciben una conexión. Tienen el problema de que deben limitar el número máximo de procesos permitidos; de lo contrario, podrían sufrir un ataque de Denegación de Servicio (DoS) por agotamiento de recursos.
- **Pre-creados (Pool):** El servidor arranca creando un "pool" (grupo) fijo de procesos que esperan conexiones.
	- **Pool Fijo:** Sencillo de implementar, pero no se adapta si la carga del sistema sube o baja drásticamente.
	- **Pool Dinámico:** Se crea un número bajo de procesos iniciales y, si se están agotando, se crean más. Se adapta muy bien a la carga, pero es mucho más complejo de programar.