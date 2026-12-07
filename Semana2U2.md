# Procesamiento Digital de Señales (DSP), RTOS e Interfaces Seriales en ESP32
**Asignatura:** Sistemas Digitales · Carrera de Computación (UNL)  
**Docente:** Ing. Luis Sinche Cueva  
**Temas:** Conversión Analógico-Digital (ADC), Sensor LM35, FreeRTOS y Buses de Comunicación (UART, I2C, SPI)

---

## 1. Introducción al Procesamiento Digital de Señales (DSP)
Mientras el mundo físico es **analógico** (continuo en tiempo y valor, como una rampa), el microcontrolador es **digital** (discreto, como una escalera). El DSP consiste en convertir señales físicas en listas de números para escalarlas, filtrar ruido, tomar decisiones y mostrar o enviar resultados.

### Cadena de adquisición y procesamiento
`Sensor (LM35: °C → mV)` ➔ `ADC (muestrea y cuantiza)` ➔ `Código (escala, filtra, decide)` ➔ `Salida (LED, LCD, red)`

---

## 2. Muestreo y Cuantización (ADC)

### Muestreo (Tiempo)
* **Muestra ($x[n]$):** Valor de la señal capturado en un instante específico.
* **Periodo ($T_s$) y Frecuencia ($f_s$):** $f_s = 1 / T_s$ (en $\text{Hz}$). Por ejemplo, si $T_s = 100\text{ ms}$ ($0.1\text{ s}$), entonces $f_s = 10\text{ Hz}$.
* **Teorema de Nyquist:** Para reconstruir una señal sin distorsión, se debe muestrear a más del doble de su frecuencia máxima ($f_s > 2 \cdot f_{\max}$).
* **Aliasing:** Si $f_s$ es muy baja respecto a $f_{\max}$, aparece una señal falsa de frecuencia $f_{\text{falsa}} = |f - k \cdot f_s|$. En señales lentas como la temperatura ($< 1\text{ Hz}$), muestrear a $1\text{ Hz}$ o $10\text{ Hz}$ cumple sobradamente Nyquist y ahorra energía.

### Cuantización (Amplitud)
Consiste en redondear cada muestra al escalón digital más cercano, introduciendo un error máximo de $\pm \frac{1}{2}\text{ LSB}$.
* **Resolución ($N$ bits):** Define $2^N$ niveles posibles. El **ESP32** tiene un ADC de **12 bits** ($2^{12} = 4096$ niveles, de `0` a `4095`), frente a los 10 bits ($1024$ niveles) del Arduino UNO.
* **LSB (Bit Menos Significativo):** Altura de cada escalón: $\text{LSB} = \text{Fondo de escala} / 2^N$. En el ESP32 con atenuación de $0\text{ dB}$ ($1100\text{ mV}$), $\text{LSB} \approx 0.27\text{ mV}$.
* **Resolución vs. Exactitud:** Tener escalones muy finos (alta resolución) no garantiza que el valor sea exacto si existe ruido o descalibración.

---

## 3. El ADC del ESP32 y el Sensor LM35

### Configuración del ADC en ESP32
* **ADC1 vs. ADC2:** Usar siempre canales del **ADC1** (`GPIO32` a `GPIO39`, como el `GPIO34` de solo entrada), ya que el **ADC2** deja de funcionar cuando el Wi-Fi está encendido.
* **Atenuación (Zoom del ADC):** La referencia interna del ESP32 es $\approx 1.1\text{ V}$. Se elige la atenuación más baja que cubra el voltaje máximo del sensor:

| Atenuación | Rango confiable | Uso típico |
| :--- | :--- | :--- |
| `ADC_0db` | $100\text{ a }950\text{ mV}$ | **LM35** en ambiente ($10^\circ\text{C}\text{ a }95^\circ\text{C}$) |
| `ADC_2_5db` | $100\text{ a }1250\text{ mV}$ | Señales hasta $1.25\text{ V}$ |
| `ADC_6db` | $150\text{ a }1750\text{ mV}$ | Señales hasta $1.5\text{ V}$ |
| `ADC_11db` *(defecto)* | $150\text{ a }3100\text{ mV}$ | Potenciómetros a $3.3\text{ V}$ |

* **Calibración y mitigación de ruido:** Usar `analogReadMilliVolts(pin)` para aprovechar la calibración de fábrica (*eFuse*) en lugar de `analogRead(pin)`. En hardware, añadir un condensador cerámico de **$100\text{ nF}$ ("104")** entre el pin analógico y `GND`.

### Sensor de temperatura LM35
* **Sensibilidad:** Entrega $10\text{ mV}$ por cada grado Celsius ($T = \text{mV} / 10$).
* **Conexión:** `+Vs` a **`VIN (5 V)`** (requiere mínimo $4\text{ V}$; con $3.3\text{ V}$ falla), `Vout` a **`GPIO34`** y `GND` a **`GND`**.
* **Atenuación recomendada:** Usar **`0 dB`** porque con `11 dB` (por defecto) el rango confiable empieza en $150\text{ mV}$ ($15^\circ\text{C}$), fallando en mañanas frías.

