# Jarvis: resumen técnico

Asistente de voz **100 % local** en un PC con Windows 11, con una web móvil para toda la casa. La IA corre en el PC
(Whisper, Qwen/Gemma en Ollama, FLUX, TripoSR). Solo se usa la nube (Claude Code) cuando se le pide explícitamente.

> [← Volver a la presentación](../README.es.md) · [English version](TECHNICAL_SUMMARY.md). El código fuente es privado.

## Cifras (diciembre 2026)

| | |
|---|---|
| Python (Jarvis + herramientas) | 82 archivos, ~12.300 líneas |
| Java (Spring Boot, hexagonal) | 115 archivos, ~6.900 líneas · 15 controladores · ~100 endpoints |
| Angular (TypeScript) | 36 archivos, ~5.600 líneas · 12 pantallas |
| Herramientas que la IA puede usar | 45 (`@herramienta` en `jarvis/herramientas/`) |
| Atajos sin IA | 78 reglas (expresiones regulares) |
| Pruebas | 129 de Python + 53 de Java + ~200 frases de voz en la batería |
| Hardware | RTX 2070 Super (8 GB VRAM), 16 GB RAM |

## Pila

| Capa | Tecnología |
|---|---|
| Voz → texto | faster-whisper large-v3-turbo (CUDA), con `hotwords` y VAD |
| Texto → voz | Piper (es_ES davefx, vía onnxruntime + phonemizer) · Kokoro-onnx como alternativa |
| Huella de voz | sherpa-onnx CAM++ (CPU), umbral calibrado con leave-one-out |
| Cerebro | Ollama: `qwen3:4b-instruct` (por defecto), `gemma3:4b` (reserva), `gemma4:12b` (resúmenes y visión) |
| Imagen | FLUX.2 klein 4B (GGUF Q8) con stable-diffusion.cpp |
| 3D | TripoSR (MIT) en su propio venv → GLB / STL / 3MF |
| Nube (opcional) | Claude Code CLI (`-p`, stream-json), con la suscripción, sin API key |
| Web | Spring Boot 4.2 (JDK 25), arquitectura hexagonal · Angular 22 |
| Datos | JSON en disco (sin base de datos, decisión del usuario), compartidos por Python y Java |
| Red | Tailscale (`tailscale serve`, HTTPS, identidad por cabecera) |
| Control de versiones | Git + actualización desde la propia web |

## Arquitectura

```
 voz ──► Jarvis (Python) ◄──── motor 127.0.0.1:8766 (secreto por arranque) ────► Web (Spring + Angular) :8765 ◄── móvil
          │  oído / voz / huella                                                    │  (Tailscale + llave)
          │  router de intenciones → atajos → LLM (salida JSON con enum)            │
          │  cola de tareas + turnos de GPU                                         │
          ▼                                                                         ▼
       Ollama, FLUX, TripoSR                       datos/*.json  ◄── cerrojo común por área ──►
```

- **Dos procesos independientes.** Jarvis (IA y voz) y la web viven por separado: la web sigue encendida aunque
  Jarvis se cierre (modo juego) y puede **volver a encenderlo**. Jarvis usa una copia del `.jar`, así que se puede
  compilar la web mientras está en marcha.
- **Motor interno** (`codigo/web/movil.py`): API HTTP solo en `127.0.0.1`, protegida con un secreto nuevo en cada
  arranque. Es la única puerta de la web hacia la IA y la voz.
- **Auto-despertar:** las acciones del usuario desde el móvil arrancan Jarvis si está apagado (espera hasta 240 s);
  las consultas de estado nunca lo hacen, y si hay un juego abierto responde 503 en vez de cerrarlo.

### Python por paquetes (`codigo/`)

