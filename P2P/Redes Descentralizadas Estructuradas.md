Para solucionar el desastre de rendimiento del "flooding", nacieron las redes **Estructuradas**, basadas en **DHT (Distributed Hash Tables)**. Aquí, todo está organizado matemáticamente.

**Conceptos de DHT:**
Se usa una función Hash para asignar un identificador numérico tanto a los nodos (*node_id* basado en su IP) como a los archivos (*key_id* basado en el nombre del archivo).

[[El Protocolo Chord]]

**Flashcards Bloque 4:**

>[!FAQ]- ¿Qué es una DHT (Distributed Hash Table)?
>Es un mecanismo que organiza a los nodos y a los contenidos en un espacio lógico asignándoles un identificador mediante una **función hash**.

>[!FAQ]- En el protocolo Chord, ¿cómo se distribuyen lógicamente los nodos?
>Se distribuyen formando un **anillo** ordenado de menor a mayor en función de su *node_id*.

>[!FAQ]- Regla de oro de Chord: ¿En qué nodo se almacena la información con clave K?
>Se almacena en el **sucesor** de K: el primer nodo cuyo *node_id* sea **igual o inmediatamente mayor** a la clave K.

>[!FAQ]- ¿Qué son los "Fingers" en el protocolo Chord y para qué sirven?
>Son una tabla de **atajos exponenciales** (saltos cada vez más grandes en el anillo) que tiene cada nodo. Sirven para buscar información rápidamente sin tener que preguntar nodo por nodo.

>[!FAQ]- ¿Cuál es la función del proceso *stabilize()* en Chord?
>Es un protocolo en segundo plano que **actualiza los punteros** (predecesor y sucesor) y la tabla de Fingers cuando nuevos nodos entran o salen del anillo.
