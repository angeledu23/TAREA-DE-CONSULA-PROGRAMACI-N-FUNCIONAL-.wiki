                                                                  TAREA DE CONSULTA
****_Nombre:_**** Ángel Eduardo Paredes Aguilar

****_Docente:_**** Ing. Jorge López Vargas

---------------------------------------------------------------------------------------------------------------------------------------------------------

****1. Consulte sobre las funciones sin nombre o también llamadas funciones anónimas y cómo se deben implementar en Scala. Haga una comparación con las funciones con nombre que se han revisado hasta el momento en clases.****


****- _¿Qué son las funciones sin nombre en Scala?_****

También conocidas como funciones anónimas o literales de función, estas son expresiones que definen una función sin asignarle un nombre explícito. Son especialmente útiles cuando necesitas una función sencilla para un uso inmediato y no deseas crear una función con nombre que pueda reutilizarse en múltiples lugares.
En lugar de declararlas con un nombre, se definen en el mismo lugar donde se requieren, permitiendo mayor concisión y un estilo de programación funcional más fluido. Para ello, se especifican los parámetros y el cuerpo de la función de forma directa, lo que hace que el código sea más compacto y enfocado a la tarea.

****- _¿Cómo se implementan?_****

- _La sintaxis es bastante intuitiva_: (parámetros) => cuerpo_de_la_función
- _Parámetros:_ Se declaran entre paréntesis, al igual que en una función nombrada. 
- _Cuerpo de la función:_ Es la expresión que se ejecuta cuando se invoca la función. Puede ser una simple expresión o un bloque de código encerrado entre llaves.

****- _¿Por qué usarlas?_****

- _Concisión_: Cuando una función es muy simple y solo se utiliza en un lugar específico, darle un nombre puede ser redundante. Las funciones sin nombre permiten escribir código más conciso y directo.
- _Flexibilidad:_ Son ideales para pasar como argumentos a otras funciones. Esto permite crear funciones más genéricas y reutilizables.
- _Programación funcional:_ Son un concepto fundamental en la programación funcional, donde las funciones son tratadas como valores de primera clase.


****- _¿Cómo funcionan?_****

- _Sintaxis:_ Se definen usando la sintaxis (parámetros) => cuerpo_de_la_función.
- _Parámetros:_ Al igual que en una función nombrada, los parámetros se declaran entre paréntesis.
- _Cuerpo:_ Es la expresión que se evalúa cuando se invoca la función.

****2. Comparación con las funciones con nombre que se han revisado hasta el momento en clases.****

---------------------------------------------------------------------------------------------------------------------------------------------------------

****COMPARACIÓN SEGÚN EL TIPO DE RETORNO****

****- _FUNCIONES CON NOMBRE_****

- _Retorno Explícito:_ Siempre declaran el tipo de dato que devolverán.
- _Sintaxis:_ Utilizan la palabra clave "def" seguida del nombre de la función, los parámetros y el tipo de retorno.
- _Ejemplo:_ def sumar(a: Int, b: Int): Int = a + b
- _Observación:_ El tipo de retorno es fundamental para la inferencia de tipos y la verificación de errores en tiempo de compilación.

****- _FUNCIONES SIN NOMBRE_****
- _Retorno Explícito:_ El tipo de retorno se infiere del contexto, pero puede especificarse si es necesario.
- _Sintaxis:_ La sintaxis es más concisa, sin la necesidad de declarar explícitamente el tipo de retorno.
- _Ejemplo:_ (a: Int, b: Int) => a + b
- _Observación:_ La inferencia de tipos permite una sintaxis más concisa, pero puede dificultar la lectura en casos complejos.

---------------------------------------------------------------------------------------------------------------------------------------------------------

****COMPARACIÓN SEGÚN LOS PARÁMETROS**** 

****- _FUNCIONES CON NOMBRE_****
- _Declaración de Parámetros:_ Los parámetros se declaran explícitamente con su nombre y tipo de dato.
- _Paso de Parámetros:_ Se pueden pasar por valor o por referencia de la misma manera que en las funciones con nombre.
- _Ejemplo:_ def saludar(nombre: String): Unit = println(s"Hola, $nombre!")
- _Observación:_ La declaración explícita de parámetros facilita la lectura y comprensión del código.

****- _FUNCIONES SIN NOMBRE_****
- _Declaración de Parámetros:_ Los parámetros se declaran de forma similar a las funciones con nombre, pero sin la necesidad de un nombre para la función.
- _Paso de Parámetros:_ Se pueden pasar por valor o por referencia de la misma manera que en las funciones con nombre.
- _Ejemplo:_ (nombre: String) => println(s"Hola, $nombre!")
- _Observación:_ La sintaxis más concisa puede hacer que el código sea más difícil de leer si hay muchos parámetros.