## Escribir código para habilitar al FPS que dispare
En esta parte de proyecto vamos a disparar por medio de una técnica de *raycasting*. El rayo es una línea imaginaria que sale de un punto y se extiende hacia afuera en una dirección expecífica.
El raycasting es cuando generamos un rayo y determinamos, qué será interceptado por dicho rayo y dónde va a pegar ese disparo. Esto es generar la apariencia de un disparo. Los disparo se genererán siempre usando como referencia *la main camera*.
En unity para generar un disparo vamos a utilizar un método que se llama *ScreenPointToRay()*. Una vez que tenemos un rayo generado por un disparo, éste pasa por el método Physics.RayCast() para ejecutar el raycasting.

Para hacer esto vamos a generar un nuevo script de C# llamado *Disparador*.