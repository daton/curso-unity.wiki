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

