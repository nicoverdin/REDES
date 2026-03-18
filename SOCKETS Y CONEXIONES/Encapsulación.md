Cuando un mensaje viaja desde el Emisor al Receptor, atraviesa varias capas. Cada capa añade su propia cabecera de control:

- Aplicación (crea el **mensaje**).
- Transporte (crea el **segmento**).
- Red (crea el **datagrama**).
- Enlace (Crea la **trama**).

Los dispositivos intermedios de la red (routers y switches) desencapsulan las capas inferiores (físico, enlace, red) para saber dónde enviar los datos, pero no procesan la capa de aplicación.