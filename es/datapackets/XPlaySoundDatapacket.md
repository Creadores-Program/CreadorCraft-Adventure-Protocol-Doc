# PlaySound Datapacket
Este datapacket lo envía el servidor, este reproduce un audio de assets por ID.

Las posiciones se multiplican por 100 ejemplo:
```java
short x = 12.60 * 100; //1260
```

| **Packet ID** | **Nombre** | **Tipo** | **Ejemplo** | **Notas** |
| :--- | :--- | :--- | :--- | :--- |
|  | ID | unsigned short | 50 | ID de recurso tipo audio |
| 0x20 | 3Dsound | boolean | true | si el sonido provino de un bloque o entidad del mundo y reproducir en 3D (los siguientes datos se envian solamente si este es falso)  |
|  | Xpos | unsigned short | 4300 (43) | Posición X del sonido en el mundo |
|  | Ypos | unsigned short | 4300 (43) | Posición Y del sonido en el mundo |
