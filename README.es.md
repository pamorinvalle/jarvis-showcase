# Jarvis: asistente de voz local con IA

**Proyecto personal · Python · Java (Spring Boot) · Angular · IA local**

[🇬🇧 English](README.md) · 🇪🇸 Español · [Resumen técnico](docs/RESUMEN_TECNICO.md)

> El código fuente es privado. Este repositorio solo presenta el proyecto.

Un asistente de voz tipo «Jarvis» que corre entero en mi PC, sin depender de la nube, con una aplicación web
para que toda la familia lo use desde el móvil. Lo uso a diario.

---

## En una frase

Le hablo al ordenador y hace cosas: pone música o series, controla ventanas y pantallas, busca en internet, apunta
lo que como, toma notas de reuniones, crea imágenes y modelos 3D… y solo obedece a **mi voz**.

## Demo

<!-- Vídeos: edita este archivo en github.com y arrastra cada vídeo aquí; GitHub lo convierte en un enlace reproducible. -->

*Vídeos próximamente.*

## Qué hace

- 🎙️ **Voz natural en español:** se activa al oír su nombre, reconoce mi voz por su huella y responde con personalidad
  propia, en ~1 segundo.
- 🖥️ **Controla el PC:** aplicaciones, ventanas en 3 monitores, volumen, altavoces, YouTube y Netflix (pausa, saltos,
  velocidad, pestañas).
- 🔎 **Busca en internet** y resume con fuentes.
- 🤖 **Habla con Claude** cuando hace falta una IA más potente, y puede revisar y modificar otros proyectos de código
  con mi confirmación por voz.
- 🎨 **Crea imágenes y modelos 3D imprimibles** con IA local.
- 📝 **Toma notas de reuniones:** graba, transcribe, resume y apunta las citas en el calendario.
- 🥗 **Dieta y gimnasio:** apunto lo que como hablando o con una foto del plato; calcula calorías y macros.
- 🧊 **Nevera:** lee el ticket de la compra con IA, sabe qué hay, avisa de caducidades y propone qué cocinar.
- 📱 **App web para toda la casa:** cada persona con su cuenta, sus permisos y su calendario.

## Retos técnicos que resolví

**1. Hacer que una IA pequeña sea fiable.**
La GPU tiene 8 GB, así que el «cerebro» es un modelo de 4.000 millones de parámetros que a menudo se inventaba que
había hecho algo. Lo resolví por capas:
- reglas deterministas para las órdenes claras;
- un router de intenciones puro y probado;
- salida JSON con una lista cerrada de herramientas.

Así **dupliqué la tasa de acierto (63 → 126 de 165 frases) con 0 acciones inventadas**.

**2. Latencia de conversación.**
Medí cada etapa y ataqué los cuellos de botella:
- síntesis de voz por frases en paralelo, con caché;
- «muletillas» que suenan mientras la IA piensa;
- un fallo de red oculto: `localhost` perdía 2 s en cada petición por intentar IPv6.

**El primer sonido pasó de ~4 s a ~1 s.**

**3. Varias IAs en una sola GPU.**
Construí un gestor de turnos y una cola de tareas: espera a que no uses el asistente, descarga el modelo de
conversación, ejecuta el trabajo pesado (imágenes, 3D, resúmenes) agrupando tareas del mismo tipo, y lo vuelve a cargar.

**4. Dos lenguajes sobre los mismos datos.**
Python (IA y voz) y Java (web) leen y escriben los mismos archivos. Diseñé un **cerrojo de archivos común entre
lenguajes** con escrituras atómicas, probado en ambos sentidos.

**5. Seguridad de un asistente que puede actuar.**
- Huella de voz.
- Niveles de permiso por acción, con confirmación por voz para lo delicado.
- Protección frente a **inyección de prompts**: lo que llega de webs u otras IAs se trata como datos, nunca como órdenes.
- Red privada (Tailscale) con doble llave para el móvil.
- Parada de emergencia.
- Nada corre como administrador.

**6. Refactorizar sin romper nada.**
El programa principal llegó a 2.700 líneas. Lo dividí en 6 fases. En la más delicada, sustituir el bucle de decisiones
por un router, comparé el comportamiento antiguo y el nuevo en **118.272 casos, con 0 diferencias**.

## Arquitectura

```
   Voz ──► Asistente (Python)  ◄──── API interna segura ────►  Web (Spring Boot + Angular)  ◄── Móvil
           Whisper · Ollama · Piper                             Arquitectura hexagonal          (Tailscale)
           FLUX · TripoSR · Claude                              ~100 endpoints REST
```

- **Backend web en Spring Boot con arquitectura hexagonal** (dominio, aplicación e infraestructura separados).
- **Frontend en Angular**, pensado para móvil.
- **IA en Python**, con modelos locales: Whisper (voz a texto), Qwen y Gemma (lenguaje y visión), Piper (texto a voz),
  FLUX (imágenes), TripoSR (3D).
- **Actualización desde la propia web:** descarga los cambios de GitHub, pasa las pruebas, y si algo falla vuelve
  sola a la versión anterior.

## En números

| | |
|---|---|
| Código | ~25.000 líneas (Python, Java, TypeScript) |
| Pruebas automáticas | 180+ y una batería de ~200 frases de voz |
| Endpoints REST | ~100 |
| Acciones que puede hacer la IA | 45 |
| Modelos de IA locales | 6 |

## Tecnologías

`Python` `Java 25` `Spring Boot` `Angular` `TypeScript` `REST` `Arquitectura hexagonal` `Ollama` `LLMs`
`Whisper` `ONNX` `CUDA` `Prompt engineering` `Salida estructurada (JSON Schema)` `Playwright` `WinRT / UI Automation`
`Git` `Tailscale` `Pruebas unitarias (unittest, JUnit)`

## Qué aprendí

- **Medir antes de optimizar:** las mejoras grandes vinieron de causas que no esperaba (IPv6, el foco de Chrome).
- **No fiarse del modelo para lo que el código puede garantizar:** la fiabilidad sale de combinar reglas
  deterministas con IA, no de un prompt más largo.
- **La seguridad se diseña desde el principio** cuando un programa puede actuar en tu nombre.
- **Refactorizar con red:** pruebas y comparaciones automáticas antes de tocar nada.
