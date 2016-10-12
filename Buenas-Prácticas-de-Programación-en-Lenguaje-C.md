Estas normas pueden no ser estrictamente necesarias para que un programa funcione, pero son recomendables para tener menos errores y para que, si los hay, sea mas fácil encontrarlos. Los profesores tendrá en cuenta en la corrección que usted emplee un buen estilo de programación. La presente lista no esta necesariamente completa, pero si contiene una cantidad significativa de buenas practicas de programación que deben seguir los estudiantes del curso.

1. Cada programa debe comenzar con un comentario que describa su propósito.

1. Hacer un diseño previo al programa (pseudo código, diagramas, ...). Se aconseja revisarle antes de empezar a programar. Se empieza por la descomposición del problema en funciones, para pasar luego al detalle de cada una. El pseudo código se emplea con frecuencia para pensar el programa durante el proceso de diseño. Luego el programa en seudo código se convierte a su equivalente el C.


1. Su computadora y su compilador son buenos maestros. Si tras la lectura de su manual del lenguaje C no está seguro del funcionamiento de alguna característica de C, experimente con un pequeño programa de prueba y vea lo que sucede. Ajuste las opciones de su compilador para que le devuelva el máximo de avisos. Estudie cada mensaje que aparezca al compilar sus programas y corríjalos para eliminar los mensajes.


1. Declaré las variables con nombres significativos ( o mnemotécnicos) esto ayuda a que los programas estén auto documentados, es decir, que resulte más fácil entenderlos simplemente leyéndolos en lugar de tener que consultar manuales o hacer referencia a demasiados comentarios.


1. Como en álgebra, para hacer más clara a una expresión es aceptable agregarle paréntesis innecesarios. Dichos paréntesis se llaman paréntesis redundantes. Estos se emplean normalmente para agrupar subexpresiones de expresiones más grandes.


1. Capture los resultados de todas las llamadas al sistema que su programe realice y déle el tratamiento adecuado que corresponda en cada caso.


1. Idente la instrucción del cuerpo de una estructura if para que resalte la estructura y simplificar la lectura del programa.


1. Su programa no debe tener instrucciones no alcanzables, es decir, que nunca se ejecuten, ni realizar varias veces la misma operación sobre los mismos datos.


1. Al escribir expresiones que contengan muchos operadores, consulte la tabla de precedencia de los operadores. Confirme que los operadores de la expresión se ejecutan en el orden que espera. Si no está seguro del orden de evaluación de una expresión compleja, coloque paréntesis para forzar el orden, justo igual como lo haría en una expresión algebraica. Además, observe que algunos operadores, como el de asignación (=), se asocian de derecha a izquierda, y no de izquierda a derecha.


1. La iniciación de variables cuando se declaran ayuda al programador a evitar los problemas provocados por datos no inicializados.


1. En los programas no debe haber más que una instrucción por línea.


1. Sangre las instrucciones de ambos cuerpos de las estructuras if/else.


1. Si hay varios niveles de sangrado, todos deben sangrarse con espacios iguales.


1. Siempre ponga llaves en las estructuras if/else (y en cualquier estructura de control) para ayudarle a evitar su omisión accidental, especialmente si después le agrega instrucciones a una cláusula if o else.


1. Inicialice los contadores y totales.


1. Declare cada variable en una línea diferente.


1. Al efectuar divisiones entre una expresión cuyo valor podría ser cero, busque explícitamente esta condición y manéjela de manera adecuada (imprimiendo un mensaje de error) en lugar de permitir que suceda el error fatal.


1. Mediante un mensaje pídale al usuario todas las entradas de teclado. Dicho mensaje debe especificar la forma de la entrada y los valores especiales que pueda tener (como el valor centinela que debe indicar el usuario para terminar algún ciclo)


1. En los ciclos controlados por un valor centinela, las solicitudes de entrada de información deben recordarle explícitamente al usuario dicho valor centinela.

1. No compare la igualdad o desigualdad de los valores de punto flotante. En cambio, pruebe que el valor absoluto de la diferencia sea menor que un valor pequeño especificado.

1. Controle los ciclos con contadores por medio de variables enteras.

