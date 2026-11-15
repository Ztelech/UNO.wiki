```mermaid
classDiagram
    direction TB

    class Serializable {
        <<interface>>
    }

    namespace modelo {
        class GestorPartidaUno {
            -jugadores: List~Jugador~
            -barajaRobo: BarajaUno
            -pilaDescarte: Stack~Carta~
            -indiceJugadorActivo: int
            -sentidoHorario: boolean
            -colorActivo: ColorCarta
            -semilla: long
            -logAcciones: StringBuilder
            -daoPartidas: ImpOperacionesPartidaBD
            +configurarPartida(jugadores: List~Jugador~, semilla: long) void
            +repartirManosIniciales() void
            +iniciarDescarte() void
            +jugarTurno(jugador: Jugador, carta: Carta, colorElegido: ColorCarta) boolean
            +robarCartaUno(jugador: Jugador) Carta
            +pasarTurno() void
            +cantarUno(jugador: Jugador) void
            +denunciarNoUno(acusador: Jugador, acusado: Jugador) void
            +verificarGanador() Jugador
            +finalizarRonda() int
        }

        class BarajaUno {
            -cartas: List~Carta~
            -random: Random
            +BarajaUno(semilla: long)
            +generar108Cartas() void
            +barajar() void
            +robar() Carta
            +reciclarDescarte(descartes: List~Carta~) void
        }

        class AuditorSemilla {
            +auditarCartaRobada(idCarta: int, posicionEsperadaMazo: int) boolean
            +detectarAlteracionMemoria(manoJugador: List~Carta~, manoCalculadaPorSemilla: List~Carta~) boolean
            +auditarPartidaCompleta(semilla: long, logAcciones: String) boolean
        }

        class GestorRanking {
            -daoJugadores: ImpOperacionesJugadorBD
            +procesarResultadosPartida(ganador: Jugador, puntosNuevos: int, todosLosJugadores: List~Jugador~) void
            +generarTablaPosicionesTop10() List~Jugador~
            +obtenerEstadisticasJugador(idJugador: int) String
        }
    }

    namespace dto {
        class Partida {
            -idPartida: String
            -semilla: long
            -fecha: LocalDate
            -idGanador: int
            -puntosGanador: int
            -sospechaTrampa: boolean
            -logJugadas: String
        }

        class Jugador {
            -id: int
            -nombre: String
            -esBot: boolean
            -mano: List~Carta~
            -dijoUno: boolean
            -puntosAcumulados: int
            -partidasJugadas: int
            -partidasGanadas: int
            +agregarCarta(c: Carta) void
            +jugarCarta(indice: int) Carta
            +tieneColor(color: ColorCarta) boolean
            +calcularPuntosMano() int
        }

        class Carta {
            -id: int
            -color: ColorCarta
            -tipo: TipoCarta
            -numero: int
            -valorPuntos: int
            +esJugableSobre(cartaDescarte: Carta, colorActivo: ColorCarta) boolean
        }

        class ColorCarta {
            <<enumeration>>
            ROJO
            AZUL
            VERDE
            AMARILLO
            NEGRO
        }

        class TipoCarta {
            <<enumeration>>
            NUMERO
            SALTO
            REVERSA
            TOMA_DOS
            COMODIN_COLOR
            COMODIN_TOMA_CUATRO
        }
    }

    namespace operaciones {
        class GenericDao~T~ {
            <<interface>>
            +crear(dato: T) void
            +obtenerTodos() List~T~
            +actualizar(dato: T) void
        }
    }

    namespace impOperaciones {
        class ImpOperacionesJugadorBD {
            -gestorConexion: GestorConexion
            +crear(dato: Jugador) void
            +obtenerTodos() List~Jugador~
            +actualizar(dato: Jugador) void
            +obtenerRankingOrdenadoPorPuntos() List~Jugador~
        }

        class ImpOperacionesPartidaBD {
            -gestorConexion: GestorConexion
            +crear(dato: Partida) void
            +obtenerTodos() List~Partida~
            +actualizar(dato: Partida) void
        }

        class GestorConexion {
            -usuario: String
            -clave: String
            -urlConexion: String
            +GestorConexion()
            +obtenerConexion() Connection
            +inicializarBaseDeDatos() void
        }
    }

    %% Relaciones de Herencia / Realización
    Serializable <|.. Partida
    Serializable <|.. Jugador
    Serializable <|.. Carta
    GenericDao <|.. ImpOperacionesJugadorBD
    GenericDao <|.. ImpOperacionesPartidaBD

    %% Relaciones en Capa Modelo
    GestorPartidaUno *-- BarajaUno : compone
    GestorPartidaUno o-- Jugador : gestiona
    GestorPartidaUno o-- Carta : pilaDescarte
    GestorPartidaUno --> AuditorSemilla : audita
    GestorPartidaUno --> ColorCarta : colorActivo
    GestorPartidaUno --> ImpOperacionesPartidaBD : persiste
    GestorRanking --> ImpOperacionesJugadorBD : consulta/actualiza
    BarajaUno *-- Carta : contiene 108

    %% Relaciones en Capa DTO
    Jugador o-- Carta : mano
    Carta --> ColorCarta
    Carta --> TipoCarta

    %% Relaciones en Capa Persistencia
    ImpOperacionesJugadorBD --> GestorConexion : usa
    ImpOperacionesPartidaBD --> GestorConexion : usa
```