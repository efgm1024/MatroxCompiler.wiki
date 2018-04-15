![Logo](http://res.cloudinary.com/dodpsiyv0/image/upload/c_scale,w_250/v1424639316/matrox-hd_tnwkun.png)
# Matrox es...
Un lenguaje de programación de código abierto enfocado en la rápida comprensión y poca documentación. Su elegante sintaxis se siente natural al leerla y fácil al escribirla.

## Temas
1. [Programa inicial](#programa-inicial)
2. [Comentarios](#comentarios)
3. [Tipos](#tipos)
4. [Instrucciones de control](#instrucciones-de-control)
 * [Condicional](#condicional)
 * [While](#while)
 * [For](#for)
 * [Switch](#switch)
5. [Funciones](#funciones)

## Programa inicial
```
  # Programa 1: Bienvenido a Matrox #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
      print "Hola Mundo Loco";
      give_back 0;
  end
  # Fin función main #
```

## Comentarios
Un texto comentado tiene la forma `# Some text #`. Los programadores insertan comentarios para documentar los programas y mejorar su legibilidad. Los comentarios son ignorados por el compilador.

## Tipos
```
# Sintaxis básica #

type identifier <- value;

type identifier <- value, identifier <- value, ... , identifier <- value;

type identifier;
...
identifier <- value;
```
Los tipos primitivos que Matrox puede administrar son `integer`, `boolean`, `character`, `number` y `string`. Para declarar una variable de un tipo se declara tal como la sintáxis básica lo explica, con la salvedad de cuando se utiliza una lista de declaraciones el programador está obligado a inicializar las variables con un valor.
```
  # Programa 2: Tipos en Matrox #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
      integer test_int <- 10;
      character test_char <- \c\;
      boolean test_bool <- true;
      number test_number <- 10.10;
      string test_string <- "Hola Mundo";
  end
```
* Los identificadores pueden inicial con `_`. `$`, o una letra, luego pueden contener letras, números o `_`.
* Los caracteres van encerrados dentro de `\ \`.
* Los booleanos pueden ser tener uno de los dos valores permitidos. `true` o `false`.
* Las cadenas estan delimitadas por `" "`.

## Instrucciones de control
### Condicional
```
  # Sintaxis básica #

  if (boolean_expr)
    statements;
  end

  if (boolean_expr)
    statements;
  else
    statements;
  end

  if (boolean_expr)
    statements;
  elseif (boolean_expr)
    ...
  else
    statements;
  end
```

Una condición es una expresión que puede ser verdadera (`true`) o falsa (`false`). La instrucción if en Matrox permite al programa tomar una decisión, con base en el valor de una condición. Observe el siguiente ejemplo:
```
  # Programa 3: Condicionales #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
      # Declarando dos enteros para compararlos #
      integer num1;
      integer num2;

      # get_value obtiene la entrada de la consola y print escribe en la consola #
      print "Ingrese el primer entero: ";
      get_value num1;
      print "Ingrese el segundo entero: ";
      get_value num2;

      # num1 es igual que num2 #
      if (num1 = num2)
        print "Los números son iguales";
      end

      # num1 es diferente que num2 #
      if (num1 <> num2)
        print "Los números son diferentes";
      end

      # num1 es menor que num2 #
      if (num1 < num2)
        print "Num1 es menor que Num2";
      end

      # num1 es mayor que num2 #
      if (num1 > num2)
        print "Num1 es mayor que Num2";
      end

      # num1 es menor o igual que num2 #
      if (num1 <= num2)
        print "Num1 es menor o igual que Num2";
      end

      # num1 es mayor o igual que num2 #
      if (num1 >= num2)
        print "Num1 es mayor o igual que Num2";
      end
  end
```
### While
```
  # Sintaxis básica #

  while (boolean_expr)
    statements;
  end

```
Una instrucción de repetición permite al programador especificar que un programa debe repetir una acción mientras cierta condición sea verdadera.

```
  # Programa 4: Ciclo While #
  # Promedio de diez calificaciones #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
    number total <- 0;
    integer contadorCalif <- 1;
    number calificacion;
    number promedio;

    while (contadorCalif <= 10)
      print "Escriba la calificación: ";
      get_value calificacion;
      total <- total + calificacion;
      contadorCalif <- contadorCalif + 1;
    end

    promedio <- total / 10;

    print "El promedio de las diez notas es ";
    print promedio;

    give_back 0;
  end
```
### For
```
  # Sintaxis básica #

  for (cont; boolean_expr; inc)
    statements;
  end
```
La instrucción `for` condensa en el encabezado la estructura común de un ciclo controlado por contador. Primero se necesita la inicialización de un contador de tipo `integer` que sera la variable de control. Segundo la condición booleana que se verifica en cada iteracion si cumple, se ejecuta el bloque dentro de la estructura. Tercero la operación de incremento o decremento que se desea realizar con el contador declarado en el encabezado del for. Observe el siguiente ejemplo

```
  # Programa 5: Ciclo For #
  # Impresión de números de 1 a 10 #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
    for (integer i <- 1; i <= 10; i <- i + 1)
      print "Contador: ";
      print i;
    end
  end
```
### Switch
```
  # Sintaxis básica #

  switch(integer)
    option 1
      statements;
    end

    option 2, 3, 4
      statements;
    end
    ...
    option by_default
      statements;
    end
  end

  switch(character)
    option \a\
      statements;
    end

    option \b\, \c\, \d\
      statements;
    end
    ...
    option by_default
      statements;
    end
  end
```
Un camino más óptimo para la selección múltiple utilizando la instrucción `if`...`else if`...`else` es la instrucción `switch` de selección múltiple para variables de tipo entero y carácter. Cada `option` puede ejecutar múltiples lineas de código. Todos deben de terminar con un `end`, que indica que debe continuar la ejecución del programa. El caso `by_default` se ejecuta si no hubo coincidencia entre las option y la variable que recibe el switch. Cada option puede tener más de una posibilidad, así para todas las posibilidades se ejecuta la misma poción de código. Observe el siguiente ejemplo:
```
  # Programa 6: Selección múltiple con Switch #
  # Clasificador de notas #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
    integer nota;
    boolean correcto <- false;
    while (not correcto)
      print "Ingrese una nota entre 0 y 10";
      get_value nota;

      if (nota >= 0 and nota <= 10)
        correcto <- tue;
      end
    end

    switch (nota)
      option 9, 10
        print "Obtienes una A";
      end

      option 8
        print "Obtienes una B";
      end

      option 7
        print "Obtienes una C";
      end

      option 6
        print "Obtienes una D";
      end

      option by_default
        print "Obtienes una F";
      end
    end
  end

```
## Funciones

```
  # Sintaxis Básica #

  # Declaración #
  function return_type identifier[type param1, type param2, ..., type paramN]
    statements;
    give_back return_type;
  end

  # Llamado #
  identifier[param1, param2, ..., paramN];
```
Las funciones en Matrox son porciones de código que se encargan de encapsular procedimintos repetitivos de código para ser utilizados posteriormente al complementar otras tareas más complejas. El propósito de la instrucción `give_back` es que el método retorna un valor al método que le ha llamado. Si no se necesita el valor de retorno el return_type de la función puede ser `void` y no es necesaria la instrucción `give_back`. Veamos el siguiente ejemplo:

```
  # Programa 7: Declaración y llamado de funciones #
  # Encontrar el mayor de tres números #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
    number num1 <- 0, num2 <- 0, num3 <- 0;
    print "Escriba tres números para identificar el mayor de ellos";
    get_value num1;
    get_value num2;
    get_value num3;
    print "El mayor de ellos es: ";
    print max[num1, num2, num3];
    give_back 0;
  end

  function number max[number num1, number num2, number num3]
    number valorMaximo <- num1;

    if (num2 > valorMaximo)
      valorMaximo <- num2;
    end

    if (num3 > valorMaximo)
      valorMaximo <- num3;
    end

    give_back valorMaximo;
  end
```