### Procesamiento en código: Escalar, Filtrar y Decidir
1. **Escalar:** Dividir entre punto flotante (`mV / 10.0`) para evitar el truncamiento de la división entera.
2. **Filtrar (Media Móvil):** Promediar las últimas $N$ muestras mediante un **búfer circular** ($y[n] = \frac{1}{N}\sum x[i]$). Suaviza el ruido pero introduce un retardo de respuesta igual a $N \times T_s$.
3. **Decidir (Histéresis):** Usar dos umbrales distintos para activar y desactivar actuadores (ej. encender ventilador/alarma a $28^\circ\text{C}$ y apagar a $26^\circ\text{C}$), evitando el parpadeo continuo por ruido.

---

## 4. FreeRTOS y Arquitectura Dual-Core en ESP32
Un **RTOS (Real-Time Operating System)** garantiza **determinismo**: las tareas críticas se ejecutan primero y dentro de un tiempo acotado, evitando los bloqueos del enfoque tradicional *superloop* (`delay()`).

### Doble núcleo del ESP32
* **Core 0 (`PRO_CPU`):** Gestiona protocolos inalámbricos (Wi-Fi, Bluetooth) y tareas del sistema.
* **Core 1 (`APP_CPU`):** Ejecuta el programa de aplicación (`setup()` y `loop()` dentro de `loopTask`).

### Primitivas de FreeRTOS
* **Tareas (`Tasks`):** Mini-programas independientes con su propia memoria de pila (*stack*) y prioridad. Se crean con `xTaskCreate()` o `xTaskCreatePinnedToCore()`, y usan `vTaskDelay()` para dormir sin bloquear otros procesos.
* **Estados de una tarea:** *Running* (en ejecución), *Ready* (lista esperando CPU), *Blocked* (esperando tiempo o evento) y *Suspended* (pausada manualmente).
* **Colas (`Queues`):** Buffers FIFO seguros (`xQueueCreate`, `xQueueSend`, `xQueueReceive`) para transferir datos entre tareas (ej. de la tarea del sensor a la tarea de la pantalla).
* **Mutex:** Semáforo de exclusión mutua (`xSemaphoreTake` / `xSemaphoreGive`) que actúa como llave para evitar que dos tareas usen simultáneamente un mismo bus (como I2C o SPI) y corrompan los datos.

---

## 5. Interfaces de Comunicación Serial: UART, I2C y SPI

### UART (Universal Asynchronous Receiver-Transmitter)
* **Funcionamiento:** Comunicación punto a punto, **asíncrona** (sin línea de reloj; sincronizada por bits *Start/Stop* y un *Baud Rate* pactado) y **full-duplex**.
* **Conexión:** Líneas cruzadas (`TX` $\leftrightarrow$ `RX`) más `GND` común obligatorio.
* **En ESP32:** Posee 3 UARTs (`UART0` en `GPIO1/3` reservado para Monitor Serie; `UART1` en `GPIO9/10` choca con memoria Flash y debe reasignarse; `UART2` en `GPIO16/17` libre para periféricos como GPS o GSM).

### I2C (Inter-Integrated Circuit)
* **Funcionamiento:** Bus compartido **síncrono** y **half-duplex** con topología *Controller/Target* (antes *Master/Slave*).
* **Líneas y Hardware:** `SDA` (datos, `GPIO21`) y `SCL` (reloj, `GPIO22`) en configuración **open-drain**, por lo que requieren **resistencias pull-up** a $V_{CC}$. Cada dispositivo se identifica con una dirección de **7 bits** (ej. `0x27`, `0x3C`, `0x68`).

### SPI (Serial Peripheral Interface)
* **Funcionamiento:** Bus compartido **síncrono** de alta velocidad (varios $\text{MHz}$) y **full-duplex**.
* **Líneas:** Comparte `SCLK` (reloj), `MOSI` (salida del controlador) y `MISO` (entrada al controlador), más un pin individual **`CS / SS` (Chip Select)** activo en bajo (`LOW`) por cada periférico conectado.
* **En ESP32:** Buses principales `VSPI` (`SCLK=18`, `MISO=19`, `MOSI=23`, `CS=5`) y `HSPI` (`14, 12, 13, 15`), ambos reasignables mediante la *GPIO Matrix*.

### Tabla comparativa de buses seriales

| Criterio | UART | I2C | SPI |
| :--- | :--- | :--- | :--- |
| **Líneas de señal** | 2 (`TX`, `RX`) | 2 (`SDA`, `SCL`) | 3 (`SCLK`, `MOSI`, `MISO`) + 1 `CS` por dispositivo |
| **Sincronización** | Asíncrona (Baud Rate) | Síncrona (`SCL`) | Síncrona (`SCLK`) |
| **Velocidad típica** | $9600\text{ a }115200\text{ bit/s}$ | $100\text{ kHz}\text{ a }400\text{ kHz}$ | $1\text{ MHz}\text{ a }20\text{ MHz}+$ |
| **Topología** | Punto a punto (2 nodos) | Bus compartido (dirección 7 bits) | Bus compartido + selección por `CS` |
| **Comunicación** | Full-duplex | Half-duplex | Full-duplex |
| **Ventaja principal** | Sencillez y depuración | Ahorro de pines GPIO | Máxima velocidad de transferencia |
| **Aplicaciones** | Monitor Serie, GPS, GSM | Sensores, LCD/OLED, RTC | Tarjetas microSD, pantallas TFT, RFID |
```[cite: 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75]

*(Nota rápida: recuerda ponerle la extensión `.md` al archivo en GitHub —por ejemplo, `Semana2u2.md`— antes de darle a **Commit changes**).*
