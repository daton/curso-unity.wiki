## Creación de prefabs

Un prefab es considerado como el concepto de *clase*, que tienen JAVA, y con ella podemos crear instancias u objetos que podemos añadir a una o más escenas, su funcion principal es la reutilización de componentes, por ejemplo de enemigos, si los matas, se puedan generar más.

Si ya tenemos nuestro primer cubito este puede ser un prime *prefab*, para ello debemos de arrastrar el cubito al área de assets

## Creando un controlador
Crear un nuevo GameObject vacio llamarlo Controlador, este obejto no aparecera en los assets ponerlo en la posicion (0,0,0)
Deespues vamos a crear un script llamado  ControladorDeEscena, meter el siguiente código y añadir dicho script al Controlador
El codigo queda asi

```
public class ControladorDeEscena : MonoBehaviour {
    [SerializeField]
    private GameObject enemigoPrefab;
    private GameObject enemigo;
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
        if (enemigo == null)
        {
            enemigo = Instantiate(enemigoPrefab) as GameObject;
            enemigo.transform.position = new Vector3(0, 1, 0);
            float angulo = Random.Range(0, 360);
            enemigo.transform.Rotate(0, angulo, 0);
        }
	}
}

```

Despues vamos a arrastrar el cubito al objeto vacio que llamamos Controlador en el sector de prefab que ya debe de reconocerse y listo!!


