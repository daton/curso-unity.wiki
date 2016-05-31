# Manejo de eventos de mouse
Objetivo: Hacer que con ayuda del mouse (dedo, en el caso de Android), gire el *player*  para que pueda *ver* alrededor de él.

##Introducción

Recordemos que en la clase anterior agregamos un objeto que será el actor principal. Consesta las siguiente preguntas para ver si quedaron claros los conceptos anteriores, ya que es de suma importancia 
1. Que tipo de objeto es usado para crear un FPS  

* a. Un objeto 3D de tipo Cubo
* b. Un objeto  3D de tipo Player
* c. Un objeto de tipo 3D de tipo cilindro
* d. Un objeto de tipo 3d de tipo capsula

2. La siguiente propiedad se eliminó del objeto anterior porque necesita programarse como una característica físico.

*  a. Capsule Collider
*  b. Camera
*  c. View
*  d. Object

3. Para crear el carácter del ejercicio anterior que opciones de menu se seleccionaron?
R__________________________________________________________________________________________

4. Para poner la camara como vista por el FPS que tuvimos que hacer?
R_____________________________________________________________________________________________


## Desarrollo

Vas a abrir la clase asociada a nuestro *player* y en ella vamos a declarar el siguiente atributo de tipo público
<pre><code>
 public enum RotacionDeEjes
    {
        //Aqui más adelante vamos a seleccionar los demás ejes separados por comas
        MouseX=1,
       

    }
</code></pre>

Después de vamos a definir un atributo público del tipo *enum* anterior, esa variable se invoca con el nombre del enum, seguida de un punto y la variable, el objetivo de hacer esto es doble:
* Que aparezca la variable en unity
* Que además aparezca su nombre y no el valor asignado.

El código queda como sigue

<pre><code>
/*Del enum anterior vamos a seleccionar que aparezca
    por defecto una seleccionada en unity
    */
  public RotacionDeEjes ejes = RotacionDeEjes.MouseX;
</pre></code>

Como tercer paso, vamos a agregar otro atributo público que es la sensitividad horizontal, más adelante agregaremos uno que será la sensitividad vertical, ambos son la velocidad que tendrá tannto en *x* como en *y*

<pre><code>
 //Agregamos la sensitividad horizontal
    public float sensitividadHorizontal = 6.0f;
</code></pre>

A continuación vamos a ir al método Update y en él vamos a especificar una condición indicandole que lleve  a cabo la rotación si es que se seleccionó el eje  *X*, es importante que invoques con ayuda del *enum* el valor correspondiente de la variable *MouseX* 

<pre><code>
 if (ejes == RotacionDeEjes.MouseX)
        {
            transform.Rotate(0, Input.GetAxis("Mouse X") * sensitividadHorizontal, 0);
        }

</code></pre>

Es sumamente importante que respetes mayúsculas de minúsculas, esto es orientación a objetos con el lenguaje  *C#* y  las mayúsculas y minúsculas se consideran distintas.

## Movimiento vertical con límites

Establecer el movimiento vertical del *mouse* es más complicado, ya que debemos limitar los ángulos  superior e inferior de nuestro player, es decir no puede ver a 360 grados como si fuera insecto. 

El primer paso es definir una variable publica que se llame MouseY en nuestro enum y una privada de tipo flotante en nuestra clase para que no pueda ser manipulada desde *unity*, ya que no tiene sentido, esta variable nos va a servir para delimitar el movimiento vertical en el eje *x*, a esta variable le vamos a llamar rotacionX y le daremos un valor inicial de cero. Al mismo tiempo tambien declaramos una sensitividad vertical como lo hicimos anterioremente en el movimiento en *X*. En este caso la ponemos publica para poder manipularla desde unity. Igualmente vamos a delimitar los angulos máximos vertical y horizontal.
<pre><code>
private float rotacionX=0.0f;
public float sensitividadVertical=6.0f;
public float    maximoVertical=45.0f;
public float minimoVertical=-45.0f;
</code></pre>

Posteriormente en le metodo *Update* vamos a introducir una condicion que relacione el mouse en Y. El codigo debe de quedar como sigue
<pre><code>
}else if (ejes == RotacionDeEjes.MouseY)
        {

        }
