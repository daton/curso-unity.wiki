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

