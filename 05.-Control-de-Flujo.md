Lunfardo ofrece estructuras de control que permiten dirigir la ejecución del código de manera clara y concisa.

## Condicionales

La estructura condicional en Lunfardo utiliza las palabras clave `si`, `osi`, `sino` y finaliza con `chau`. Permite ejecutar bloques de código en función del resultado de una o varias condiciones.

> [!NOTE]
> Los corchetes `[]` denotan que la expresión condicional es opcional. Es perfectamente válido para Lunfardo no escribir `osi` o `sino`, pero **siempre** una bloque condicional debe empezar con `si`

### Sintaxis

```text
si <condicion> entonces
    <sentencia>
[osi <condicion> entonces
    <sentencia>]
[sino
    <sentencia>]
chau
```

#### Ejemplo 1: Comparación simple
```text
si a > b entonces
    matear("a es mayor a b")
osi a < b entonces
    matear("a es menor a b")
sino
    matear("a es igual a b")
chau
```

#### Ejemplo 2: Uso de operadores lógicos
```text
si (edad >= 16) y (tiene_identificacion == posta) entonces
    matear("Podés votar.")
sino
    matear("No cumplís con los requisitos.")
chau
```

#### Ejemplo 3: Condicional anidado
```text
si temperatura > 30 entonces
    matear("Hace mucho calor")
    si humedad > 70 entonces
        matear("Y además está húmedo")
    chau
sino
    matear("El clima es agradable")
chau
```

## Bucle `para`

El bucle `para` permite iterar desde un valor inicial hasta un valor final, con un incremento opcional (por defecto es 1).

### Sintaxis

```text
para <identificador> = <Numero> hasta <Numero> [entre <Numero>] entonces
    <sentencia>
chau
```

#### Ejemplo 1: Iteración con incremento de 1
```text
para i = 0 hasta 5 entonces
    matear("Valor: " + chamu(i))
chau
```

```text
# Output
Valor: 0
Valor: 1
Valor: 2
Valor: 3
Valor: 4
```

#### Ejemplo 2: Iteración con incremento personalizado
```text
para j = 0 hasta 10 entre 2 entonces
    matear("Contador: " + chamu(j))
chau
```

```text
# Output
Contador: 0
Contador: 2
Contador: 4
Contador: 6
Contador: 8
```

#### Ejemplo 3: Condicional anidado
```text
para k = 10 hasta 0 entre -1 entonces
    matear("Descendente: " + chamu(k))
chau
```

```text
# Output
Descendente: 10
Descendente: 9
Descendente: 8
Descendente: 7
Descendente: 6
Descendente: 5
Descendente: 4
Descendente: 3
Descendente: 2
Descendente: 1
```

## Bucle `mientras`

El bucle `mientras` ejecuta un bloque de código mientras una condición se mantenga verdadera.

### Sintaxis

```text
mientras <condicion> entonces
    <sentencia>
chau
```

#### Ejemplo 1: Contador creciente

```text
poneleque i = 0
mientras i < 5 entonces
    matear("Iteración: " + chamu(i))
    poneleque i = i + 1
chau
```

```text
# Output
Iteracion: 0
Iteracion: 1
Iteracion: 2
Iteracion: 3
Iteracion: 4
```

#### Ejemplo 2: Validación de entrada del usuario

```text
poneleque respuesta = morfar("Ingresa 'si' para continuar: ")
mientras respuesta != "si" entonces
    matear("No es la respuesta correcta, intentalo de nuevo.")
    poneleque respuesta = morfar("Ingresa 'si' para continuar: ")
chau
matear("Correcto!")
```

```text
# Output
Ingresa 'si' para continuar: no
No es la respuesta correcta, intentalo de nuevo.
Ingresa 'si' para continuar: asdasdas
No es la respuesta correcta, intentalo de nuevo.
Ingresa 'si' para continuar: si
Correcto!
```