</code></pre>

Una vez hecho esto vamos a definir nuestro angulo vertical con la variable rotacionX, obvio que dentro de nuestro método Update en la condición del movimiento vertical. Teniendo muy especial cuidado en delimitar el angulo de movimiento, como sigue en el código siguiente:

<pre><code>
 rotacionX = Input.GetAxis("Mouse Y") * sensitividadVertical;
            rotacionX = Mathf.Clamp(rotacionX, minimoVertical, maximoVertical);

            //Declaramos la rotacion en y
            float rotacionY = transform.localEulerAngles.y;
            transform.localEulerAngles = new Vector3(rotacionX, rotacionY, 0);
</code></pre>

Aqui estamos usando la función *Mathf.Clamp*, la cual sirve paa delimitar una variable, en este caso la rotacion  traves del eje *x* dentro de ciertos límites.

Ya para terminar ahora vamos a poner el movimiento combinado en XY para ello ponemos el siguiente codigo despues del *else if*

<pre><code>
else {
_rotationX -= Input.GetAxis("Mouse Y") * sensitivityVert;
_rotationX = Mathf.Clamp(_rotationX, minimumVert, maximumVert);
float delta = Input.GetAxis("Mouse X") * sensitivityHor;
float rotationY = transform.localEulerAngles.y + delta;
transform.localEulerAngles = new Vector3(_rotationX, rotationY, 0);
}
</code></pre>

ES importante introducir el concepto de *RigidBody*, este concepto asegura que nuestro cuerpo se mueva como un todo y no sufr deformaciones cuando lo movemos hacia arriba o hacia abajo, en los juegos de alta resolución se agrega siempre en el método *Start()* para darle más realismo, el método quedas asi

<pre><code>
Rigidbody body = GetComponent<Rigidbody>();
if (body != null)
body.freezeRotation = true;
</code></pre>

El codigo completo es este
<pre><code>
public class ComportamientoMovimiento : MonoBehaviour
{

    public enum RotacionDeEjes
    {
        //Aqui más adelante vamos a seleccionar los demás ejes separados por comas
        MouseX = 0,
        MouseY=1,
        MouseXY=2


    }

    /*Del enum anterior vamos a seleccionar que aparezca
    por defecto una seleccionada en unity
    */
    public RotacionDeEjes ejes = RotacionDeEjes.MouseXY;

    //Agregamos la sensitividad horizontal
    public float sensitividadHorizontal = 6.0f;
    public float sensitividadVertical = 6.0f;
    public float maximoVertical = 90.0f;
    public float minimoVertical = -45.0f;
    //Declaramos nuestra variable privada
    private float rotacionX = 0.0f;

    void Start()
    {
        Rigidbody body = GetComponent<Rigidbody>();
        if (body != null)
            body.freezeRotation = true;
    }
    void Update()
    {
        if (ejes == RotacionDeEjes.MouseX)
        {
            transform.Rotate(0, Input.GetAxis("Mouse X") * sensitividadHorizontal, 0);
            
        }else if (ejes == RotacionDeEjes.MouseY)
        {
            rotacionX = Input.GetAxis("Mouse Y") * sensitividadVertical;
            rotacionX = Mathf.Clamp(rotacionX, minimoVertical, maximoVertical);
            //Declaramos la rotacion en y
            float rotacionY = transform.localEulerAngles.y;
            transform.localEulerAngles = new Vector3(rotacionX, rotacionY, 0);

        }
        else
        {
            rotacionX -= Input.GetAxis("Mouse Y") * sensitividadVertical;
            rotacionX = Mathf.Clamp(rotacionX, minimoVertical, maximoVertical);
            float delta = Input.GetAxis("Mouse X") * sensitividadHorizontal;
            float rotacionY = transform.localEulerAngles.y + delta;
            transform.localEulerAngles = new Vector3(rotacionX, rotacionY, 0);
        }


    }

   public void OnGUI()
    {
        Rect rectangulo = new Rect(20,20,200,20);
        GUI.Label(rectangulo, "x:" + transform.localEulerAngles.x + " y:" + transform.localEulerAngles.y);
         
    }



}
</code></pre>