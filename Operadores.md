Los principales operadores reactivos que se utilizan en programación reactiva son:

* map - Aplica una función de transformación a cada elemento emitido por un observable.
* filter - Filtra elementos de un observable basado en una condición.
* concat - Concatena múltiples observables para emitir todos los elementos de cada uno.
* zip - Combina múltiples observables aplicando una función a elementos emitidos en paralelo.
* merge - Mezcla múltiples observables en un único observable.
* reduce - Aplica una función acumuladora a cada elemento emitido para reducirlo a un único valor.
* take - Toma solo los primeros N elementos emitidos por un observable.
* debounceTime - Ignora valores emitidos que ocurran en un período de tiempo desde la última emisión.
* distinctUntilChanged - Elimina valores duplicados consecutivos emitidos por un observable.
* retry - Reintenta una suscripción fallida al observable después de cierto tiempo.
* buffer - Recopila valores emitidos por un observable y los emite en grupos.