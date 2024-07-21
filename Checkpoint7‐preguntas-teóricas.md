# ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?
JavaScript es un lenguaje de programación orientado a objetos y dinámico que se utiliza principalmente para el desarrollo web. Fue creado en 1995 y es soportado por todos los navegadores modernos. Se puede automatizar tareas, tales como clickar 1000 veces un botón en concreto. 

Otras ventajas: 
* Tiene multitud de librerías para facilitar el trabajo y puedes contar con una comunidad activa (hay tutoriales, foros, código abierto, etc.).

* El código se puede ejecutar tanto en el navegador como en editores, por ejemplo, CodePen. En caso de querer ejecutar en navegador. hay que seguir los siguientes pasos:

1. Abrir la Consola. Por ejemplo en Google Chrome, haz clic derecho en cualquier lugar de la página y selecciona "Inspeccionar". Luego ve a la pestaña "Consola". 
2. Ejecutar el código. Busca la pestaña "Consola". Puedes escribir y ejecutar el código.

* Programas importantes se han creado y/o utilizan JavaScript: Netflix, Google maps o redes sociales tales como X (twitter) y Facebook.

* Front-end y Back-end: Con la introducción de Node.js, JavaScript no solo se usa en el front-end sino también en el back-end, permitiendo a los desarrolladores usar el mismo lenguaje en ambos lados de la aplicación (perfecto para el/la programadora full-stack).

* Desarrollo de Aplicaciones Móviles y de Escritorio: ambas opciones son programables con JavaScript.


# ¿Cuáles son algunos tipos de datos JS?


# ¿Cuáles son las tres funciones de String en JS?


# ¿Qué es un condicional?

Un condicional es un trozo de código para que tenga un comportamiento dinámico. Dependiendo si la condición es verdadera o falsa, se ejecutara un código u otro. De esta manera, se consigue flexibilidad y poder aprovechar líneas de código.

En JavaScript la manera clásica se hace de la siguiente manera: empieza por _if_ y la condición. Entre llaves se escribe el código para la condición verdadera. Si queremos también un código para la condición falsa, se pone _else_ y entre llaves el código. En caso de la condición sea falsa y queramos añadir otra condición, en vez de _else_, pondríamos _else if_ y la condicion, seguido de llaves y el código. Veamos un ejemplo:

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
Son dos maneras diferentes de definir una función.
Ejemplo de declaración de función:

Una expresión de función se le suele llamar también una función anónima. Un ejemplo:


# ¿Qué es la palabra clave "this" en JS?