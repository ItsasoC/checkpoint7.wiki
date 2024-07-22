# ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?
JavaScript es un lenguaje de programación orientado a objetos y dinámico que se utiliza principalmente para el desarrollo web. Fue creado en 1995 por Brendan Eich y es soportado por todos los navegadores modernos. Se puede automatizar tareas, tales como clickar 1000 veces un botón en concreto. 

Aunque pueden ser omitidos, se recomienda poner punto y coma al finalizar cada sentencia y los comentarios dentro del código hay que escribir después de 2 barras diagonales. Por ejemplo:

```
var numero1 = 2; // define la variable y le asigna el valor 2. Para terminar, ponemos punto y coma (;)
```

Si los comentarios no entran en una línea, hay otra opción:

```
\*
Linea uno de comentario
Linea dos
..
Mas lineas
Ultimo comentario
*\
```

### Otras ventajas de JavaScript

* Tiene multitud de librerías para facilitar el trabajo y puedes contar con una comunidad activa (hay tutoriales, foros, código abierto, etc.).

* El código se puede ejecutar tanto en el navegador como en editores, por ejemplo, CodePen. En caso de querer ejecutar en navegador. hay que seguir los siguientes pasos:

1. Abrir la Consola. Por ejemplo en Google Chrome, haz clic derecho en cualquier lugar de la página y selecciona "Inspeccionar". Luego ve a la pestaña "Consola". 
2. Ejecutar el código. Busca la pestaña "Consola". Puedes escribir y ejecutar el código.

* Programas importantes se han creado y/o utilizan JavaScript: Netflix, Google maps o redes sociales tales como X (twitter) y Facebook.

* Front-end y Back-end: Con la introducción de Node.js, JavaScript no solo se usa en el front-end sino también en el back-end, permitiendo a los desarrolladores usar el mismo lenguaje en ambos lados de la aplicación (perfecto para el/la programadora full-stack).

* Desarrollo de Aplicaciones Móviles y de Escritorio: ambas opciones son programables con JavaScript.

# ¿Cuáles son algunos tipos de datos JS?
* Booleano: verdadero o falso.
* Nulo: la ausencia intencional de cualquier objeto o valor.
* Sin definir (undefined): la variable ha sido declarada pero no ha sido asignada un valor. Es decir, no ha sido inilializada.
* String: cadena de caracteres. Se puede poner una comilla o dos.
* Numérico: Pueden ser números enteros o con decimales.
* Símbolo: Representa un valor único.
* Objecto. Son colecciones de propiedades. Dentro se definen en pares (nombre-clave y el valor). Para acceder al valor se utiliza el nombre del objeto, punto y el key.
* Funciones: se puede definir mediante declaraciones de función o expresiones de función. Ver siguientes apartados
* Array: Lista ordenada de elementos. Hay que escribir entre corchetes cuadrados.
* Fecha: objeto con fechas y horas.

```
// Boolean
var truthy = true;
var notTruthy = false;

// Null
var nully = null;

// Undefined
var notDefined;

// Number
var age = 12;

// String
var name = "Kristine";

// Symbol
var mySym = Symbol('foo');
console.log(mySym);

// Object
var user = {
  name: 'Kristine',
  age: 12
};
console.log(user.age);

// Functions
function sumar(a, b) {
    return a + b;
}
console.log(sumar(5, 3)); // 8

// Array
let colores = ['rojo', 'verde', 'azul'];
console.log(colores[0]); // "rojo"

// Date
let fecha = new Date();
```


# ¿Cuáles son las tres funciones de String en JS?
Hay más de tres funciones para datos de tipo String o cadena de caracteres. Tres de las más comunes son:
* length: para saber la longitud de la cadena
* toUpperCase() y toLowerCase(): Convierte todos los caracteres de una cadena a mayúsculas o minúsculas, respectivamente.
* indexOf(): Devuelve el índice de la primera aparición de un texto específico en una cadena.

