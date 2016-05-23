## Creación de la iluminación
Del menu del ObjectGame seleccionamos  Light y de allí seleccionamos **Point Light**, ajustamos sus valores de posición, de nombre y de intensidad, puedes tambien seleccionar la propiedad de Buunce Intencity, no hacer caso si dice que no esta permitida. Agregar 5 luces estrategicamente. NO OLVIDE GUARDAR SU ESCENA ANTES DE ACTIVAR LA VISTA DE GAME

## Agregamos un material
En el menu de **assets** seleccionas **create** y de alli escoges material y lo agregas a un objeto de tu escenario, le asignamos un color con la propiedad **albedo** ,despues lo arrastramos y lo soltamos sobre un objeto en el escenario, en este caso al piso.

## Genramos al Player
Agregamos un nuevo objeto de la opcion GameObject. De alli seleccionamos 3D y de alli  la opcion  **capsule** ,eliminamos la opcion **Mesh Render** de menu del engrane de propiedades de esa opción.
Ahora vamos a oprimir la opcion de componente que aparece abajo en el boton **Add Component** y de alli seleccionamos **Phisics** y despues **Character Controller**.
 Deespues de esto vamos  asociar la capara principal sobre este player, arrastrando esta ultima sobre el objeto en el menu de **Hierarchy**


## Introducimos el codigo de animación del player

Iniciaremos a un nivel muy basico la programación del movimiento, para ellos creamos un nuevo script. Del menu de **Assets** creamos un nuevo script y de alli nos vamos a **C# script**, lo asociamos a nuestro player e inrtoducmos el siguiente codigo:

<pre>
<code>
public class AnimacionBasica : MonoBehaviour {
    public float giro = 1.0f;
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
        transform.Rotate(0, giro, 0);

	}
</code>
</pre>





