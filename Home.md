## UNO — Edición Playa

Videojuego de escritorio del clásico juego de cartas UNO desarrollado en **Java 17**, diseñado para partidas multijugador locales (*hot-seat*) de **2 a 10 jugadores reales** bajo las reglas oficiales, con motor determinista por semilla, auditoría anti-trampas en tiempo real y sincronización de ranking global en la nube.

### Componentes Técnicos

* **Lenguaje y Entorno:** Java 17 (JDK 17 / JEK26) y gestión de dependencias y empaquetado ejecutable con **Apache Maven** (`pom.xml`).
* **Arquitectura de Software:** Diseño modular por capas (`dto`, `operaciones`, `impOperaciones`, `modelo`, `vista`) aplicando el patrón **DAO** (`GenericDao`).
* **Interfaz Gráfica (UI):** Construida con **Java Swing y Java2D** (`ComponenteCarta`, `FondoPlaya`, `PanelMesa`), con renderizado vectorial personalizado de las 108 cartas, control de privacidad entre turnos (`PanelCambioTurno`) y validación visual de jugadas reglamentarias.
* **Motor Determinista y Seguridad:** Generación de mazo mediante semilla (`BarajaUno` con `java.util.Random(semilla)`) y sistema de auditoría en vivo y post-partida (`AuditorSemilla`) para detectar alteraciones de memoria o jugadas inválidas.
* **Persistencia Híbrida y Nube:** Arquitectura `HIBRIDO_ASINCRONO` (`GestorConexion` y `SincronizadorNube`) que combina **H2 Database** embebida para escritura local instantánea y **PostgreSQL en Neon** para sincronización multi-computador y tabla de posiciones Top 10 global con cola persistente de reintentos ante fallos de red.
* **Calidad de Software:** Suite de pruebas unitarias y de integración automatizadas con **JUnit 5**.

---

**Desarrollado por:** Jeff Kenneth Maldonado Algarra, Brenda Madeline Martínez Enríquez *(Estudiantes de Ingeniería de Sistemas — Semestre 4, Universidad Libre)*.  
**Asesorado por:** MS. Giovanni Briceño.