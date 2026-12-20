# 📡 SP32-Config — Llave de morse con ESP32 + OLED

Un ESP32 con una pantallita OLED de 128x32 que se maneja **en código morse**
con un botón. Cada letra de la A a la Z puede correr su propio programita en
Python (juegos, melodías, dibujos), y por WiFi recibe texto, imágenes y GIFs
desde un panel web que se abre en la PC o en el celu.

La idea de fondo: el ESP32 es "tonto" a propósito. Lo pesado (convertir
imágenes, dithering, partir GIFs en frames) lo hace el navegador o la PC, y
la placa solo recibe frames de 512 bytes y los dibuja.

---

## ✨ Qué hace

- ⌨️ **Escribir en morse** con un botón (o con una plaquita de 2 botones), con
  bip en el parlantito mientras tocamos.
- 🔤 **Comandos de una letra**: W prende el WiFi, B el Bluetooth, y el resto de
  las letras corre el código Python que les guardemos.
- 🌐 **Panel web** (`pc/index.html`) para mandar texto, imágenes y GIFs, y para
  editar el código de cada letra desde la PC o el celu.
- 📶 **WiFi de casa o WiFi propio**: si no hay router, la placa arma su propia
  red (`Morse-ESP32`) y sirve el panel en `http://192.168.4.1`.
- 😴 **Ahorro**: arranca dormida, apaga la pantalla a los 3 min y se duerme
  del todo a los 10 min sin uso.

---

## 🔌 Hardware

| Pieza | Detalle |
|---|---|
| **Placa** | ESP32-WROOM-32 (tipo NodeMCU / DevKit, ESP-32S), 4 MB de flash |
| **Pantalla** | OLED 0.96", **128x32 px**, SSD1306 por I2C (dirección `0x3C`) |
| **Botón de morse** | Pulsador externo en **GPIO 4** (o el BOOT de la placa, GPIO 0) |
| **Plaquita de 2 botones** *(opcional)* | Reciclada, con SW1, SW2 y un LED |
| **Parlantito** *(opcional)* | JST, ~8 Ω / 0.5 W, con **resistencia en serie de 100–220 Ω** |
| **Protoboard + jumpers** | Todo sin soldar |

### 🗺️ Pines

Usamos nuestra propia numeración de la placa (está dibujada en
[`docs/pines.html`](docs/pines.html)): placa con el **USB arriba**, pines
contados desde el USB del 1 al 19, **I** = fila izquierda, **D** = derecha.

| Qué | Pin de la placa | GPIO | Variable en `config.py` |
|---|---|---|---|
| OLED SDA | I14 | 21 | fijo en `main.py` |
| OLED SCL | I17 | 22 | fijo en `main.py` |
| OLED GND / VCC | I19 / D19 | GND / 3.3V | — |
| Botón de morse | I7 (+ GND en D6) | 4 | `BUTTON_PIN` |
| Plaquita: SW1 (otra llave de morse) | D10 | 26 | `PIN_LLAVE2` |
| Plaquita: SW2 (volver al inicio) | D8 | 14 | `PIN_INICIO` |
| Plaquita: masa (el firmware la pone en 0 V) | D9 | 27 | `PIN_MASA_PLAQUITA` |
| Plaquita: LED | D5 | 13 | `PIN_LED` |
| Parlantito (con resistencia) | D11 (+ GND en I13) | 25 | `PIN_PARLANTE` |

```
OLED VCC -> 3.3V        OLED SDA -> GPIO 21
OLED GND -> GND         OLED SCL -> GPIO 22     (I2C a 400 kHz)

GPIO 25 --[100-220 Ω]-- parlante -- GND
```

> ⚠️ **Siempre 128x32, nunca 64.** Con 128x64 la imagen se ve cortada y
> apilada. Si algún día cambiamos de pantalla, hay que tocar `main.py` y el
> panel web a la vez.

> ⚠️ **GPIO 6 a 11 no se usan**: van a la flash interna. GPIO 1 y 3 son el USB
> (Thonny). Los pines del ADC2 no leen voltajes con el WiFi prendido (como
> pines digitales andan bien).

