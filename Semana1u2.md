# Manejo de Pantallas LCD 16x2 con ESP32
**Asignatura:** Sistemas Digitales · Carrera de Computación (UNL)  
**Docente:** Ing. Luis Sinche Cueva  
**Tema:** Semana 5 — Cómo el ESP32 muestra información sin computadora (práctica previa al monitor de temperatura con LM35)

---

## 1. Arquitectura y funcionamiento de la pantalla LCD 16x2
Una pantalla LCD 16x2 permite visualizar datos directamente desde el microcontrolador sin depender del Monitor Serie ni de una computadora.

* **Distribución física:** Cuenta con **16 columnas** (índices `0` a `15`) y **2 filas** (`0` arriba y `1` abajo), sumando **32 casillas** en total. Cada posición se referencia como `(columna, fila)`, desde `(0,0)` hasta `(15,1)`.
* **Matriz de puntos:** Cada casilla está compuesta por una matriz de **5 × 8 puntos** (40 puntos). Las primeras 7 filas dibujan el carácter y la última fila suele reservarse para el cursor.
* **Controlador HD44780:** El ESP32 no enciende píxel por píxel; envía códigos numéricos en **ASCII** (por ejemplo, `'A'` = `65` / `0100 0001`, `'0'` = `48`, `'5'` = `53`) y el controlador HD44780 se encarga de trazar el carácter.

### Memorias internas del HD44780
| Memoria | Función | Analogía |
| :--- | :--- | :--- |
| **CGROM** | Almacena las formas de los caracteres grabadas de fábrica. | Libro de caligrafía |
| **DDRAM** | Guarda el código del carácter asignado a cada casilla visible. | Tablero con las letras puestas |
| **CGRAM** | Permite definir hasta **8 caracteres personalizados** (índices `0` a `7`). | Hojas en blanco para dibujos propios |

---

## 2. Conexión directa (16 pines) vs. Módulo I2C

### Conexión directa y modo de 4 bits
La pantalla posee 16 pines divididos en alimentación (`VSS`, `VDD`), contraste (`VO` mediante potenciómetro), control (`RS`, `R/W`, `E`), datos (`D0`–`D7`) y luz de fondo (`A`, `K`).
* **RS (Register Select):** `RS = 0` indica que se envía un **comando** (ej. borrar pantalla); `RS = 1` indica un **dato** (carácter a imprimir).
* **R/W (Read/Write):** Se conecta fijo a `GND` porque el ESP32 solo escribe en la pantalla.
* **E (Enable):** Funciona como botón de envío; el controlador lee los datos en el flanco de bajada de `E`.
* **Modo 4 bits:** Para ahorrar pines, cada byte se divide en dos mitades (*nibbles*) enviadas por `D4`–`D7`, dejando libres `D0`–`D3`. Aun así, consume **6 pines GPIO**, ~12 cables y requiere un potenciómetro externo.

### Módulo I2C (PCF8574)
Actúa como un expansor de E/S e intérprete entre el ESP32 y el controlador HD44780, reduciendo el cableado a **4 cables**:
* **GND** → `GND`
* **VCC** → `VIN (5 V)`
* **SDA (Datos)** → `GPIO21`
* **SCL (Reloj)** → `GPIO22`

> **Notas prácticas de hardware:**
> * **Direcciones I2C:** Comúnmente `0x27` (chip PCF8574T) o `0x3F` (chip PCF8574AT). Si se desconoce, se utiliza un código *Escáner I2C*.
> * **Contraste:** Se ajusta directamente desde el potenciómetro (tornillo azul) integrado en el módulo.
> * **Compatibilidad lógica (3.3 V vs 5 V):** Aunque lo ideal es usar un conversor de nivel lógico, la corriente que retorna por las resistencias *pull-up* a 5 V es mínima ($\approx 0.2\text{ mA}$), por lo que la conexión directa es funcional y aceptable en el curso.

### Tabla comparativa
| Característica | Conexión directa | Módulo I2C |
| :--- | :--- | :--- |
| **Pines del ESP32** | 6 pines GPIO | 2 pines (`GPIO21`, `GPIO22`) |
| **Cables totales** | ~12 + potenciómetro | 4 cables |
| **Ajuste de contraste** | Potenciómetro externo | Tornillo en el módulo |
| **Velocidad** | Más rápida | Suficiente para texto |
| **Simulación en Wokwi** | Sí | Sí |

---

## 3. Programación y buenas prácticas (`LiquidCrystal_I2C`)
Se utiliza la librería **LiquidCrystal I2C** (de Frank de Brabander) en Arduino IDE (puede mostrarse una advertencia de compatibilidad con ESP32, la cual se ignora).

### Funciones principales
* `LiquidCrystal_I2C lcd(0x27, 16, 2);` — Instancia el objeto indicando dirección I2C, columnas y filas.
* `lcd.init();` — Inicializa el controlador HD44780 en modo 4 bits.
* `lcd.backlight();` / `lcd.noBacklight();` — Enciende o apaga el LED de retroiluminación.
* `lcd.setCursor(col, fila);` — Posiciona el cursor (indexado desde `0`).
* `lcd.print("texto");` — Imprime cadenas de texto o valores numéricos.
* `lcd.clear();` — Borra toda la pantalla (operación lenta, tarda $\approx 2\text{ ms}$).

### Optimización, caracteres propios y sostenibilidad
1. **Planificación fijo vs. variable:** Las etiquetas estáticas (ej. `"Temp:"`, `"Alarma:"`) se imprimen una sola vez en `setup()`. En `loop()` solo se actualiza la posición exacta de los datos cambiantes.
2. **Evitar parpadeo y "restos":** No usar `lcd.clear()` en cada iteración del `loop()`. Para evitar que queden dígitos residuales al pasar de un número largo a uno corto (ej. de `25.10` a `9.5` viéndose `9.510`), se debe sobrescribir la casilla rellenando con espacios en blanco (ancho fijo).
3. **Caracteres personalizados (`CGRAM`):** Se diseñan arreglos de 8 bytes (5 bits por fila) para crear símbolos como el grado (`°`), se registran con `lcd.createChar(indice, arreglo)` y se imprimen con `lcd.write(indice)`.
4. **Eficiencia energética:** El LED de fondo es el componente de mayor consumo. Se recomienda mantenerlo apagado con `lcd.noBacklight()` y encenderlo únicamente ante eventos de alarma o al presionar un pulsador.
