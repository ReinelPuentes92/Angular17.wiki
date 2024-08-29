# Notas generales
* Se debe instalar la ultima version de Node JS.
* {{  }}, para renderizar en el HTML.
* [], para alteras o modificar la propiedad HTML.
* (), para manejar eventos en cada una de las propiedades.
# Instalacion de Angular
ng i @angular/cli
# Creacion de proyectos con angular.
* ng new todoapp --skip-tests -> Se crea el proyecto, omitiendo las reglas de pruebas unitarias.
* ng serve -> Para ejecutar el proyecto.
# Para crear nuevos componentes
* ng g component pages/home ->(pages/home), es la ruta donde se va a crear el componente.
# Lectura de propiedades
* Cuando las propiedades en el componente son public, el HTML tiene acceso a ellas.
* Cuando las propiedades en el componente son private, el HTML no tiene acceso a ellas.
# Binding
* Es la manera que dispone angular para controlar y modificar las propiedades de los elementos HTML.
# Eventos
* Evento Click, al momento de ejecutar un boton.
* Evento doble click (dbclick).
* Evento change, captura lo que se esta digitando en un input (Estos cambios no se realizan en un realtime), esto se ejecuta una vez realiza un desenfoque en otra parte de la pantalla.
* Evento keydown, cuando se acciona cualquier tipo de letra.
* Evento (keydown atajos (shift + t)), acciona un evento cuando digito la convinacion de teclado, en este caso el shift + t.
# Render de Angular
* Es un arbol(Down) de elementos de Padre e Hijo
* Zone Js, lee eventos de angular.
* Modelo signals, ya no recorre el arbol de angular, detecta unicamente el nodo donde se produjo el evento.
* Anterior mente para nombrar una variable utilizabamos
`let myName = 'Fernando'
console.log(myname)`
Este codigo esta basado en zone js, en el recorria todo el arbol para identificar donde se produjo el evento.
* con sinals, para determinar el evento que se debe detonar se utiliza una funcion como:
`const myName = signal('Fernando');
console.log(myName())`
# Para agregar nuevas variables a un arreglos
* UPDATE(): lo que se hace es => se recibe el estado actual del array, luego se crea un nuevo array donde se indica, [...(valores anteriores), nueva tarea], esto lo que permite es no mutar, si no crea un nuevo estado. Esto es conocido como el patron de estado.
# Render en angular
* utilizando la etiqueta pre y agregando el pipe json, se logra ver dentro del render, lo que pasa con el objeto manipulado.
`<pre>
<code>
 {{ tasks() | json }}
</code>
</pre>`
# Condicionales
* Las consicionales son case sensitive, es decir, el valor debe coincidir exactamente con el que yo estoy buscando.



