## Disparos vía instanciación de objetos

Ya hemos hecho que los enemigos se muevan y se clonen al matar uno de ellos, ahora lo que vamos a hacer es que ellos nos  disparen a matar!.

### Creando el prefab del proyectil a dispararse

Como ya hemos visto los prefabs son objetos que una vez que se originan y se eliminan, se vuelven a crear, un proyectil debe entonces tener esta misma característica. Para ello vamos a usar la técnica de detección de colisiones, la cual es la misma que hace que el player no pueda penetrar a través de las paredes.
Primero vamos a crear un objeto 3D que se llame Bala del menú nos vamos a GameObject->3D Object-> Sphere y le damos de nomrbe **Bala** , despues vamos a crear un nuevo script, que también le vamos a poner de nombre **Bala**, añadir dicho script al objeto **Bala**.
Ahora vamos a crear un nuevo material le vamos a poner de nombre **Flama**, en su propiedad **Albedo** asignale un color naranja, para darle un toque mas de disparo  vamos a modificar su valor de. Ahora vamos a  convertir el Objeto **Bala** en un prefab, como lo hicimos con el cubito que se ve ahora azul, para ello arrastramos de la jerarquía hacia los assets del proyecto dicho objeto **Bala**. Una vez hecho esto debes verificar que se pogna azulito dentro de la jerarquia.
El siguiente paso es escribir el código del script **Bala**

### Codigo del disparo

El primer paso es crear un nuevo script darle de nombre **Player-Caracter**, despues enlaza este scprit a tu **Player**