# Entrada desde el teclado. introducción a los controles
Antes de empezar es encesario comenzar a agregar más elementos a nuestra pantalla, para ello vamos a  agregar ciertos elementos que nos serviran entre muchas cosas para agregar controles, puntajes, etc. en caso de que nuestro juego vaya a ser visualizado en un dispositivo móvilo por ejemplo una *tablet* y no tengamos entrada a un teclado
El siguiente ejemplo muestra solamente un mensaje en la pantalla en la zona indicada. Se debe de crear el método que esta indicado.
<pre><code>
void OnGUI()
    {
        Rect rectangulo = new Rect(20,20,200,20);
        GUI.Label(rectangulo, "Este es un ejemplo muy basico" );
         
    }
</pre></code>