| Paquete | Responsabilidad |
|---|---|
| `nucleo/` | `router.py` (función pura: texto + contexto → intenciones), `intenciones.py` (regex), `atajos.py`, `cerebro.py` (Ollama), `cerrojo.py`, `ajustes.py` (`config/jarvis.toml`) |
| `habla/` | escuchar (palabra de activación, grabación, micro), hablar (síntesis por frases), huella de voz, entonación |
| `guardia/` | puerta de seguridad de las acciones, parada de emergencia, consola con PIN |
| `modos/` | Claude, imagen, 3D, visión, cola de tareas, turnos de GPU, foto de plato |
| `areas/` | gym, calendario, notas, nevera (tickets), sistema del PC |
| `web/` | motor interno, arranque de Spring, espejo de la consola |

`jarvis.py` solo tiene el bucle principal y la tabla `ACCIONES` (nombre de intención → función).

### Java hexagonal (`movil-springboot/`)

- `dominio/`: modelos y cálculos puros (p. ej. `CalculosNevera`: el stock no se guarda, se calcula).
- `aplicacion/`: casos de uso (`GestionarNevera`, `ServicioCalendario`, `ServicioCasas`…) y puertos.
- `infraestructura/`: controladores REST, adaptadores a disco (`*EnDisco`), cliente del motor, tareas programadas,
  filtro de seguridad.

## Funcionalidades

### Voz

- **Activación por nombre** («Jarvis»): segmentación por energía + Whisper con `hotwords` + coincidencia difusa.
  Se descartó openWakeWord (puntuaba 0,00 con la voz del usuario) y `initial_prompt` (alucinaba la frase en silencio).
- **Solo obedece a su dueño:** huella de voz en la palabra de activación y en las órdenes. Las voces ajenas se ignoran
  y se registran.
- **Detección de pregunta por la entonación:** F0 por autocorrelación; añade «¿?» si Whisper no lo puso.
- **Latencia:**
  - Síntesis frase a frase en un hilo productor con un solo `OutputStream`.
  - Caché de frases cortas y precalentado al arrancar.
  - Muletillas («Eeeh…») que suenan al instante mientras el LLM sigue generando (prefill del asistente en Ollama).
  - `127.0.0.1` en vez de `localhost`: cada petición perdía **2,0 s** por el intento IPv6.
  - Resultado: el primer sonido pasó de ~4 s a ~1 s.
- **Personalidad** configurable en Markdown (`jarvis/personalidad.md`), con recortes y correcciones en código
  (longitud, «quién habla», acotaciones), porque un modelo de 4B no respeta bien las reglas del prompt.

### Cómo decide qué hacer

1. **Router** (`router.py`): según el modo (normal, Claude, proyecto, imagen, móvil…) devuelve intenciones con
   nombre. Es una función pura y se prueba sin encender nada. Se validó contra el bucle antiguo en **118.272 casos**
   (frases × modos) con 0 diferencias.
2. **Atajos** (78): órdenes claras que no pasan por la IA (más rápidas y sin inventarse nada).
3. **LLM con salida estructurada:** Ollama `format` = JSON Schema con un `enum` de los nombres de herramienta + «ninguna».
   En la batería de solo-IA pasó de **63/165 a 126/165** aciertos, con 0 acciones inventadas.
4. **Detector de «hace como que lo hace»** (`finge_accion`): si el modelo responde «Hecho» sin llamar a nada, se corrige.

### Herramientas (45)

- **PC:** abrir apps (lista blanca), mover/minimizar/cerrar ventanas por pantalla, girar pantallas, volumen
  (global y por app), cambiar el altavoz, análisis del sistema (CPU, GPU, discos, Bluetooth y su batería, USB).
- **Multimedia:** YouTube en el Chrome normal (con Premium), Netflix en un Chrome aparte; play/pausa, saltos
  y «ir al minuto» vía la sesión multimedia de Windows (SMTC/WinRT); velocidad exacta; pestañas vía UI Automation.
- **Búsqueda:** Google en un Chrome escondido (Playwright por CDP), resumen con fuentes, «ábreme la primera».
- **Utilidades:** temporizadores, recordatorios, hora y fecha, tiempo (Open-Meteo), batería del móvil, chistes.
- **Agenda:** ver y apuntar en el calendario, buscar reuniones.