> 🔊 La resistencia del parlante **no se saltea**: sin ella el parlante le pide
> al pin mucha más corriente de la que aguanta. El paso a paso en la
> protoboard está en [`docs/parlantito.html`](docs/parlantito.html).

---

## 💻 Software

| Dónde | Qué | Para qué |
|---|---|---|
| ESP32 | **MicroPython v1.28.0** | Firmware base de la placa |
| ESP32 | `lib/ssd1306.py` | Driver de la pantalla (ya venía instalado) |
| ESP32 | `main.py`, `config.py`, `imagenes.py` | Nuestro firmware |
| PC | **Thonny** | Subir archivos al ESP32 y usar la consola (REPL) |
| PC | **VS Code** | Editar el código |
| PC | Chrome o Edge | Abrir el panel web (no necesita Python) |
| PC | Python + `pyserial` *(opcional)* | Solo para `pc/probador.py` |

---

## 🗂️ Estructura del repo

```
SP32-Config/
├── esp32/                  -> va a la placa
│   ├── main.py             firmware: morse, comandos, WiFi, servidor HTTP y TCP
│   ├── imagenes.py         IMAGEN_X (512 bytes) que muestra la letra X
│   └── config.example.py   plantilla: copiar como config.py y completar
├── letras/                 respaldo de los códigos de cada letra (C, D, G, J, K, L, N, P, R, S)
├── pc/
│   ├── index.html          panel web: doble clic y listo
│   └── probador.py         ¿la PC ve el ESP32 por USB?
├── docs/
│   ├── pines.html          mapa de pines I1–I19 / D1–D19
│   └── parlantito.html     cómo conectar el parlante en la protoboard
├── pruebas/                scripts sueltos para correr desde Thonny (01 a 08)
└── .gitignore              ignora config.py (tiene la clave del WiFi)
```

Y así queda **en la placa**:

```
/
├── boot.py          el de fábrica (no tocar)
├── main.py
├── config.py
├── imagenes.py
├── index.html       opcional: copia de pc/index.html para usar el panel desde el celu
├── lib/ssd1306.py
└── letras/          lo crea el firmware: <L>.py, titulos.json y bloqueadas.txt
```

---

## 🚀 Instalación (primera vez)

1. **MicroPython**: la placa tiene que tener MicroPython v1.28.0 y
   `lib/ssd1306.py`. Lo chequeamos con `pruebas/01_chequeo_driver.py`.
2. **Cableado**: conectamos la pantalla y el botón (tabla de pines de arriba).
   Con `pruebas/02_hola_pantalla.py` tendríamos que ver `['0x3c']` en la
   consola y texto en la OLED.
3. **Config**: copiamos `esp32/config.example.py` como `config.py` y
   completamos el WiFi (solo 2.4 GHz) y una `SHARED_SECRET` propia.