```
let nombre = "Itsaso";
console.log(nombre.length); // 6

console.log(nombre.toUpperCase()); // ITSASO

let texto = "Hola mundo! Hola mundo!";
console.log(texto.indexOf("Hola")); // 0
```



# ¿Qué es un condicional?

Un condicional es un trozo de código para que tenga un comportamiento dinámico. Dependiendo si la condición es verdadera o falsa, se ejecutara un código u otro. De esta manera, se consigue flexibilidad y poder aprovechar líneas de código.

En JavaScript la manera clásica se hace de la siguiente manera: empieza por _if_ y la condición. Entre llaves se escribe el código para la condición verdadera. Si queremos también un código para la condición falsa, se pone _else_ y entre llaves el código. En caso de la condición sea falsa y queramos añadir otra condición, en vez de _else_, pondríamos _else if_ y la condición, seguido de llaves y el código. Veamos un ejemplo:

```
 var age = 5

 if (age < 16) {
   console.log("No puedes consumir alcohol y no puedes entrar en el recinto sin un adulto")
 } else if (age < 18) {
   console.log("No puedes consumir alcohol pero puedes entrar en el recinto")
 } else {
   console.log("Mayor de edad, adelante!")
 }
```
Hay más estructuras para condicionales. El operador ternario (ver la siguiente apartado) y las estructuras con "switch". Se checkean uno a uno diferentes casos, analizando si cumple la condición o no. El último será default, que recogerá el código para los casos que no se cumplen las condiciones anteriores.

```
var tipoDato = "TipoString"

switch (typeof tipoDato) {
 case "string":
  console.log ("Es de tipo string");
  break;
 case "number":
  console.log ("Es de tipo numérico");
  break;
 default:
  console.log ("No es ni string ni numeric");
}
```

# ¿Qué es un operador ternario?

El operador ternario es una forma compacta para escribir un condicional _if-else_. Tiene la siguiente sintaxis: _condición ? expresión1 : expresión2_.

Tiene la ventaja que es concisa y compacta. Sin embargo, es más difícil entender el código, sobre todo si es de otra persona. Además, si necesitamos un condicional doble, todavía será más dificil escribir sin cometer errores.

```
var edad = 5
let menu = (edad <= 10) ? "Quieres un menú infantil?" : "No puedes pedir el menú infantil";
console.log(menu);
```

# ¿Cuál es la diferencia entre una declaración de función y una expresión de función?
Son dos maneras diferentes de definir una función. Las características de una declaración de función son que tiene que asignarle un nombre a la función y es posible definirla después de llamarla (aunque es mejor primero definirlo y luego usarlo). Además, se recomienda utilizar esta opción para definir funciones que se van a utilizar en múltiples lugares.

Ejemplo de declaración de función:

```
function saludo(firstName, lastName) {
    return "Hola " + firstName + " " + lastName ;
}

console.log (saludo("Marta","Cuesta"))
```

Una expresión de función se le suele llamar también una función anónima. Es opcional poner un nombre a la función y deben ser definidas antes de ser llamadas. Además, hay que utilizar esta opción si se define dentro de un objeto. Un ejemplo:

```
const saludarFuncionAnonima = function(nombre) {
    return "Hola" + nombre;
};

console.log(saludarFuncionAnonima('María'));
``` 

# ¿Qué es la palabra clave "this" en JS?

Tiene diferentes usos. Uno de ellos, es para elegir a través de _jquery_. En este ejemplo, escribe en pantalla el nombre completo en caso de que contenga "btn-guide" en su nombre y el usuario clicka encima.  

```
$('.btn-guide').click(function(event) {
    event.preventDefault();
    console.log($(this));
});
```

Dentro de la función constructor, _this_ hace referencia a la variable local. Hay que poner _this_ para que (en caso de que existiese fuera de la función una variable con el mismo nombre, se modifique la variable local y no la de fuera. Por ejemplo:

```
class Person {
  constructor(name){
    this.name = name;
  }
}

const yourPerson = new Person('Itsaso');
```