### Modos

| Modo | Qué hace |
|---|---|
| **Claude** | Conversación por voz con Claude Code: dictado acumulado que se envía con «mandar», ventana de edición con autocompletado, memoria entre reinicios (`--resume`), normas propias, cambio de modelo por voz, tokens y uso del plan en directo |
| **Proyecto** | Claude Code dentro de otro proyecto: **solo lee** (`Read, Glob, Grep`, sin web); edita únicamente tras un «sí» de la voz verificada, con copia previa y «deshaz» |
| **Imagen** | FLUX.2 klein: Qwen traduce la descripción al inglés (protegiendo el texto entre comillas), varias versiones, vertical/horizontal |
| **3D** | Foto → malla imprimible (TripoSR) en GLB/STL/3MF, con visor en el móvil |
| **Notas** | Grabar reuniones desde el móvil → transcripción → resumen con `gemma4:12b` + una segunda pasada que comprueba cifras, nombres y fechas contra la transcripción → participantes, título y citas al calendario |
| **Visión** | «¿Qué hay en esta foto?» con Claude o con `gemma4:12b` local |
| **Juego** | Cierra Jarvis entero, vacía la GPU y abre Steam; la web sigue viva |

### Gestión de la GPU (8 GB)

- **`grafica.py`:** turnos de la gráfica. Un modelo grande cada vez; espera a que Jarvis lleve un rato sin usarse,
  descarga Qwen, ejecuta y lo vuelve a cargar.
- **Cola de tareas** (`datos/cola.json`): cada tarea tiene su «espera» (5 min sin uso para trabajos de fondo, 20 s
  para imagen/3D). Las tareas del mismo tipo se agrupan en **un solo turno** de GPU (p. ej. generar 40 fotos de platos
  sin recargar el modelo 40 veces). La web puede encolar y cancelar con Jarvis apagado.

### Web móvil (Spring + Angular)

| Pantalla | Funcionalidad |
|---|---|
| Chat / Consola | Hablar con Jarvis por escrito, ver su consola en directo, barra de uso de Claude («vida» 5 h y «maná» semanal) |
| Gym | Día (kcal y macros contra el objetivo Mifflin), apuntar en lenguaje natural o con **foto** («¿es este tu plato?»), historial con gráficas, catálogo de platos con receta y foto, ejercicios con mapa muscular |
| Nevera | Ticket de la compra leído por la IA local, stock calculado (lotes − lo comido por toda la casa, primero lo más antiguo), caducidades con aviso diario, precios y gasto, lista de la compra, «qué cocino» |
| Calendario | Calendario personal de cada uno y el de cada casa |
| Notas | Grabaciones, transcripciones y resúmenes; carpetas y personas (añadir/quitar de todas sin borrar las grabaciones) |
| Imágenes / 3D | Crear, ver, descargar |
| Cola | Tareas pendientes de la GPU |
| PC | Apagar/reiniciar (ahora o programado), encender Jarvis, modo juego |
| Usuarios | Alta de la familia, permisos por casillas, casas |
| Actualizar | Ver los cambios nuevos de GitHub y actualizar con un botón |

### Multiusuario

- Cada persona entra con **su** cuenta de Tailscale y empareja su móvil con un código de 6 cifras que Jarvis dice
  en voz alta. La llave queda ligada a esa cuenta.
- Permisos por casillas (gym, fotos, calendario, nevera) con **lista blanca** en el filtro de seguridad.
- Datos compartidos (catálogo, nevera) y datos de cada uno (perfil, días, calendario personal).

## Seguridad

- **Identidad:** voz verificada por huella, o móvil con doble llave (cuenta de Tailscale + llave Bearer guardada como
  sha256). 5 códigos fallidos bloquean 15 min.
- **Puerta de acciones** (`guardia/seguridad.py`): cada herramienta es libre, pide confirmación («sí» de la voz) o es
  peligrosa (dos palabras al azar). Sin huella registrada, falla cerrado: solo conversación.
