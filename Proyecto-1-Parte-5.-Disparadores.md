## Escribir código para habilitar al FPS que dispare
En esta parte de proyecto vamos a disparar por medio de una técnica de *raycasting*. El rayo es una línea imaginaria que sale de un punto y se extiende hacia afuera en una dirección expecífica.
El raycasting es cuando generamos un rayo y determinamos, qué será interceptado por dicho rayo y dónde va a pegar ese disparo. Esto es generar la apariencia de un disparo. Los disparo se genererán siempre usando como referencia *la main camera*.
En unity para generar un disparo vamos a utilizar un método que se llama *ScreenPointToRay()*. Una vez que tenemos un rayo generado por un disparo, éste pasa por el método Physics.RayCast() para ejecutar el raycasting.

Para hacer esto vamos a generar un nuevo script de C# llamado *Disparador*.

Primero vamos a generar el código que va a generar el disparo con los métodos anteriores, el código es el siguiente

```c#
public class Disparador : MonoBehaviour {
    private Camera camara;
	// Use this for initialization
	void Start () {
        camara = GetComponent<Camera>();
	}
	
	// Update is called once per frame
	void Update () {
        if (Input.GetMouseButtonDown(0))
        {
            Vector3 punto = new Vector3(camara.pixelWidth / 2, camara.pixelHeight / 2, 0);
            Ray rayo = camara.ScreenPointToRay(punto);
            RaycastHit hit;
            if(Physics.Raycast(rayo, out hit))
            {
                Debug.Log("Golpeo en " + hit.point);
            }
        }
	}
}

```