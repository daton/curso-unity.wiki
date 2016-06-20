## Introducción a la AI

Vamos a introducir código que nos permita que los bloquesitos que estaban estáticos comiencen a moverse
Primero vamos a crear un nuevo script en *C#* y lo llamaremos *AIMovimiento*, vamos a añadirlo a uno de los blancos qeue teníamos y que tenia el código de *BlancoReactivo*.

Con este código vamos a usar la misma tecnica del rayCasting, pero en esta cao, el rYaty es generado desde el Blanco reactivo, vamos a generar una esfera de acción de tal manera que "sienta" las paredes mucho antes de que choque ya sea con una pared o con  el Player. El codigo del *AIMovimiento* queda como sigue.

```
 public float velocidad = 6.0f;
    public float rangoObstaculo = 5.0f;
	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
        transform.Translate(0, 0, velocidad * Time.deltaTime);
        Ray rayo = new Ray(transform.position, transform.forward);
        RaycastHit hit;
        if(Physics.SphereCast(rayo,0.75f,out hit))
        {
            if (hit.distance < rangoObstaculo)
            {
                float angulo = Random.Range(-110, 110);
                transform.Rotate(0, angulo, 0);
            }
        }
	}

```

Un defecto de nuestro codigo hasta ahorita es que cuando le disparamos a neustro enemigo vagabundeando, este sigue moviendose, esto es por el método Translate que lo obliga a seguirse trasladando o moviendo, en el siguiente código vamos a corregir eso. Para ello vamos a usar una técnica en diseño de juego que se llama FST, que por sus siglas en inglés es *Finite State Machine*.  En donde a un objeto se le aplica distinto código basandose en su estado.


El código complete de *AIMovimiento* queda como sigue
```
public class AIMovimiento : MonoBehaviour {
    public float velocidad = 6.0f;
    public float rangoObstaculo = 5.0f;

    private bool vivo;
	// Use this for initialization
	void Start () {
        vivo = true;
	}
	
	// Update is called once per frame
	void Update () {
        if (vivo)
        {
            transform.Translate(0, 0, velocidad * Time.deltaTime);
        }
        Ray rayo = new Ray(transform.position, transform.forward);
        RaycastHit hit;

     
        if(Physics.SphereCast(rayo,0.75f,out hit))
        {
            if (hit.distance < rangoObstaculo)
            {
                float angulo = Random.Range(-110, 110);
                transform.Rotate(0, angulo, 0);
            }
        }
	}

    public void setVivo(bool vivo)
    {
        this.vivo = vivo;
    }
}

```

Y la modificación al código de la clase *BlancoReactivo* , en la cual solo modificamos el método *ReaccionarAGolpe*,  queda como sigue

```
public void ReaccionarAGolpe()
    {

        AIMovimiento ai = GetComponent<AIMovimiento>();
        if (ai != null)
        {
            ai.setVivo(false);
        }
        StartCoroutine(Muere());
    }
```


## Creacion del cielo
Dar click derecho en tu espacio de assets y crear un nuevo material, dale de nombre Cielito, , de alli en el menu de propiedades de ese nuevo material es te vas a la propeidad Shader y alli le das skybox -Six, para los las seis caras del cubo del cielo.
Despues tienes que arrastrar las seis imagenes que comprenderan todo tu cielo y en cad auna de ellas al seleccionarla vas a cambiar la propiedad de *Repeat* a *Clamp*.
Despues en el material que le pusiste Cielito vas a arrastrar las imagenes correspondientes a los valores de cada imagen que agregaste a tus assets.
Ya para terminar vas a aplicar este nuevo skybox que acabas de crear que se llama Cielito, que se creo a partir de un Material a tu nueva Ventana de luz (Light Window), la cual se obtiene del menu principal -> Window ->Lighting , ya estando alli arrastra el material Cielito en donde esta la propiedad *Skybox*