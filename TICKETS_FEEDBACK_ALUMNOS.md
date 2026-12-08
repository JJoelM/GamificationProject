# Backlog / Tickets — Feedback de Alumnos (Post-Cursada PFC)

> Relevamiento generado a partir de las respuestas de los alumnos en la encuesta de evaluación de la plataforma.

---

## 🔴 Prioridad Alta (Bugs y Bloqueos)

### [TICKET-01] ✅ RESUELTO — UX táctil rota en Línea de Tiempo (conflicto Drag & Scroll + layout en móviles)
* **Origen:** Feedback de alumnos (*"es complicado desplazarse en las opciones de arrastrar y ordenar"*, *"Líneas de tiempo la UX es mala en touch"*, *"en el celular se ven superpuestas las casillas interactivas con el texto"*).
* **Diagnóstico técnico verificado:**
  * Archivo: `frontend/src/features/alumno/components/LineaTemporal.jsx`
  * En `EventoReordenableItem` (línea 57), `Reorder.Item` tiene `dragListener={true}` sobre toda la tarjeta, a pesar de ya contar con un handle `<GripVertical />` conectado a `dragControls.start(e)` (líneas 82-91). Esto provoca que cualquier gesto de scroll vertical en pantalla táctil active el arrastre en lugar de scrollear.
  * Además, la fila única (`Grip + Paso + Descripción + ↑↓ + Acusar`) comprime el texto o genera superposición en anchos de pantalla reducidos.
* **Criterios de aceptación:**
  * Cambiar `dragListener={false}` para que el drag solo se inicie desde el handle `<GripVertical />`.
  * Reorganizar la tarjeta de forma responsiva en mobile (apilar controles o dar ancho completo a la descripción) para evitar superposición de texto y botones.
  * Mantener accesibles los botones `↑` / `↓` con buen tamaño de toque (*tap target*).

---

### [TICKET-02] ✅ RESUELTO — Arena del Jefe fuera de pantalla en móviles durante el combate (efectos no visibles)
* **Origen:** Feedback de alumnos (*"una vez que entraste y tenés que responder preguntas como cualquier otra aplicación de quiz"*, *"quiero que tenga algún brillito, explosión..."*) + observación del desarrollador (los efectos ya existen, pero en mobile no se aprecian).
* **Diagnóstico técnico verificado:**
  * Archivo: `frontend/src/features/alumno/components/BatallaDeJefe.jsx`
  * La arena ilustrada (`h-[280px] sm:h-[350px]`, línea 458) está en la parte superior del `<Modal>`. En pantallas móviles, al hacer scroll hacia abajo para leer la pregunta y presionar una opción, el sprite del jefe, la barra de HP, el shake y los números flotantes de daño quedan fuera del viewport.
* **Criterios de aceptación:**
  * Hacer la arena/HUD del jefe `sticky` o compacta en viewports móviles (`< sm`) para que el sprite y la barra de HP permanezcan visibles mientras se eligen las tácticas de ataque.
  * Agregar un feedback visual inmediato cercano a la opción seleccionada (ej. pulso/destello de impacto) para reforzar la sensación de golpe sin depender solo de mirar arriba.

---

### [TICKET-03] ✅ RESUELTO (Hardening Frontend) — Consigna faltante en batalla contra "el cascote de Lithos"
* **Origen:** Feedback de alumnos (*"hubo un caso en la batalla final contra el cascote de lithos, que me daba las opciones pero no la consigna, se solucionó reiniciando"*).
* **Diagnóstico pendiente (A investigar):**
  * Revisar en `BatallaDeJefe.jsx` (línea 634: `{faseActual.enunciado || faseActual.pregunta}`) y en el payload de la misión correspondiente si existen fases con otra clave (ej. `consigna`, `texto`) o si ocurre una condición de carrera / estado parcial al cargar la misión o avanzar de fase.
* **Criterios de aceptación:**
  * Verificar el payload de la misión de Lithos en BD/API.
  * Asegurar fallback defensivo de campos y evitar renderizar opciones sin texto de consigna visible.

---

### [TICKET-04] ✅ RESUELTO — Advertencia ante bloqueadores de scripts/shields (ej. Brave)
* **Origen:** Feedback de alumnos (*"agregues una advertencia para navegadores que bloqueen pop up's o publicidades a la hora de conectarse al servidor... quedé esperando 3 minutos hasta que caí en qué Brave no me dejaba conectarme por su bloqueo"*).
* **Criterios de aceptación:**
  * En la pantalla de login/conexión inicial o en el modal de espera de servidor (`ServerWakeUpModal.jsx`), mostrar un aviso visible si la petición demora más de X segundos o falla por bloqueo de red, sugiriendo desactivar Brave Shields / AdBlockers para el dominio.

---

## 🟡 Prioridad Media (UX, Game Feel y Simplificación)

### [TICKET-05] ✅ RESUELTO — Más feedback visual ("Juice") en el Quiz estándar
* **Origen:** Feedback de alumnos (*"se pierde la magia al pasar del pixel art... y una vez que entraste tenés que responder preguntas como cualquier otra aplicación de quiz"*, *"efectos cada vez que acertás la respuesta"*).
* **Diagnóstico técnico:**
  * En `frontend/src/features/alumno/components/ResolverMision.jsx`, `ResolverQuiz` acumula respuestas localmente y recién evalúa al final en la fase de revisión, a diferencia de `BatallaDeJefe` que da feedback turno a turno.
* **Criterios de aceptación:**
  * Evaluar agregar micro-animaciones o efectos al seleccionar/confirmar respuestas, o una reacción visual de la mascota/avatar acompañando el progreso dentro de la misión.

---

### [TICKET-06] ✅ PARCIAL — Revisar densidad de textos y botones (simplificación de UI)
* **Origen:** Feedback de alumnos (*"Menos textos y botones"*).
* **Criterios de aceptación:**
  * Auditar las pantallas principales del alumno (especialmente en móvil) para reducir texto redundante, unificar acciones secundarias y mejorar la jerarquía visual.

---

## 🟢 Prioridad Baja / Roadmap Futuro (Contenido y Mecánicas)

### [TICKET-07] 🕒 ROADMAP — Nuevos tipos de pregunta: Respuesta escrita / abierta
* **Origen:** Feedback de alumnos (*"algunas preguntas donde tenga que escribir para responder"*).
* **Criterios de aceptación:**
  * Diseñar nuevo tipo de misión/pregunta con input de texto libre (con validación por palabras clave, coincidencia flexible o evaluación asistida en backend/AI service).

---

### [TICKET-08] 🕒 ROADMAP — Expansión de contenido: Más jefes, mascotas y mapa interactivo
* **Origen:** Feedback de alumnos (*"Agregaria mas jefes"*, *"haga más mascotas"*, *"un diseño más interactivo del mapa, más inmersivo"*, *"algún meme con mi progreso en la mazmorra"*).
* **Criterios de aceptación:**
  * Sumar nuevas ilustraciones/variantes de jefes y mascotas en el Bazar.
  * Enriquecer el mapa de `CaminoMisiones.jsx` con nodos más interactivos y detalles narrativos/humorísticos de progreso.
