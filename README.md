# Calculator (Java Swing)

Calculadora de escritorio inspirada en el diseño de la app de iOS, construida con Java Swing.
![Captura de la calculadora](imagenes/Calculator%20preview.png)

## Características

- Operaciones básicas: suma, resta, multiplicación y división.
- Funciones adicionales:
  - `AC` — limpia todo y reinicia la pantalla.
  - `+/-` — invierte el signo del número mostrado.
  - `%` — convierte el número mostrado a porcentaje (÷100).
  - `√` — raíz cuadrada del número mostrado.
  - `.` — permite ingresar números decimales.
- Manejo de errores:
  - División por cero muestra `Error`.
  - Raíz cuadrada de un número negativo muestra `Error`.
  - Al presionar cualquier botón (excepto `AC`) tras un `Error`, la calculadora se reinicia automáticamente.
- Resultados sin decimales innecesarios (por ejemplo, `4.0` se muestra como `4`).
- Interfaz con esquema de colores similar al de la calculadora de iOS (grises oscuros, botones de operador en naranja, botones superiores en gris claro).

## Requisitos

- Java JDK 8 o superior.

## Estructura del proyecto

```
.
├── App.java
└── Calculator.java
```

- `Calculator.java`: contiene toda la interfaz gráfica y la lógica de la calculadora.
- `App.java`: punto de entrada de la aplicación, contiene el método `main` que instancia `Calculator`.

```java
public class App {
    public static void main(String[] args) throws Exception {
        System.out.println("Iniciando Calculadora...");
        Calculator calculator = new Calculator();
    }
}
```

## Cómo ejecutar

1. Compila los archivos fuente:

   ```bash
   javac App.java Calculator.java
   ```

2. Ejecuta la aplicación:

   ```bash
   java App
   ```

Al iniciar, se imprimirá el mensaje `Iniciando Calculadora...` en la consola y se abrirá la ventana de la calculadora.

## Diseño de la interfaz

- **Panel de pantalla (`displayPanel`)**: ubicado en la parte superior (`BorderLayout.NORTH`), muestra el valor actual en blanco sobre fondo negro, alineado a la derecha.
- **Panel de botones (`buttonsPanel`)**: cuadrícula de 5 filas × 4 columnas (`GridLayout(5, 4)`) con los 20 botones de la calculadora.
- **Colores de botones**:
  - Superiores (`AC`, `+/-`, `%`): gris claro.
  - Operadores (`÷`, `×`, `-`, `+`, `=`): naranja.
  - Dígitos y demás (`0-9`, `.`, `√`): gris oscuro.

## Lógica de cálculo

La calculadora usa tres variables de estado:

- `A`: primer operando.
- `operator`: operador seleccionado (`+`, `-`, `×`, `÷`).
- `B`: segundo operando (se toma del valor en pantalla al presionar `=`).

Al presionar `=`, se realiza la operación correspondiente sobre `A` y `B`, se muestra el resultado y se reinician las variables de estado con `clearAll()`.