1. Para ayudarle a evitar los errores por diferencia de uno, utilice el valor final en la condición de una estructura while o for y el operador relacional <=. Por ejemplo, para un ciclo que imprime los valores 1 a 10, la condición de continuación del ciclo debería ser contador <= 10, en lugar de contador < 10 (lo que es un error por diferencia de uno) o contador < 11 (que, sin embargo, es correcta) No obstante, muchos programadores prefieren el llamado conteo basado en cero, en el que para contar 10 veces, habría que inicializar contador a cero y la prueba de continuación del ciclo sería contador < 10.

1. En las secciones de iniciación e incremento de las estructuras for sólo ponga expresiones relacionadas con las variables de control. Las manipulaciones de otras variables deben aparecer antes del ciclo (si sólo se ejecutan una vez, como las instrucciones de inicialización) o en el cuerpo del ciclo (si se ejecutan una vez por repetición, como en el caso de las instrucciones de incremento o decremento)

1. Aunque el valor de la variable de control puede cambiarse en el cuerpo del ciclo for, evite hacerlo, pues esta práctica puede generar sutiles errores de lógica.

1. Evite reinventar la rueda. Cuando sea posible, utilice las funciones de la biblioteca estándar de C en lugar de escribir nuevas. Con esto se reduce el tiempo de desarrollo de los programas. A menos que al hacerlo, no cumpla con los objetivos del proyecto en cuanto al aprendizaje de las herramientas descritas en las clases.

1. Cada función debe limitarse a efectuar una sola tarea bien definida, y el nombre de dicha función debe expresar claramente la tarea. Esto promueve la reutilización del software.

1. Si no puede seleccionar un nombre conciso que exprese lo que hace la función es posible que ésta haga demasiadas tareas. Generalmente es mejor dividir dicha función en varias partes más pequeñas.

1. Agregue un caso default en las instrucciones switch. Los casos no probados explícitamente en una instrucción switch que no tenga un caso default son ignorados. Al incluir el caso default se enfoca al programador en la necesidad de procesar condiciones excepcionales. Hay situaciones en las que no es necesario el procesamiento default.

1. Aunque las cláusulas case y el caso default de la estructura switch pueden suceder en cualquier orden, se considera una buena práctica de programación poner la cláusula default al último.

1. La declaración de una variable como global en lugar de local permite que sucedan efectos secundarios cuando una función que no necesita tener acceso a ella, la modifica accidentalmente o por malicia. En general, las variables globales deben evitarse, excepto en ciertas situaciones en las que hay requerimientos de desempeño especiales.

1. Las variables que sólo se utilizan en una función particular deben declararse como variables locales de dicha función, en lugar de cómo variables globales.

1. Los programas deben escribirse como conjuntos de funciones pequeñas. Esto hace más fácil escribir, depurar, mantener y modificar los programas.

1. Las funciones que requieran de un gran número de parámetros podrían estar efectuando demasiadas tareas. Considere dividir la función en funciones más pequeñas que realicen las distintas tareas. El encabezado de la función debe caber en una línea, de ser posible.

1. Cualquier problema que pueda resolverse por recursividad también puede resolverse por iteración (de manera no recursiva) Normalmente se prefiere un enfoque recursivo sobre un enfoque iterativo cuando el primero refleja de manera más natural el problema y su resultado es un programa más fácil de entender y depurar. Otra razón para seleccionar la solución recursiva es que tal vez no se encuentre una solución iterativa aparente.

1. Evite los identificadores que comiencen con uno o dos caracteres de subrayado, pues podría ser que el compilador de C utilice nombres de este tipo para fines internos. Esto evitará que los nombres que usted determine se confundan con los nombres que el compilador seleccione.


1. Dentro de los corchetes que definen el cuerpo de una función, idente el cuerpo de la función un nivel. Esto resalta la estructura funcional de los programas y ayuda a simplificar su lectura.

1. Sólo indique letras mayúsculas para los nombres de constantes de enumeración. Con esto se resaltan las constantes en el programa, recordándole al programador que las constantes de enumeración no son variables.


1. Algunos programadores siempre incluyen llaves en las estructuras do/while, incluso cuando no son necesarias. Esto ayuda a eliminar las ambigüedades entre la estructura while y la estructura do/while que contiene una sola instrucción.


1. Algunos programadores prefieren declarar las variables en líneas separadas. Este formato permite la fácil inserción de comentarios descriptivos junto a cada declaración.


