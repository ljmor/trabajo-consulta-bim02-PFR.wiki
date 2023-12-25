El patrón Observer es un patrón de diseño de software que define una dependencia del tipo uno a muchos entre objetos, de manera que cuando uno de los objetos cambia su estado, notifica este cambio a todos los objetos que dependen de él. Este patrón permite a los receptores suscribirse o darse de baja dinámicamente a la recepción de notificaciones.

Gracias a utilizar abstracciones podremos tener el Observador y el Observado (Sujeto) en capas distintas, lo cual va muy de la mano del principio de Inversión de Dependencias de SOLID.

Es así como tenemos:

**Sujeto:** es la interfaz/clase abstracta del objeto que observaremos. Este objeto tiene métodos para suscribirnos a sus cambios y desuscribirnos, además de un método para notificar a todos los observadores.

**Observador:** es la interfaz del observador, solo tiene un método para avisarle de que se han producido cambios en el Sujeto (clase observada).

Algo importante a destacar es que el observador solo recibe un aviso de que hay un cambio, pero no recibe el cambio. El observador tiene que preguntarle activamente al Subject por su nuevo estado.
<br>
<br>
<br>

<img src="https://thepowerups-learning.com/wp-content/uploads/2021/03/observer-pattern.jpg" width="600">

<br>
<br>
<br>

**Obtenido de:**

https://thepowerups-learning.com/patrones-de-diseno-observer/