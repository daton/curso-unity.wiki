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
