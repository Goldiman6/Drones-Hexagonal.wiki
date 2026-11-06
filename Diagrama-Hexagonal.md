```text
╔═══════════════════════════════════════════════════════════════════════════════════════════════════════════════╗
║                                          ARQUITECTURA HEXAGONAL                                               ║
║                                                                                                               ║
║  ┌──────────────────────────────────┐   ┌───────────────────────────────────┐   ┌──────────────────────────┐  ║
║  │      ADAPTADORES DE ENTRADA      │   │        CAPA DE APLICACIÓN         │   │  ADAPTADORES DE SALIDA   │  ║
║  │                                  │   │                                   │   │                          │  ║
║  │  • DroneView (JavaFX)            │──>│  [Puertos de Entrada]             │──>│  • PostgresDroneRepo     │  ║
║  │    - Panel CRUD, Observer, Clima │   │  • Crear/Listar/Actualizar/       │   │    (PostgreSQL / JDBC)   │  ║
║  │    - Estrategias de Batería      │   │    EliminarDroneUseCase           │   │                          │  ║
║  │    - Secuencia Command de Misión │   │  • ConsultarClimaUseCase          │   │  • OpenMeteoAdapter      │  ║
║  │    - Control de Estados (State)  │   │  • CalcularConsumoUseCase         │   │    (HTTP REST Client)    │  ║
║  │    - Coordinación Vigilancia     │   │  • ManageDroneStateUseCase        │   │                          │  ║
║  │      (Mediator Pop-up)           │   │  • ExecuteMissionUseCase          │   │  • DatabaseConnection    │  ║
║  │                                  │   │                                   │   │    (Pool Singleton)      │  ║
║  │  • DroneController               │   │  [Servicios / Casos de Uso]       │   └──────────────────────────┘  ║
║  │    (Cache Map<ID, DroneWrapper>) │   │  • Crear/Listar/Act/ElimServicio  │                 │               ║
║  │                                  │   │  • ConsultarClimaServicio         │                 │               ║
║  │                                  │   │  • DroneStateService (State)      │                 ▼               ║
║  │                                  │   │  • MissionService (Mediator)      │   ┌──────────────────────────┐  ║
║  │                                  │   │                                   │   │   [Puertos de Salida]    │  ║
║  │                                  │   │  [Módulo Patrón Mediator]         │   │   • DroneRepository      │  ║
║  │                                  │   │  • DroneMediator (Interface)      │   │   • WeatherApiClientPort │  ║
║  │                                  │   │  • MissionCoordinator (Mediador)  │   └──────────────────────────┘  ║
║  │                                  │   │  • Components (Colleagues):       │                                 ║
║  │                                  │   │    - BatterySystem                │                                 ║
║  │                                  │   │    - CommunicationSystem          │                                 ║
║  │                                  │   │    - NavigationSystem (3 Sectores)│                                 ║
║  │                                  │   │    - SensorSystem                 │                                 ║
║  │                                  │   │                                   │                                 ║
║  │                                  │   │  [Servicios Patrón Command]       │                                 ║
║  │                                  │   │  • ProgramadorTareas (Invoker)    │                                 ║
║  │                                  │   │  • DroneOperacionService(Receiver)│                                 ║
║  │                                  │   │                                   │                                 ║
║  │                                  │   │  [Observadores Concretos]         │                                 ║
║  │                                  │   │  • DroneWeatherObserver (Observer)│                                 ║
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
║  │     - OffState (APAGADO), ReadyState (EN_ESPERA), FlyingState (VOLANDO), LandingState (ATERRIZANDO)     │  ║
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


