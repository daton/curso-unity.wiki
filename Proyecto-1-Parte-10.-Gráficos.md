##Gráficos en **Unity 5**

En esta parte  vamos a ver cómo importar distintos elementos en unity

###Importar **assets**
Un **asset** es cualquier elemento  que es generalmente visual, y se encuentra en la ventana de la parte inferior de nuestro proyecto de **unity**.
La unidad basica de assets en diseño visual son las **imagenes**,  **materiales** , las **animaciones** y los "sistemas de particulas**. Los últimos dos son más abstractos que las imagenes. Los sistemas de particulas son un conjunto de objetos de tipo imagen animados como un todo, estos objetos son usualmente pequeños, de allí su nombre de partículas. Estos sistemas de particulas normalmente se usan para producir fuego,humo, lluvia, etc.
Los materiales y los sistemas de particulas son los unicos assets creados dentro de unity, todos los demas se deben de crear de manera externa en otros programas y ya después importarlos a unity

### Creando escenarios 3D con **whiteboxing**.
El **whiteboxing** es una técnica para construir los niveles o escenarios en un juego, en nuestro proyecto ya hemos usado esta técnica al construir las paredes a traves de cajas (boxes) de diferentes dimensiones. El whiteboxing es generar el juego con formas muy primitivas, que se iran puliendo con el tiempo poco a poco.

### Sistemas de particulas

Ajustar para una flama los siguientes valores
* Start lifetime 3
* Start speed 1
* Start size 1
* Start color naranja rojizo
* Shape Cono y todos 0.2
* Size over lifetime  habilitamos y en medio 1 con doble click sobr la curva agregamos puntos
* Rendered Billboard


Por ultimo cuado crees el material a ser asignado en el particle system debes de agreagr en el Material de ese          fuego la opcion de **Shader** ->**aditive** ->**Soft**

### GameObject con el sistema de particulas

Crea un nuevo objeto 3d de tipo esferea y dale el nomber **Esfera**. Luego crea un nuevo script, dale de nomrbe **AtrasAdelante** y añadelo a tu esfera.
Agrega el siguiente script.
```
  public float velocidad = 3.0f;
    public float maxZ = 16.0f;
    public float minZ = -16.0f;
    private int direccion = 1;
    void Update()
    {
        transform.Translate(0, 0, direccion * velocidad * Time.deltaTime);
        bool bounced = false;
        if (transform.position.z > maxZ || transform.position.z < minZ)
        {
            direccion = -direccion;
            bounced = true;
        }
        if (bounced)
        {
            transform.Translate(0, 0, direccion * velocidad * Time.deltaTime);
        }
    }
```

Luego para hacer hijo de la **Esfera** al sistema de particulas, simplemente arrastralo y sueltalo en el objeto **Esfera** listo!!.
Nota: Resetea las coordenadas de origne de tu sistema de particulas a 0,0,0 para que esta sea la posicion ahora relativa a su padre, que es la **Esfera**.