## Agregando blancos
Primero necesitamos crear un objeto al cual disparar, vamos a crear un cubo, vamos al menu de GameObject y creamos un objeto que tenga de alto en  *y* 2 unidades y en *x* y *z* 1 unidad, centrar el bloque en (0,1,0).
Crear un nuevo Script que se llame *BlancoReactivo*,  y agregarlo al cubito anterior y deberas editar el método de Doisparador donde esta el Physics y el codigo deberaq de quedar así

```c#
if(Physics.Raycast(rayo, out hit))
            {
                GameObject hitObjeto = hit.transform.gameObject;
                BlancoReactico blanco = hitObjeto.GetComponent<BlancoReactico>();
                if (blanco != null)
                {
                    Debug.Log("BLANCO GOLPEADO!!!");
                }else
                {
                    StartCoroutine(IndicadorEsferico(hit.point));
                }
                Debug.Log("Golpeo en " + hit.point);
              
            }
```

A continuacion alertaremos al blanco que ha sido golpeado. Para ello solamente vas a agregar a la condicion de si el blanco es distinto de null que reaccione al golpe, debe de quedar asi.

```
if (blanco != null)
                {
                    Debug.Log("BLANCO GOLPEADO!!!");
                    blanco.ReaccionarAGolpe();
                }else
                {
                    StartCoroutine(IndicadorEsferico(hit.point));
                }
```

El metodo  ReaccionarAGolpe() debe de marcarte error, apenas lo vamos a generar como sigue en el script *BlncoReactivo*
El script *BlancoReactivo* debe de quedar como sigue
```
 public void ReaccionarAGolpe()
    {
        StartCoroutine(Muere());
    }
	// Use this for initialization
	void Start () {
	
	}
    private IEnumerator Muere()
    {
        this.transform.Rotate(-75,0,0);
        yield return new WaitForSeconds(1.5f);
        Destroy(this.gameObject);
    }
```

Como ejercicio adicional, crea unos 4 cubitos más y colócalos en posiciones que impidan en paso de tu player, destruyelos!!!!