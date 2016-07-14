## Intodución a los juegos 2D

La camara la vas a poner en **(0,0,-100) **. Al crear la mesa en la posicion vas a usar la posición **(0,0,5)** a mayor **z** estarás más al fondo.
La carta primer que será la de la luna la pondrás a **(-3,1,0)**
y la carta de atrás la pondrás a **(0,0,-0.1)**. Vas a volver a la carta de atras un hijo de la luna, a  la carta hijo de la luna le vas a enlazar un nuevo script llamado **CartaMemorama**. A la carta **luna** tambien le vas a agregar en el  con el boton **add component** un  **Box collider** lo vas a seleccionar de la **Physics 2D**. Tambien a la carta **luna de debes de agregar en su slot de **Carta abajo** la **carta abajo** y en el slot de **Controller** el **GameObject** tal como esta en la ventana **Hierarchy**

Después vas a generar un **GameObject* vacío y le vas a enlazar un nuevo  script llamalo **ControladorEscena**.

El coódigo completo de CartaMemorama es
```
public class CartaMemorama : MonoBehaviour {
    [SerializeField]
    private GameObject cartaAbajo;
    [SerializeField]
    private ControladorEscena controller;

   
    public int id;
    public int Myid
    {
        get { return id; }
    }

    public void SetTarjeta(int id, Sprite imagen)
    {
        this.id = id;
        GetComponent<SpriteRenderer>().sprite = imagen;
    }
    // Use this for initialization
    void Start () {
	
	}
	public void OnMouseDown()
    {
        Debug.Log("mousito oprimido");
        if (cartaAbajo.activeSelf && controller.puedeRevelar)
        {
            cartaAbajo.SetActive(false);
            controller.CartaRevelada(this);
        }
    }

    //nuevo metodo
    public void Desrevelar()
    {
        cartaAbajo.SetActive(true);
    }

	// Update is called once per frame
	void Update () {
	
	}
}

```

El codigo completo de la clase **ControladorEscena** Es
```
public class ControladorEscena : MonoBehaviour {
 
    [SerializeField]
    private CartaMemorama cartaOriginal;
    [SerializeField]
    private Sprite[] imagenes;
    public const int filas = 2;
    public const int columnas = 4;
    public float offsetX = 2.0f;
    public float offsetY = 2.5f;

    //clases nuevas
    private CartaMemorama primeraRevelada;
    private CartaMemorama segundaRevelada;

    //Texto puntaje
    [SerializeField]
    private TextMesh etiquetaPuntaje;
    
    //Nuevas pvariables
    private int score = 0;

    public bool puedeRevelar
    {
        get { return this.segundaRevelada == null; }
    }

    public void CartaRevelada(CartaMemorama carta)
    {
        if (primeraRevelada == null)
        {
            primeraRevelada = carta;
        }else
        {
            segundaRevelada = carta;
            StartCoroutine(ChecarCoincidencia());
        }
    }

    private IEnumerator ChecarCoincidencia()
    {
        if (primeraRevelada.id == segundaRevelada.id)
        {
            score++;
            Debug.Log("Score:" + score);
            etiquetaPuntaje.text = "Puntaje: " + score;
        }else
        {
            yield return new WaitForSeconds(.5f);
            primeraRevelada.Desrevelar();
            segundaRevelada.Desrevelar();
        }
        primeraRevelada = null;
        segundaRevelada = null;
    }


  
	// Use this for initialization
	void Start () {
        Vector3 iniciarPos = cartaOriginal.transform.position;
        //los siguientes dos nuevos renglones
        int[] numeros = { 0,0,1,1,2,2,3,3};
        numeros = AcomodarArreglo(numeros);

        for(int i = 0; i < columnas; i++)
        {
            for(int j = 0; j < filas; j++)
            {
                CartaMemorama carta;
                if (i == 0 && j == 0)
                {
                    carta = cartaOriginal;
                }else
                {
                    carta = Instantiate(cartaOriginal) as CartaMemorama;
                }
                //Los siguientes dos nuevos renglones antes de SetTarjeta
                int indice = j * columnas + i;
                int id = numeros[indice];

             cartaOriginal.SetTarjeta(id, imagenes[id]);
                float posX = (offsetX * i) + iniciarPos.x;
                float posY = -(offsetY * j) + iniciarPos.y;
                carta.transform.position = new Vector3(posX, posY, iniciarPos.z);
            }
        }
     
	}
	
	// Update is called once per frame
	void Update () {
	
	}
    //Nuevo metodo
    private int[] AcomodarArreglo(int[] numeros)
    {
        int[] nuevoArreglo=numeros.Clone() as int[];
        for(int i = 0; i < nuevoArreglo.Length; i++)
        {
            int tmp = nuevoArreglo[i];
            int r= Random.Range(i, nuevoArreglo.Length);
            nuevoArreglo[i] = nuevoArreglo[r];
            nuevoArreglo[r] = tmp;
        }
        return nuevoArreglo;
    }

    public void Restart()
    {
        Application.LoadLevel("escena1");
    }
}


```

Asegurate que en el slot de carta abajo perteneciente a la luna este la **carta atras** la arrastras alli.
Asegurate que en eñ slot de  carta original del GameObject esté el objeto **luna**, a también asegurate de que en la variable **numero de cartas** este 4 , y alli arrastras de los **assets** las cuatro cartas que tienes.

## Acomodar en pares

Ahora acomodaremos en pares las cartas para que no se clonen a lo loco


##Agregar texto al juego para el puntaje
Ahora vamos a agregar texto al juego para saber cuantas cartas han tenido su apreja correcta
Ir Create un **GameObject** y luego **Create Empty** y ponerle de nombre **ObjectoTexto**, Depues en **Add Component** agregamos **Mesh** y de alli **Text Mesh** ponermlo en **(-4.75,3.65,-10)**. En la parte correspondiente a texto ponle el texto **Puntaje** con tamaño 80, que es muy grande y tipo de letra **Arial**
Ahora vas a agregar el siguiente código:

## Agregar el boton re reiniciar
Coloca en la escena el boton en la posicion **(4.5,3.25,-10)**  agregar una componente de **Physics 2D** que sea **Box Collider**. Despues de ello enlazar este boton a un Script que le llamaras **UIBoton**

Deberas agregar el siguiente codigo del boton
```
public class UIBoton : MonoBehaviour {
    [SerializeField]
    private GameObject objetoDestino;
    [SerializeField]
    private string mensajeDestino;
    public Color colorcito = Color.cyan;
	// Use this for initialization
    public void OnMouseOver()
    {
        SpriteRenderer sprite = GetComponent<SpriteRenderer>();
        if (sprite != null)
        {
            sprite.color = colorcito;
        }
    }
    public void OnMouseExit()
    {
        SpriteRenderer sprite = GetComponent<SpriteRenderer>();
        if (sprite != null)
        {
            sprite.color = Color.white;
        }
    }
    public void OnMouseDown()
    {
        transform.localScale = new Vector3(1.1f, 1.1f, 1.1f);
    }
    public void OnMouseUp()
    {
        if (objetoDestino)
        {
            transform.localScale = Vector3.one;
            if (objetoDestino != null)
            {
                objetoDestino.SendMessage(mensajeDestino);
            }
        }
    }
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}
}

```
Al final  en los campos de serialización no olvides agregar en el slot de el objeto destino el **GameObject** que creamos vacio y que corresponde al **ControladorEscena**, y en el slot de **Mensaje destino** deberas poner el nombre **Restart**
Listo!!!!.