4. **Subir a la placa** con Thonny (intérprete **MicroPython (ESP32)**, abajo a
   la derecha):
   1. **Ctrl+C** en la consola para frenar el `main.py` que esté corriendo.
      Si dice "busy", usamos el **modo edición** (ver abajo).
   2. *Guardar como → MicroPython device*: `config.py`, después
      `imagenes.py` y **al final `main.py`**.
   3. *(Opcional)* Panel **Archivos** → `pc/index.html` → clic derecho →
      **Subir a /**, para abrir el panel desde el celu.
5. Reiniciamos con **EN** y **no** tocamos el botón en los 2 segundos del
   cartel. Un toque al botón → "Bienvenido!", y en la consola sale
   `Despierto, esperando morse`. 🎉

### 🛠️ Modo edición

Al reiniciar, la pantalla dice **"BOOT = editar (2 segundos)"**. Si tocamos el
botón de morse (`BUTTON_PIN`) en esos 2 segundos, `main()` no corre y Thonny
puede usar la placa sin "Device is busy". Un reset normal lo vuelve a la
normalidad.

> ⚠️ No hay que tener **BOOT (GPIO 0)** apretado *en el momento* del reset:
> así la placa entra en modo bootloader. Soltamos EN primero y *después*
> tocamos el botón.

---

## 🔘 Cómo se usa: morse

| Situación | Qué hacemos | Qué pasa |
|---|---|---|
| Dormida | Un toque | **Despierta**: "Bienvenido! / Que necesita?" |
| Despierta | Toque corto (< 250 ms) / largo | Punto (`.`) / raya (`-`) |
| Despierta | Pausa de 0,6 s | Se cierra la letra |
| Despierta | Pausa de 1,2 s | Se cierra la palabra |
| Despierta | **Mantener 2 s** | **Duerme**: apaga WiFi, Bluetooth y pantalla |
| Pantalla apagada | Un toque | Prende la pantalla (ese toque no escribe) |

Con la plaquita: **SW1** es otra llave de morse (igual que el botón) y **SW2**
vuelve al inicio (borra el texto, sale de la escritura libre y corta el
código que esté corriendo). Su LED se prende mientras tocamos. Cualquier
botón despierta la placa.

Abajo a la derecha de la pantalla: **W** = WiFi de casa, **A** = WiFi propio,
**B** = Bluetooth prendido, **M** = escritura libre.

### Comandos

Una palabra de **una sola letra** es un comando. Si la letra está dentro de
una palabra ("BOX"), queda como texto.

| Letra | Morse | Qué hace |
|---|---|---|
| **W** 🔒 | `.--` | Prende/apaga el WiFi (ver abajo) |
| **B** 🔒 | `-...` | Prende/apaga el Bluetooth |
| **X** | `-..-` | De fábrica: muestra `IMAGEN_X` 3 segundos |
| **M** | `--` | De fábrica: **escritura libre**, sin comandos. Sale con 7 puntos o más seguidos |
| **H** | `....` | De fábrica: **ayuda**, la lista de letras con su título deslizándose |
| **El resto** | | El código Python que le guardemos desde el panel |

W y B son fijas: sin la W no habría forma de prender el WiFi para arreglar
nada desde el panel.

### 📶 WiFi de casa o WiFi propio

Al mandar **W**, la pantalla pregunta durante 2,5 segundos:

- **Sin tocar nada** 👉 se conecta al WiFi de casa (`WIFI_SSID`) y muestra la IP.
- **Manteniendo la llave** 👉 crea su propia red **Morse-ESP32** (clave
  **morse1234**, se cambian con `AP_SSID` / `AP_PASS`). El panel queda en
  **`http://192.168.4.1`**. Anda en cualquier lado, sin router.
- Si elegimos casa pero **no la encuentra**, crea el WiFi propio sola.

---

## 🔤 Letras programables

Desde el panel web, en **🔤 Letras**: tocamos una letra, pegamos el código y
**Guardar** (queda en la placa en `/letras/<L>.py`). **▶ Probar** lo corre sin
guardarlo y **Borrar** la vuelve a lo de fábrica. Cada letra puede tener un
**título** de hasta 10 letras (sin acentos, la pantalla no los tiene) y un
**🔐 candado** para no pisarla sin querer.

> 📦 **Códigos de más de 2000 caracteres** (como el dino de la J) no viajan por
> el panel. Se suben con Thonny: *Guardar como → MicroPython device →*
> carpeta `letras` → `J.py`.

El código de cada letra tiene a mano estos ayudantes:

```python
mostrar("Hola", "mundo")   # texto en pantalla (hasta 3 renglones)
mostrar_grande("7")        # texto gigante y centrado
deslizar("Hola!")          # cartel que cruza la pantalla
tono(440, 300)             # nota en Hz durante 300 ms
sonar(440) / callar()      # sonido que no frena el código
esperar(1000)              # espera en ms; SW2 corta el código
esperar_toques(30000)      # espera toques: devuelve "...", "-", o "" si no tocamos
llave()                    # True mientras tocamos (sin esperar: para juegos)
led(True) / led(False)     # LED de la plaquita
azar(1, 6)                 # número al azar (hardware + tiempo de los toques)
imagen()                   # muestra la imagen X
escritura_libre()          # entra a escritura libre
ayuda()                    # lista de letras con su título
oled, Pin, time            # para cosas más avanzadas
```

Si el código tira un error, la placa no se cuelga: lo muestra en pantalla y en
el panel. Si queda en un loop, **SW2** lo corta (siempre que use `esperar`).

Un ejemplo, la **L** (`letras/L.py`):

```python
mostrar("Luz!", "10 segundos")
led(True)
tono(880, 150)
esperar(10000)
led(False)
tono(440, 150)
mostrar("Chau luz")
```

### Las que ya armamos (`letras/`)

| Letra | Título | Qué hace |
|---|---|---|
| **C** | Cruzada | Castillo y pueblo minimalistas con el Dies Irae |
| **D** | Dado | Puntos = número entre 1 y la cantidad de puntos; raya = SI o NO |
| **G** | Gato | Una imagen 128x32 de un gato estirándose, guardada en base64 |
| **J** | Dino | El dinosaurio de Chrome: tocar = saltar, con récord guardado |
| **K** | Funkytown | El riff con FUNKY / TOWN gigante y el LED al ritmo |
| **L** | Luz | Prende el LED 10 segundos |
| **N** | Notas | DO RE MI FA SOL LA SI DO, con cada nota y sus Hz |
| **P** | Marcha | La marcha peronista con dibujo y carteles |
| **R** | Rocky | Un corredorcito sube la escalera con el tema de Rocky |
| **S** | Star Wars | Un caza TIE hacia la Estrella de la Muerte con la Marcha Imperial |

---

## 🌐 Panel web (`pc/index.html`)

Un solo HTML: **doble clic** y se abre. La conversión a 128x32 en blanco y
negro (con dithering) la hace el navegador, y manda los frames al ESP32 por
HTTP (puerto 80).

1. Despertamos la placa y mandamos **W** → anotamos la IP.
2. Abrimos `pc/index.html` (Chrome o Edge), ponemos **IP** y **clave**
   (`SHARED_SECRET`). Quedan guardadas en el navegador.
3. Si Chrome pregunta por **dispositivos de la red local**, decimos que sí.

Qué tiene: indicador verde/rojo de conexión, vista previa de la OLED, el texto
que venimos escribiendo en morse, **texto** (centrado o deslizante, 3 tamaños,
negativo), **imagen o GIF** (entera o recortada, dithering, negativo, GIF en
loop), los comandos, **Reiniciar**, **Detener** y el editor de **🔤 Letras**.

📱 **Desde el celu**: si subimos `index.html` a la placa, entramos a
`http://<IP del ESP32>` (o `http://192.168.4.1` con el WiFi propio) y la IP
se completa sola. En iPhone los GIF se ven como imagen fija.

### Rutas HTTP del ESP32

Todas menos `/estado` piden `?clave=SHARED_SECRET`.

| Ruta | Método | Qué hace |
|---|---|---|
| `/` | GET | Sirve el `index.html` guardado en la placa |
| `/estado` | GET | JSON con wifi, bluetooth, texto, escritura libre, pantalla y comandos |
| `/frame` | POST | Cuerpo de 512 bytes (`MONO_VLSB`): lo dibuja |
| `/comando?letra=B` | POST | Corre esa letra, igual que en morse |
| `/letras` | GET | Lista A–Z: morse, título, si es fija, bloqueada o tiene código |
| `/codigo?l=A` | GET | El código de una letra (si pasa de 2000 caracteres, solo avisa) |
| `/letra?l=A` | POST | Guarda el código (cuerpo = Python, hasta 2000 caracteres; vacío = borrar) |
| `/titulo?l=A&t=Luz` | POST | Título de la letra (hasta 10 letras) |
| `/bloquear?l=A&si=1` | POST | Bloquea (`si=1`) o desbloquea (`si=0`) |
| `/probar` | POST | Corre el Python del cuerpo sin guardarlo y devuelve el error, si hubo |
| `/reset` | POST | Reinicia la placa |

### Protocolo TCP (puerto 8888)

Lo usa la webapp vieja con Flask (vive solo en la PC, carpeta `visual/`).
Una conexión por mensaje, con una cabecera terminada en `\n`:

| Cabecera | Qué hace | Datos que siguen |
|---|---|---|
| `clave:FRAME\n` | Dibuja un frame | **512 bytes** `MONO_VLSB` |
| `clave:RESET\n` | Reinicia la placa | Nada |
| `clave\n` | Formato viejo, igual que `FRAME` | 512 bytes |
| *(conexión vacía)* | Ping de `/status`, se ignora | — |

**`MONO_VLSB` en dos líneas:** la pantalla son 4 "páginas" de 8 px de alto;
cada byte es una columna de 8 px de una página (bit 0 = pixel de arriba).
`128 columnas x 4 páginas = 512 bytes`. Herramientas tipo *image2cpp*
exportan en este formato (vertical, 1 bit por pixel).

---

## ⚙️ Configuración (`config.py`)

| Variable | Default | Qué es |
|---|---|---|
| `WIFI_SSID` / `WIFI_PASS` | — | La red WiFi de casa (2.4 GHz) |
| `SHARED_SECRET` | `cambiame123` | Clave del panel y del TCP. **¡Cambiarla!** |
| `HTTP_PORT` | 80 | Puerto del panel web |
| `ESP_FRAME_PORT` | 8888 | Puerto TCP de la webapp vieja |
| `AP_SSID` / `AP_PASS` | `Morse-ESP32` / `morse1234` | WiFi propio (clave de 8 caracteres o más) |
| `BUTTON_PIN` | 4 | Botón de morse (0 = BOOT de la placa) |
| `SCREEN_TIMEOUT_MS` | 3 min | Sin uso → apaga la pantalla (el WiFi sigue) |
| `IDLE_TIMEOUT_MS` | 10 min | Sin actividad → se duerme del todo |
| `PIN_LLAVE2` / `PIN_INICIO` / `PIN_MASA_PLAQUITA` / `PIN_LED` | 26 / 14 / 27 / 13 | Plaquita de 2 botones (`None` = no usarla) |
| `PIN_PARLANTE` | 25 | Parlantito (`None` = sin sonido) |
| `TONO_MORSE` | 700 | Hz del bip mientras tocamos |
| `VOLUMEN` | 50 | 1 a 50 (% del ciclo de PWM) |

> 💡 La IP puede cambiar si el router la reasigna: conviene **reservarla** en
> el router (reserva DHCP).

---

## 🧪 Pruebas sueltas (`pruebas/`)

Se corren con **Run (F5)** en Thonny **sin guardarlas en la placa** (corren en
RAM; al reiniciar vuelve el `main.py`). Antes, Ctrl+C para frenar `main.py`.

| Script | Qué prueba | Qué tendríamos que ver |
|---|---|---|
| `01_chequeo_driver.py` | Que esté el driver `ssd1306` | `/lib/ssd1306.py` en la consola |
| `02_hola_pantalla.py` | Cableado I2C + pantalla | `['0x3c']` y texto en la OLED |
| `03_imagen_fija.py` | Dibujar 512 bytes a mano | Una imagen fija |
| `04_gif_animado.py` | Animación por frames | Un GIF en loop |
| `05_morse.py` | Lectura del botón con tiempos | Escribir en morse |
| `06_microfono.py` | Micrófono electret en GPIO 34 (D15) con resistencia a 3.3V | Un vúmetro que sube con aplausos |
| `07_buscar_pines.py` | Qué cable es cada cosa en una plaquita | Pares de GPIO que se unen al apretar |
| `08_parlante.py` | Parlantito en GPIO 25 con resistencia | Bip, escala, SOS y una melodía |

### 🔌 Probador USB (`pc/probador.py`)

Ventanita en la PC que se fija cada medio segundo si **ve el ESP32 por USB** y
anota cada conexión/desconexión con la hora. Sirve cuando Thonny dice
"Couldn't find the device". No le manda nada a la placa, así que puede estar
abierto junto con Thonny.

```
pip install pyserial
python pc/probador.py
```

---

## 🔋 Sin la PC

El firmware vive en la placa: alcanza con darle energía por USB (un power bank
común). Algunos power banks se apagan solos si el consumo es bajo; si pasa,
probamos otro. Fuera de casa usamos el **WiFi propio** (W + mantener la llave)
y entramos desde el celu a `http://192.168.4.1`.

---

## 🩺 Problemas conocidos

| Síntoma | Causa probable | Solución |
|---|---|---|
| Thonny: "Device is busy" | `main.py` ocupa el puerto | Ctrl+C, o modo edición |
| Thonny: "bootloader mode" | BOOT apretado justo en el reset | Soltar EN primero, después tocar el botón |
| Pantalla apagada al enchufar | Arranca dormida a propósito | Tocar el botón |
| Pantalla cortada/apilada | Se configuró 128x64 | Usar 128x32 en todos lados |
| `i2c.scan()` devuelve `[]` | SDA/SCL flojos o invertidos | Revisar GPIO 21 / 22 y VCC a 3.3V |
| `ImportError: no module named 'config'` | Falta el archivo en la placa | Subir `config.py` / `imagenes.py` |
| `Clave incorrecta` en la consola | `SHARED_SECRET` distinta | Igualarla en la placa y el panel |
| El panel dice desconectado | WiFi apagado o IP cambiada | Mandar **W** y revisar la IP |
| Conectado a **Morse-ESP32** pero el panel no abre | El celu usa los datos móviles | Apagar los datos un rato y entrar a `http://192.168.4.1` |
| Reinicios solos al usar WiFi | Caída de tensión por los picos del WiFi | Cable USB corto y bueno, puerto directo, capacitor de 100–220 µF entre 3.3V y GND |
| La placa "entra y sale" del USB | Cable o puerto flojo | Revisar con `pc/probador.py` |
| Cambios en el panel no se ven | Caché del navegador | Ctrl+Shift+R |

---

## 🔒 Seguridad

- Todo anda **solo en la red local**: no hay que abrir puertos en el router.
- La `SHARED_SECRET` viaja en texto plano: alcanza para uso casero, no es
  seguridad "seria". Cambiamos `cambiame123` por una propia.
- `/probar` y `/letra` corren Python en la placa: cualquiera con la clave
  puede ejecutar código, así que no la compartimos.
- `config.py` tiene la clave del WiFi: está en `.gitignore` y **nunca** se
  sube. En el repo solo va `config.example.py` con datos de mentira.

---

## 📓 Bitácora corta

1. MicroPython 1.28 + Thonny; driver `ssd1306` ya en `/lib`.
2. La pantalla era **128x32**, no 64 (se veía cortada).
3. Imágenes a mano en arrays de 512 bytes, y animaciones en loop.
4. Morse con un botón, texto grande y apagado por inactividad.
5. WiFi + PC: Flask y Pillow convierten y mandan frames por TCP.
6. Modo edición para esquivar el "Device is busy".
7. Firmware unificado: `FRAME`, `RESET` y formato viejo; `config.py` fuera de git.
8. Todo en morse: comandos de una letra, saludo y ventana de edición.
9. Panel web sin Python (`pc/index.html`) por HTTP.
10. Escritura libre, ahorro de pantalla y panel servido desde la placa.
11. Plaquita de 2 botones, mapa de pines y probador USB.
12. Letras programables A–Z, bip de morse en el parlantito y WiFi propio.

## 🔭 Pendientes

- Reservar la IP del ESP32 en el router.
- Capacitor en la alimentación si siguen los reinicios.
- Comandos de más de una letra (por ejemplo "ML" = morse con LED).
