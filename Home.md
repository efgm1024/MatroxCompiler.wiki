![Logo](http://res.cloudinary.com/dodpsiyv0/image/upload/c_scale,w_250/v1424639316/matrox-hd_tnwkun.png)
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
      print "Hola Mundo Loco"
      giveback 0
  end
  # Fin función main #
```

## Comentarios
Un texto comentado tiene la forma `# Some text #`. Los programadores insertan comentarios para documentar los programas y mejorar su legibilidad. Los comentarios son ignorados por el compilador.

## Tipos
Los tipos primitivos que Matrox puede administrar son `integer`, `boolean`, `character`, `number` y `string`.
```
  # Programa 2: Tipos en Matrox #

  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
      integer test_int <- 10
      character test_char <- \c\
      boolean test_bool <- true
      number test_number <- 10.10
      string test_string <- "Hola Mundo"
  end
```
* Los identificadores pueden inicial con `_`. `$`, o una letra, luego pueden contener letras, números o `_`.
* Los caracteres van encerrados dentro de `\ \`.
* Los booleanos pueden ser tener uno de los dos valores permitidos. `true` o `false`.
* Las cadenas estan delimitadas por `" "`. 

## Instrucciones de control
### Condicional
```
  # Programa 3: Condicionales #
  
  # La función main empieza la ejecución de una aplicación en Matrox #
  function integer main[]
      
  end
```
### While
### For
### Switch
## Funciones