1. Para hacer más legibles sus programas, ponga espacios después de las comas (, )


1. La consistencia en la aplicación razonable de convenciones de sangrado a sus programas simplificará notablemente su lectura. Sugerimos una tabulación fija de 1⁄4 de pulgada o tres espacios en blanco por cada sangría.


1. Cada función debería caber en una ventana del editor. Sin importar su tamaño, lo importante es que efectúe bien una tarea. Las funciones pequeñas promueven la reutilización del software.


1. Establezca una convención para el tamaño de las sangrías y luego aplíquela de manera uniforme. La tecla Tab sirve para crear sangrías, pero las tabulaciones pueden variar. Recomendamos manejar tabulaciones de 1⁄4 de pulgada o (de preferencia) de tres espacios por cada nivel de sangría.


1. Es posible distribuir una instrucción grande sobre varias líneas. Si tiene que dividir una instrucción sobre varias líneas, seleccione puntos de ruptura que tengan sentido, como después de una coma en el caso de una lista separada por comas o después de un operador en el caso de una expresión larga. Si necesita dividir una instrucción en varias líneas, sangre todas las líneas subsecuentes.


1. Algunos programadores prefieren colocar primero las llaves izquierda y derecha y después introducir las instrucciones que van dentro de ellas. Con esto se evita la omisión de alguna de dichas llaves.


1. Si hay demasiados niveles de anidamiento puede volverse difícil entender el programa. Como regla general, trate de evitar codificar más de 5 niveles de sangrado.


1. Donde va una condición (if, while, for, ...) no se pondrá ́ un número.


1. Ponga espacios en ambos lados de los operadores binarios. Con esto se resalta el operador y se simplifica la lectura del programa.


1. Muchos programadores hacen que el último carácter impreso por una función sea un saldo de línea (\n) Esto asegura que la función dejará el cursor al inicio de una nueva línea. Las convenciones de esta naturaleza promueven la reutilización del software, meta clave en los entornos de desarrollo de software.


1. Los operadores unarios deben ponerse junto a sus operandos, sin espacios intermedios.

1. Todo valor constante que se use más de una vez deberá estar declarado al principio del programa con #define.

1. Los nombres usados para constantes, variables, tipos y funciones deben seguir las siguientes reglas:

• Serán verbos para las funciones y nombres para tipos, variables y constantes.


• Se podrá abreviar una palabra en vez de ponerla completa, pero debe quedar claro del significado.


• Los nombres de constantes ir en mayúscula.


• Los nombres de tipos tendrán la inicial mayúscula y el resto ir ́ en minúsculas.


• Los nombres de variables y funciones ir en minúsculas.


• Las variables cuyo sentido no quede suficientemente aclarado con su nombre, deberá tener un comentario explicativo junto a su declaración.


• Las funciones deben llevar un comentario indicando sus objetivos, así como a que resultados pretenden llegar en función de los datos de entrada.


• Toda entrada de datos (individual o ciclo de ellas) con scanf ir precedida de un mensaje de petición con printf.

Enlaces a Otros Documentos que contienen Buenas Prácticas de Programación en C y que fueron usado como base para la elaboración de este documento.



http://pis.unicauca.edu.co/moodle/mod/resource/view.php?inpopup=true&id=3623


http://www.google.co.ve/url?sa=t&source=web&ct=res&cd=6&url=http%3A%2F%2Fpersonales.unican.es%2Fzorrillm%2FPDFs%2FDocencia%2FProgramacionComputadoras%2Festilo.pdf&ei=O77ASojGJJfk8Ab2t-myAQ&rct=j&q=buenas+practicas+de+programacion+en+c&usg=AFQjCNH9W7LPMNx8RTCwELXIfTynrSdDmQ


http://www.google.co.ve/url?sa=t&source=web&ct=res&cd=1&url=http%3A%2F%2Fazul2.bnct.ipn.mx%2Fc%2Ffunciones%2Farchivos%2520%2528.pdf%2529%2Fcomplemento%2520lecciones%252010-17.pdf&ei=O77ASojGJJfk8Ab2t-myAQ&rct=j&q=buenas+practicas+de+programacion+en+c&usg=AFQjCNF2kVSUyyGIxW9DL0TT53vKNKYbFQ

