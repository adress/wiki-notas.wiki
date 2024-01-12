# Observables en RxJS

Los observables en RxJS son flujos unidireccionales de datos o eventos a los cuales se pueden suscribir observadores. Estos flujos siguen una lógica "cold", lo que significa que el flujo inicia solo cuando hay al menos un suscriptor.

## Tipos Especiales de Observables

### Subject

Un `Subject` en RxJS es un tipo especial de observable que actúa como un puente o proxy entre la fuente de datos y los consumidores. Algunas características distintivas incluyen:

- **Observer y Observable:** Un `Subject` puede suscribirse a otros Observables, y a su vez, otros observadores pueden suscribirse a él. Esto facilita la creación de estructuras multicasting.
- **Multicast:** A diferencia de un Observable normal que es "unicast", un `Subject` es "multicast". Cuando emite un valor, todos los suscriptores reciben el mismo valor. Esto es útil cuando varios observadores necesitan recibir exactamente la misma secuencia de datos.
- **Emisión de Valores:** A diferencia de los Observables, un `Subject` puede emitir valores desde fuera utilizando el método `.next(value)`. Esto brinda control manual sobre cuándo y qué valores se emiten a los suscriptores.
- **Sin Historial:** A diferencia de otros tipos de Subject, un `Subject` común no mantiene un historial de los valores emitidos.

### Otros Tipos de Subject

- **BehaviorSubject:** Mantiene el último valor emitido a sus suscriptores. Cuando un nuevo observador se suscribe, recibe inmediatamente el último valor emitido.

- **ReplaySubject:** Similar a BehaviorSubject, pero puede emitir más de un valor pasado a nuevos suscriptores. Permite especificar cuántos valores pasados se deben emitir.

- **AsyncSubject:** Solo emite el último valor cuando el Subject se completa. No emite ningún valor hasta que se llama al método `.complete()`.

## Uso común de `Subject<void>()`

En RxJS, es común utilizar `Subject<void>()` cuando se desea emitir una notificación de que algo ha sucedido, pero no se necesita enviar ningún dato específico junto con esa notificación. Este enfoque es útil en situaciones donde solo la ocurrencia del evento es relevante.
