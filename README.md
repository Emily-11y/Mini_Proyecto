# Mini Proyecto: Higher Order Functions en Criptografía
**Nombre:** Emily Anahí Rivera Suscal
**Asignatura:** Programación Funcional y Reactiva
**Lenguaje:** Scala 2.13

## Objetivo

Crear un motor de cifrado que reciba **la estrategia de transformación como parámetro** (función de orden superior), implementando dos métodos (César y XOR), usando `map` sobre colecciones inmutables y manejando errores con `Try/Success/Failure`.

## Estructura

```
cifrado-hof/
├── build.sbt
├── README.md
└── src/main/scala/Main.scala
```

## Cómo ejecutar

Con **sbt**:

```bash
sbt run
```

Con **scala-cli** (sin proyecto):

```bash
scala-cli run src/main/scala/Main.scala
```

## Diseño

### Tipo de la estrategia

```scala
type FuncionCifrado = (Char, Int) => Char
```

Cualquier función que reciba un carácter y una clave y devuelva un carácter es una estrategia válida. Así el motor no sabe *cómo* se cifra; solo *aplica* la estrategia.

### Función de orden superior

```scala
def procesarMensaje(mensaje: String, clave: Int, cifrar: FuncionCifrado): Try[String] =
  Try {
    if (mensaje == null || mensaje.isEmpty) throw CifradoException("...")
    if (clave > ClaveMaxima || clave < -ClaveMaxima) throw CifradoException("...")
    mensaje.map(c => cifrar(c, clave))
  }
```

- Recibe **mensaje, clave y función de cifrado**.
- Aplica la transformación a cada carácter con `map`.
- Devuelve `Try[String]`: `Success` con el texto, o `Failure` con la excepción, sin que el programa se caiga.

### Estrategia 1: César

`E(x, k) = (pos(x) + k) mod 26`

```scala
val cesar: FuncionCifrado = (c, k) => { ... ((pos + k) % 26 + 26) % 26 ... }
```

- Funciona con letras `A-Z` y `a-z` (conserva mayúsculas/minúsculas).
- El `% 26 + 26) % 26` asegura un módulo positivo, así las claves negativas (descifrado) funcionan.
- Cualquier otro carácter lanza `CifradoException` (carácter no soportado).

### Estrategia 2: XOR

`E(x, k) = ASCII(x) ⊕ k`

```scala
val xor: FuncionCifrado = (c, k) => { ... (c.toInt ^ k).toChar }
```

- Usa el operador `^` a nivel de bits.
- Solo acepta caracteres ASCII (0–127) y claves de 0 a 127 para que el resultado siga siendo ASCII.

### Manejo de errores

| Situación | Dónde se detecta | Resultado |
|---|---|---|
| Mensaje nulo o vacío | `procesarMensaje` | `Failure(CifradoException)` |
| Clave excesivamente grande (`|k| > 1000`) | `procesarMensaje` | `Failure(CifradoException)` |
| Clave inválida para XOR (fuera de 0–127) | `xor` | `Failure(CifradoException)` |
| Carácter no soportado (espacio, `!`, `ñ`...) | `cesar` / `xor` | `Failure(CifradoException)` |

## Resultados

### Ejemplos del enunciado

| Caso | Entrada | Clave | Resultado |
|---|---|---|---|
| César | `AD` | 1 | `BE` |
| XOR | `scala` | 5 | `vfdid` |

### Caso César

| Operación | Entrada | Clave | Resultado |
|---|---|---|---|
| Cifrar | `FUNCIONAL` | 3 | `IXQFLRQDO` |
| Descifrar | `IXQFLRQDO` | -3 | `FUNCIONAL` |

Detalle: F→I, U→X, N→Q, C→F, I→L, O→R, N→Q, A→D, L→O.

### Caso XOR

| Carácter | ASCII | XOR 5 | Resultado ASCII | Cifrado |
|---|---|---|---|---|
| s | 115 | 115 ⊕ 5 | 118 | v |
| c | 99 | 99 ⊕ 5 | 102 | f |
| a | 97 | 97 ⊕ 5 | 100 | d |
| l | 108 | 108 ⊕ 5 | 105 | i |
| a | 97 | 97 ⊕ 5 | 100 | d |

- Cifrar `scala` con k=5 → `vfdid`
- Aplicar de nuevo XOR con k=5 sobre `vfdid` → `scala` (se recupera el original)

### Pruebas de fallo (capturadas con `Try`)

| Prueba | Mensaje de error |
|---|---|
| Mensaje vacío | El mensaje no puede ser nulo ni vacío |
| Mensaje nulo | El mensaje no puede ser nulo ni vacío |
| César con clave 99999 | Clave inválida: 99999 (rango permitido: -1000 a 1000) |
| XOR con clave 200 | Clave inválida para XOR (debe estar entre 0 y 127): 200 |
| XOR con clave -1 | Clave inválida para XOR (debe estar entre 0 y 127): -1 |
| César con `HOLA MUNDO!` | Carácter no soportado por César: ' ' |
| XOR con `año` | Carácter no soportado por XOR (no ASCII): 'ñ' |

## Preguntas para reflexionar

**1. ¿Por qué XOR es su propia inversa, mientras que César requiere invertir el signo de la clave?**
Porque XOR cumple `(a ⊕ k) ⊕ k = a`: cada bit se invierte si el bit de la clave es 1, y volver a aplicar la misma clave lo invierte de nuevo, dejándolo como estaba. César, en cambio, *suma* un desplazamiento; para deshacer una suma hay que *restar*, es decir, usar `-k`.

**2. ¿Qué ventajas ofrece `map` sobre un `for` tradicional?**
- Es **declarativo**: dice *qué* se hace con cada elemento, no *cómo* recorrerlo.
- No hay variables mutables ni índices, lo que evita errores típicos (off-by-one, acumuladores mal inicializados).
- Es **inmutable**: devuelve una colección nueva y no modifica la original.
- Es más corto, legible y fácil de componer con otras operaciones.

**3. ¿Cómo ayuda el tipado estático a prevenir errores al pasar funciones como argumentos?**
El tipo `(Char, Int) => Char` obliga a que cualquier función pasada tenga exactamente esa forma. Si se pasa una función con otros parámetros o que devuelve otro tipo, el compilador falla **antes de ejecutar**, en lugar de descubrir el error en tiempo de ejecución.

## Conclusiones

- Las funciones de orden superior permiten separar el *motor* (recorrer y manejar errores) de la *estrategia* (cómo se transforma cada carácter), y cambiar de algoritmo sin tocar el motor.
- `Try` convierte las excepciones en valores, haciendo el manejo de errores explícito y seguro.
