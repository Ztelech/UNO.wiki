# Manual de Usuario — UNO (Edición Playa)

Bienvenido al manual oficial de **UNO — Edición Playa**. Este documento guía paso a paso al jugador desde la configuración de perfiles hasta el desarrollo de la partida, el sistema de puntuación y la herramienta de auditoría anti-trampas.

---

## Tabla de Contenidos
1. [Requisitos y Arranque](#1-requisitos-y-arranque)
2. [Pantalla 1: Menú Principal y Perfiles](#2-pantalla-1-menú-principal-y-perfiles)
3. [Pantalla 2: Cambio de Turno (Privacidad)](#3-pantalla-2-cambio-de-turno-privacidad)
4. [Pantalla 3: Mesa de Juego](#4-pantalla-3-mesa-de-juego)
5. [Reglas Especiales y Acciones del Jugador](#5-reglas-especiales-y-acciones-del-jugador)
6. [Pantalla 4: Resultados y Puntuación](#6-pantalla-4-resultados-y-puntuación)
7. [Pantalla 5: Auditoría Anti-Trampas](#7-pantalla-5-auditoría-anti-trampas)

---

## 1. Requisitos y Arranque

* **Sistema:** Windows, macOS o Linux con **Java 17** o superior.
* **Modalidad:** Multijugador local (*hot-seat*) de **2 a 10 personas reales** en un mismo computador.
* **Conexión:** El juego funciona completamente **sin internet** guardando el progreso en una base de datos local (`H2`). Si hay conexión a internet y credenciales configuradas, sincroniza automáticamente el **Top 10 global** en la nube (`Neon PostgreSQL`).

---

## 2. Pantalla 1: Menú Principal y Perfiles

Al abrir la aplicación verás la pantalla principal dividida en dos secciones:

### A. Configuración de Nueva Partida (Izquierda)
1. **Agregar Jugadores (2 a 10):**
   * Escribe el nombre del jugador en el campo de texto y presiona **Agregar** (o la tecla `Enter`).
   * **Perfiles persistentes:** Si escribes un nombre que ya fue usado anteriormente (en este computador o en otro conectado a la nube), el sistema cargará automáticamente su perfil y puntos acumulados.
   * Para retirar a alguien de la lista antes de iniciar, selecciónalo en la lista y pulsa **Quitar**.
2. **Semilla de la Partida:**
   * Por defecto se genera un número aleatorio de 9 dígitos.
   * **¿Para qué sirve?** La semilla determina exactamente cómo se barajan las 108 cartas. Si dos partidas usan la misma semilla con el mismo orden de jugadores, repartirán exactamente las mismas cartas. Puedes escribir tu propio número entero o pulsar **Semilla aleatoria**.
3. **Modo de Puntuación:**
   * Marca o desmarca la casilla **"Jugar con puntos: el ganador suma el valor de las cartas que les quedan a los rivales"**.
4. **Iniciar:**
   * Una vez haya al menos 2 jugadores en la lista, se habilitará el botón rojo **JUGAR PARTIDA ▶**.

### B. Top 10 Histórico y Auditoría (Derecha y Cabecera)
* **Top 10 Histórico:** Muestra los 10 jugadores con mayor puntaje acumulado, junto con sus partidas jugadas y ganadas.
* **Botón "Auditar partidas" (esquina superior derecha):** Abre el módulo de verificación histórica de partidas.
* **Aviso de Nube (parte inferior derecha):** Solo aparece si el equipo no tiene internet o no tiene configurado `config.local.properties`, indicando que las partidas se están guardando localmente y se sincronizarán cuando vuelva la conexión.

---

## 3. Pantalla 2: Cambio de Turno (Privacidad)

Como todos los jugadores comparten la misma pantalla, antes de cada turno aparece una pantalla intermedia de privacidad:

1. **Declaración de ¡UNO! (Jugador saliente):**
   * Si acabas de jugar tu penúltima carta y te quedaste con **1 sola carta**, debes pulsar el botón amarillo **¡UNO!** antes de entregar el computador.
   * Si pulsas **¡UNO!** teniendo más de 1 carta, el sistema te avisará que aún no corresponde.
2. **Entrega del computador (Jugador entrante):**
   * Se muestra el resumen de la última jugada realizada y el nombre del jugador al que le corresponde actuar.
   * Cuando el siguiente jugador tenga el computador frente a sí (y los demás no miren la pantalla), debe pulsar el botón **"Soy [Nombre]: mostrar mi mano"**.

---

## 4. Pantalla 3: Mesa de Juego

### Distribución Visual
* **Barra Superior:**
  * Botón **Menú** (permite abandonar la partida en curso).
  * **Chip de información:** Muestra el ID de la partida, la semilla activa y si se juega con o sin puntos.
  * **Indicador central:** Muestra de quién es el turno actual.
  * **Indicador derecho:** Muestra el sentido del juego (**Sentido horario ↻** o **Sentido antihorario ↺**).
* **Zona Superior (Rivales):** Tarjetas con el nombre de cada oponente, cuántas cartas tiene en mano y si ya cantó **¡UNO!**.
* **Centro de la Mesa:**
  * **Mazo de robo (izquierda):** Muestra el dorso de la baraja y cuántas cartas quedan disponibles.
  * **Descarte y Color Activo (derecha):** Muestra la última carta jugada y una pastilla blanca indicando el **COLOR ACTIVO** actual.
* **Panel Derecho (Registro de Jugadas):** Bitácora en vivo con los últimos 14 movimientos ocurridos en la mesa.
* **Zona Inferior (Tu Mano y Botones de Acción):** Tus cartas actuales y los botones de acción a la derecha.

---

## 5. Reglas Especiales y Acciones del Jugador

### A. Jugar una Carta
* **Ayuda visual automática:** Las cartas que puedes jugar legalmente aparecen **elevadas**; las que no coinciden en color, número o símbolo aparecen **atenuadas** en la parte inferior.
* **Comodines (Cambio de Color y +4):** Al hacer clic en un comodín negro, se abrirá una ventana modal para elegir el nuevo color activo (**Rojo**, **Azul**, **Amarillo** o **Verde**).
* **Regla oficial del +4 (Candado visual):** Solo puedes lanzar un **Comodín +4** si **no tienes ninguna carta del color activo** en tu mano. Si tienes cartas de ese color, el +4 aparecerá bloqueado con un **ícono de candado rojo**.

### B. Robar una Carta
Si no tienes cartas jugables (o decides no jugar), haz clic en el **Mazo de robo** o en el botón **Robar carta**:
* **Si la carta robada SÍ se puede jugar:** Aparecerá en tu mano con la etiqueta amarilla **NUEVA**. Podrás pulsar **Jugar la NUEVA** (o hacer clic directo sobre ella) o pulsar **Pasar turno**.
* **Si la carta robada NO se puede jugar:** El sistema te informará en la pastilla central y deberás pulsar **Terminar turno** para dar paso al siguiente jugador.

### C. Cantar ¡UNO! y Denunciar Olvidos
* **Cantar ¡UNO!:** Puedes pulsar el botón amarillo **¡UNO!** tanto en la mesa (cuando te quede 1 carta) como en la pantalla de cambio de turno inmediatamente posterior.
* **Denunciar a un rival (+2):** Si un oponente tiene **1 sola carta** y olvidó cantar **¡UNO!**, en su tarjeta superior aparecerá el botón rojo **Denunciar (+2)**. Si lo pulsas antes de que actúe el siguiente jugador, el rival recibirá **2 cartas de penalización**.

---

## 6. Pantalla 4: Resultados y Puntuación

Cuando un jugador se queda sin cartas, finaliza la ronda y se muestra la pantalla de resultados:

* **Tabla de Liquidación:** Detalla las cartas que quedaron en la mano de cada rival y su valor en puntos:
  * **Cartas numéricas (0–9):** Su valor facial (0 a 9 puntos).
  * **Salto, Reversa y +2:** 20 puntos cada una.
  * **Comodín y Comodín +4:** 50 puntos cada uno.
* **Estado de Auditoría:** Confirma si la partida cerró limpia (`✓ Auditoría de semilla limpia`) y se guardó correctamente en el historial.
* **Opciones posteriores:**
  * **NUEVA RONDA:** Inicia otra partida inmediata con los mismos jugadores y una nueva semilla.
  * **Ver auditoría:** Abre el registro detallado de la partida.
  * **Menú principal:** Regresa al inicio y actualiza el Top 10.

---

## 7. Pantalla 5: Auditoría Anti-Trampas

El sistema incluye un motor determinista (`AuditorSemilla`) que protege la integridad de cada partida:

1. Desde el menú principal o resultados, haz clic en **Auditar partidas**.
2. En la tabla de la izquierda selecciona cualquier partida guardada (verás su ID, fecha, semilla, ganador, puntos y estado de sospecha).
3. Pulsa el botón rojo **Auditar con la semilla**.
4. El sistema reconstruirá la baraja original desde cero con esa semilla y reproducirá jugada por jugada todo el historial (`JUGAR`, `ROBAR`, `COLOR`, `UNO`, `DENUNCIA`) en el panel derecho:
   * **Banner Verde (`✓ Partida limpia`):** Todas las cartas repartidas, robadas y jugadas coinciden exactamente con la semilla original.
   * **Banner Rojo (`⚠ Sospecha de trampa`):** Se detectó una discrepancia entre el historial registrado y la secuencia determinista de la semilla.