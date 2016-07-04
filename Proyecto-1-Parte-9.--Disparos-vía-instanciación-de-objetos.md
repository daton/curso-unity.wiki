## Disparos vía instanciación de objetos

Ya hemos hecho que los enemigos se muevan y se clonen al matar uno de ellos, ahora lo que vamos a hacer es que ellos nos  disparen a matar!.

### Creando el prefab del proyectil a dispararse

Como ya hemos visto los prefabs son objetos que una vez que se originan y se eliminan, se vuelven a crear, un proyectil debe entonces tener esta misma característica. Para ello vamos a usar la técnica de detección de colisiones, la cual es la misma que hace que el player no pueda penetrar a través de las paredes.
Primero vamos a crear un objeto 3D que se llame Bala del menú nos vamos a GameObject->3D Object-> Sphere y le damos de nomrbe **Bala** , despues vamos a crear un nuevo script, que también le vamos a poner de nombre **Bala**, añadir dicho script al objeto **Bala**.
Ahora vamos a crear un nuevo material le vamos a poner de nombre **Flama**, en su propiedad **Albedo** asignale un color naranja, para darle un toque mas de disparo  vamos a modificar su valor de. Ahora vamos a  convertir el Objeto **Bala** en un prefab, como lo hicimos con el cubito que se ve ahora azul, para ello arrastramos de la jerarquía hacia los assets del proyecto dicho objeto **Bala**. Una vez hecho esto debes verificar que se pogna azulito dentro de la jerarquia.Asigna al prefab el material que acabamos de diseñar, arrastrandolo y soltando dicho material sobre el prefab de la bala.

El siguiente paso es escribir el código del script **Bala**

### Codigo del disparo

El primer paso es crear un nuevo script darle de nombre **PlayerCaracter**, despues enlaza este scprit a tu **Player**.
Despues abre el script **AIMovimiento** y modificalo agregandole el siguiente codigo al método Update() .

```
 [SerializeField]
    private GameObject balaPrefab;
    private GameObject bala;

if (vivo)
        {
            transform.Translate(0, 0, velocidad * Time.deltaTime);

            Ray rayo = new Ray(transform.position, transform.forward);
            RaycastHit hit;


            if (Physics.SphereCast(rayo, 0.75f, out hit))
            {
                //Nuevo código. Ponemos inmediatamente este despues del if
                GameObject golpearObjecto = hit.transform.gameObject;
                if (golpearObjecto.GetComponent<PlayerCaracter>())
                {
                    if (bala == null)
                    {
                        bala = Instantiate(balaPrefab) as GameObject;
                        bala.transform.position =
                            transform.TransformPoint(Vector3.forward * 1.5f);
                        bala.transform.rotation = transform.rotation;
                    }
                }//El siguiente if es el que ya teniamos desde el codigo anterior solo ponlo adentro del if
                else if (hit.distance < rangoObstaculo)
                {
                    float angulo = Random.Range(-110, 110);
                    transform.Rotate(0, angulo, 0);
                }
            }
        }
```

Ya que hemos hecho esto vamos a seleccionar nuestro **Cubito**, el cual es nuestro enemigo, si lo seleccionamos vamos a ver en sus propiedades que ya esta habilitado el slot de la **Bala Prefab**, la cual hemos declarado en el script anterior.
Una vez seleccionado vas a irte a la Bala prefab en tus assets y vas a arrastra dicho prefab en el slot anterior.
Ahora corre tu programa, trata de correr y verás que no hace nada!! la bala esta alli sentada toda amarilla pero no hace nda, eso es porque no hemos escrito ningun script para ello, a coninuacion edita el scipt de **Bala** y agrega el siguiente código.
```
public class Bala : MonoBehaviour {
    public float velocidad = 10.0f;
    public int dano = 1;
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
        transform.Translate(0, 0, velocidad * Time.deltaTime);
	}
    void OnTriggerEnter(Collider otro)
    {
        PlayerCaracter player = otro.GetComponent<PlayerCaracter>();
        if (player != null)
        {
            Debug.Log("Jugador matadooo!!");
        }
        Destroy(this.gameObject);
    }
}
```

Una vez escrito el código anterior es importante que el objeto prefab **Bala** tenga activada su propiedad **Is Trigger** en la opción del **Sphere Collider**.
Tambien es necesario que la **Bala** tenga la propiedad **RigidBody** para que le asignemos física como la gravedad y deteccion de colisiones, en este caso quitaremos la gravedad, para ello en las propiedades del prefab vas a agregar una componente con el boton **AddComponent** alli seleccionamos **Physics-->RigidBody** y de alli quitas la seleccion de la gravedad.

El último paso es llebar el script del **PlayerCaracter** para que éste quede dañado con el disparo, vas a agregar en el el siguiente código.

```
public class PlayerCaracter : MonoBehaviour {
    private int salud;
	// Use this for initialization
	void Start () {
        salud = 5;
	}
    public void Danar(int dano)
    {
        salud -= dano;
        Debug.Log("Salud:" + salud);
    }
	
	// Update is called once per frame
	void Update () {
	
	}
}
```
Ya para terminar sustituye el mensaje de debu del script **Bala** por la siguiente:

```
 // Debug.Log("Jugador matadooo!!");
            player.Danar(dano);
```