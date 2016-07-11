## Intodución a los juegos 2D

Al crear la mesa en la posicion vas a usar la posición **(0,0,5)** a mayor **z** estarás más al fondo.
La carta primer que será la de la luna la pondrás a **(-3,1,0)**
y la carta de atrás la pondrás a **(0,0,-0.1)**. Vas a volver a la carta de atras un hijo de la luna, a  la carta hijo de la luna le vas a enlazar un nuevo script llamado **CartaMemorama**.

Después vas a generar un **GameObject* vacío y le vas a enlazar un nuevo  script llamalo **ControladorEscena**.

El coódigo completo de CartaMemorama es
```
public class CartaMemorama : MonoBehaviour {
    [SerializeField]
    private GameObject cartaAbajo;
    [SerializeField]
    private ControladorEscena controller;

   
    private int id;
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
        if (cartaAbajo.activeSelf)
        {
            cartaAbajo.SetActive(false);
        }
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

  
	// Use this for initialization
	void Start () {
        Vector3 iniciarPos = cartaOriginal.transform.position;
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
             int id = Random.Range(0, imagenes.Length);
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
}

```

Asegurate que en el slot de carta abajo perteneciente a la luna este la **carta atras** la arrastras alli.
Asegurate que en eñ slot de  carta original del GameObject esté el objeto **luna**, a también asegurate de que en la variable **numero de cartas** este 4 , y alli arrastras de los **assets** las cuatro cartas que tienes.

## Acomodar en pares

Ahora acomodaremos en pares las cartas para que no se clonen a lo loco
