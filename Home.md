Welcome to the mini_proyecto wiki!
# Mini Proyecto: Higher Order Functions en Criptografía

Documentación del proyecto de **Programación Funcional y Reactiva** sobre el uso de funciones de orden superior (`Higher-Order Functions`), colecciones inmutables con `map` y manejo de excepciones con `Try` en Scala.

## Descripción del proyecto

Se implementó un motor de cifrado dinámico mediante la función de orden superior `procesarMensaje`, que recibe una cadena de texto, una clave entera y una función de transformación `(Char, Int) => Char`.

- **Cifrado César:** desplaza caracteres alfabéticos (`A-Z` y `a-z`) mediante aritmética modular en base 26.
- **Cifrado XOR:** aplica la operación lógica bit a bit `^` entre el código ASCII del carácter y la clave numérica.
- **Manejo de errores:** valida mensajes nulos o vacíos, claves inválidas y caracteres no soportados devolviendo `Try[String]`.

## Estructura del repositorio

- `scala/Main.scala`: código fuente documentado con la implementación y las pruebas.
- `img/consola.png`: captura de ejecución en consola.
- `README.md`: documentación, bloques de código, resultados y preguntas de reflexión.

## Implementación (bloques de código)

### Función de orden superior y validaciones

```scala
// Función de orden superior: recibe mensaje, clave y función de cifrado
def procesarMensaje(
    mensaje: String,
    clave: Int,
    cifrar: (Char, Int) => Char
): Try[String] = Try {
  if (mensaje == null || mensaje.isEmpty) {
    throw new IllegalArgumentException("El mensaje no puede ser nulo o vacío.")
  }

  mensaje.map(c => cifrar(c, clave))
}

```

## Estrategias de cifrado (César y XOR)

```scala

// Cifrado César, letras A-Z y a-z
  val cifradoCesar: (Char, Int) => Char = (c, k) => {
    if (!c.isLetter || !((c >= 'A' && c <= 'Z') || (c >= 'a' && c <= 'z'))) {
      throw new IllegalArgumentException(s"Carácter no soportado en César: '$c'")
    }
    if (k == 0) {
      throw new IllegalArgumentException("La clave César no puede ser 0.")
    }

    val base = if (c.isUpper) 'A' else 'a'
    val desplazamiento = ((c - base + k) % 26 + 26) % 26
    (base + desplazamiento).toChar
  }

  // Cifrado XOR usando el operador (^) sobre el código ASCII
  val cifradoXOR: (Char, Int) => Char = (c, k) => {
    if (k <= 0 || k > 255) {
      throw new IllegalArgumentException(s"Clave XOR inválida: $k (debe estar entre 1 y 255)")
    }
    (c.toInt ^ k).toChar
  }

  def imprimirResultado(etiqueta: String, resultado: Try[String]): Unit = {
    resultado match {
      case Success(texto) => println(s"$etiqueta -> $texto")
      case Failure(ex)    => println(s"$etiqueta -> Error: ${ex.getMessage}")
    }
  }

```

## Ejecución de pruebas en main

```scala

def main(args: Array[String]): Unit = {
    // 1. Caso César: "FUNCIONAL" con k = 3 y descifrado con k = -3
    val cesarCifrado = procesarMensaje("FUNCIONAL", 3, cifradoCesar)
    imprimirResultado("César cifrado (k=3)", cesarCifrado)

    cesarCifrado match {
      case Success(texto) =>
        val cesarDescifrado = procesarMensaje(texto, -3, cifradoCesar)
        imprimirResultado("César descifrado (k=-3)", cesarDescifrado)
      case Failure(ex) =>
        println(s"No se pudo descifrar César: ${ex.getMessage}")
    }

    // 2. Caso XOR: "scala" con k = 5 y segunda aplicación con k = 5
    val xorCifrado = procesarMensaje("scala", 5, cifradoXOR)
    imprimirResultado("XOR cifrado (k=5)", xorCifrado)

    xorCifrado match {
      case Success(texto) =>
        val xorRecuperado = procesarMensaje(texto, 5, cifradoXOR)
        imprimirResultado("XOR descifrado (k=5)", xorRecuperado)
      case Failure(ex) =>
        println(s"No se pudo recuperar XOR: ${ex.getMessage}")
    }

    // 3. Pruebas de manejo de errores
    imprimirResultado("Mensaje vacío", procesarMensaje("", 3, cifradoCesar))
    imprimirResultado("Mensaje nulo", procesarMensaje(null, 3, cifradoCesar))
    imprimirResultado("Carácter no soportado", procesarMensaje("HOLA_1", 3, cifradoCesar))
    imprimirResultado("Clave XOR inválida", procesarMensaje("scala", 0, cifradoXOR))
  }
}

```

## Captura de Ejecución

<img width="1917" height="500" alt="image" src="https://github.com/user-attachments/assets/e2e56ef8-d488-48e6-8d62-90bd6d08bfd9" />