- **Inyección de prompts:** lo que llega de webs u otras IAs se marca como datos (`<datos_no_fiables>`), se limpia y se
  recorta; como mucho una herramienta por frase; nada leído se ejecuta. Probado con una inyección simulada.
- **Claude Code endurecido:** `--strict-mcp-config`, herramientas mínimas por modo (fotos: ninguna), sin API key,
  límite de llamadas por hora, carpetas prohibidas (`.env`, claves, bases de datos) y denegaciones comprobadas.
- **Parada de emergencia** (Ctrl+Alt+Mayús+P) y consola con PIN (scrypt).
- **Red:** todo en `127.0.0.1`, expuesto solo por `tailscale serve`. Nada corre como administrador.
- **Subidas:** imágenes comprobadas por bytes mágicos (no por extensión), máx. 8 MB.
- **Actualización:** deploy key de solo lectura con la huella de GitHub fijada; solo avance rápido (`--ff-only`),
  pruebas antes de aplicar y **vuelta atrás automática** si algo falla.

## Concurrencia: Python y Java sobre los mismos JSON

- Escritura atómica (temporal + reemplazo): nadie lee un archivo a medias.
- **Cerrojo común entre lenguajes** por área (`datos/cerrojos/<área>.lock`, bloqueo del primer byte): Python
  (`msvcrt`) y Java (`FileChannel.lock`) se respetan entre sí. Reentrante, se suelta si el proceso muere, y se rinde a
  los 15 s. Probado en los dos sentidos.
- Regla: nunca tener el cerrojo mientras se llama a la IA, a Whisper o al otro proceso.
- Actualizaciones parciales: cada lado cambia solo sus campos sobre lo que haya en disco.

## Calidad

- **Pruebas:** `unittest` (sin dependencias nuevas) + JUnit; se pasan al compilar y antes de cada actualización.
- **Batería de frases:** cada regla de voz debe tener frases de ejemplo (si no, falla la prueba). Los fallos conocidos
  se apuntan en `CONOCIDOS` y la prueba avisa cuando se arreglan.
- **Comparativas medidas** antes de decidir: modelos LLM (gemma vs qwen, 30 frases de la tubería completa), voces
  (Piper ~30× tiempo real vs Kokoro 3,6×), latencias en `datos/latencias.csv`.
- **Refactorización por fases** (0 → 5), cada una comprobada pieza a pieza y confirmada en vivo antes de la siguiente.
- Registro de todo lo hecho en `jarvis/acciones.log`.

## Problemas difíciles resueltos

| Problema | Causa | Solución |
|---|---|---|
| Cada respuesta tardaba 2 s de más | `localhost` intentaba IPv6 primero | `127.0.0.1` en todos los servicios locales |
| Play/pausa y saltos fallaban «a veces» | Playwright deja un event loop en el hilo principal y `asyncio.run()` fallaba en silencio | Las llamadas WinRT van en su propio hilo |
| Una orden de cada dos fallaba en Chrome | Pulsar Alt solo llevaba el foco al menú de Chrome | Alt + tecla virtual sin asignar; foco al documento vía UI Automation |
| El modelo decía «hecho» sin hacer nada | Modelo pequeño | Salida JSON con `enum` + detector de acciones fingidas |
| Saltos imprecisos con vídeo en marcha | Chrome da a SMTC una posición antigua | Pausa → leer posición → saltar → play; JS directo en el Chrome de Jarvis |
| «>» no subía la velocidad | En teclado español está en otra tecla | Teclas físicas con códigos de escaneo |
| Whisper inventaba la frase de activación en silencio | `initial_prompt` | Solo `hotwords` + VAD |
| Python y Java se pisaban los JSON | Leer-cambiar-escribir concurrente | Cerrojo de archivo común entre lenguajes |
| Fotos de platos generadas mal (bebidas, fruta) | Plantilla genérica + nombres en español | Prompt escrito por plato y, para 39, fotos reales de Wikimedia Commons (créditos en `datos/gym/fotos_creditos.json`) |
