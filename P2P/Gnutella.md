**¿Cómo funciona Gnutella?**

1. Envías un mensaje *QUERY* (búsqueda) a tus vecinos directos.
2. Ellos se lo reenvían a los suyos, y así sucesivamente (inundando la red y gastando mucha CPU y ancho de banda).
3. Si alguien tiene el archivo, responde con un *QUERY_HIT* que deshace el camino exacto del mensaje original hasta llegar a ti, dándote su IP.
4. Te conectas a esa IP mediante un *HTTP GET* estándar y descargas el archivo.