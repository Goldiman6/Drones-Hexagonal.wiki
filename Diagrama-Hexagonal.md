```text
 ╔═══════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                          ARQUITECTURA HEXAGONAL                                               ║
║                                                                                                               ║
║  ┌──────────────────────────────────┐   ┌───────────────────────────────────┐   ┌──────────────────────────┐  ║
║  │      ADAPTADORES DE ENTRADA      │   │        CAPA DE APLICACIÓN         │   │  ADAPTADORES DE SALIDA   │  ║
║  │                                  │   │                                   │   │                          │  ║
║  │  • DroneView (JavaFX)            │──>│  [Puertos de Entrada]             │──>│  • PostgresDroneRepo     │  ║
║  │  • DroneController               │   │  • Crear/Listar/Actualizar/       │   │    (PostgreSQL / JDBC)   │  ║
║  │    (Cache Map<ID, DroneWrapper>) │   │    EliminarDroneUseCase           │   │                          │  ║
║  │                                  │   │  • ConsultarClimaUseCase          │   │  • OpenMeteoAdapter      │  ║
║  │                                  │   │  • CalcularConsumoUseCase         │   │    (HTTP REST Client)    │  ║
║  │                                  │   │  • ManageDroneStateUseCase        │   │                          │  ║
║  │                                  │   │                                   │   │  • DatabaseConnection    │  ║
║  │                                  │   │  [Servicios / Casos de Uso]       │   │    (Pool Singleton)      │  ║
║  │                                  │   │  • Crear/Listar/Act/ElimServicio  │   │                          │  ║
║  │                                  │   │  • ConsultarClimaServicio         │   └──────────────────────────┘  ║
║  │                                  │   │  • DroneStateService (Patrón State)               │                 ║
║  │                                  │   │                                                   │                 ║
║  │                                  │   │  [Servicios Patrón Command]                       ▼                 ║
║  │                                  │   │  • ProgramadorTareas (Invoker)        ┌──────────────────────────┐  ║
║  │                                  │   │  • DroneOperacionService (Receiver/   │   [Puertos de Salida]    │  ║
║  │                                  │   │    Wrapper de Tareas Técnicas)        │   • DroneRepository      │  ║
║  │                                  │   │                                       │   • WeatherApiClientPort │  ║
║  │                                  │   │  [Observadores Concretos]             └──────────────────────────┘  ║
║  │                                  │   │  • DroneWeatherObserver (Observer)                                  ║
║  └──────────────────────────────────┘   └───────────────────────────────────┘                                 ║
║                                                           │                                                   ║
║                                                           ▼                                                   ║
║                                                 NÚCLEO DEL DOMINIO                                            ║
║  ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐  ║
║  │ • modelo:                                                                                               │  ║
║  │     - Drone (Modelo Puro: id, serial, modelo, fabricante, peso - sin lógica de estado)                  │  ║
║  │     - Agricultura, Vigilancia, Piloto, Sensor, Mision                                                   │  ║
║  │                                                                                                         │  ║
║  │ • state (Patrón State):                                                                                 │  ║
║  │     - DroneWrapper (Contexto en memoria: envuelve a Drone y mantiene estadoActual)                      │  ║
║  │     - <<interface>> DroneState                                                                          │  ║
║  │     - OffState (APAGADO), ReadyState (EN_ESPERA), FlyingState (VOLANDO), LandingState (ATERRIZANDO)      │  ║
║  │                                                                                                         │  ║
║  │ • weather & observer:                                                                                   │  ║
║  │     - Weather, WeatherObserver, WeatherSubject                                                          │  ║
║  │                                                                                                         │  ║
║  │ • weather.chain (Chain of Responsibility):                                                              │  ║
║  │     - WeatherHandler (Temperature, Humidity, Wind, Pressure, Visibility), WeatherChainFactory           │  ║
║  │                                                                                                         │  ║
║  │ • strategy (Patrón Strategy):                                                                           │  ║
║  │     - ConsumoStrategy (AhorroStrategy, NormalStrategy, AltoRendimientoStrategy), Ruta, PuntoGeografico  │  ║
║  │                                                                                                         │  ║
║  │ • command (Patrón Command):                                                                             │  ║
║  │     - DroneCommand (TomarFotografiaCommand, EscanearZonaCommand, MedirTemperaturaCommand)               │  ║
║  └─────────────────────────────────────────────────────────────────────────────────────────────────────────┘  ║
╚═══════════════════════════════════════════════════════════════════════════════════════════════════════════════╝
```


