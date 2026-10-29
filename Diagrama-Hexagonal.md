```text
 ╔═══════════════════════════════════════════════════════════════════════════════════════════════════════════╗
 ║                                         ARQUITECTURA HEXAGONAL                                            ║
 ║                                                                                                           ║
 ║  ┌─────────────────────────────────┐   ┌───────────────────────────────────┐   ┌───────────────────────┐  ║
 ║  │      ADAPTADORES DE ENTRADA     │   │        CAPA DE APLICACIÓN         │   │ ADAPTADORES DE SALIDA │  ║
 ║  │                                 │   │                                   │   │                       │  ║
 ║  │  • DroneView (JavaFX)           │──>│  [Puertos de Entrada]             │──>│  • PostgresDroneRepo  │  ║
 ║  │  • DroneController             │   │  • Crear/Listar/Actualizar/       │   │    (PostgreSQL / JDBC)│  ║
 ║  │                                 │   │    EliminarDroneUseCase           │   │                       │  ║
 ║  │                                 │   │  • ConsultarClimaUseCase          │   │  • OpenMeteoAdapter   │  ║
 ║  │                                 │   │                                   │   │    (HTTP REST Client) │  ║
 ║  │                                 │   │  [Servicios / Casos de Uso]       │   │                       │  ║
 ║  │                                 │   │  • Crear/Listar/Act/ElimServicio  │   │  • DatabaseConnection │  ║
 ║  │                                 │   │  • ConsultarClimaServicio         │   │    (Pool Singleton)   │  ║
 ║  │                                 │   │                                   │   └───────────────────────┘  ║
 ║  │                                 │   │  [Servicios Patrón Command]       │               │              ║
 ║  │                                 │   │  • ProgramadorTareas (Invoker)    │               │              ║
 ║  │                                 │   │  • DroneOperacionService (Receiver│               ▼              ║
 ║  │                                 │   │    / Wrapper del Drone)           │   ┌───────────────────────┐  ║
 ║  │                                 │   │                                   │   │  [Puertos de Salida]  │  ║
 ║  │                                 │   │  [Observadores Concretos]         │   │  • DroneRepository    │  ║
 ║  │                                 │   │  • WeatherDroneObserver           │   │  • WeatherApiClient   │  ║
 ║  └─────────────────────────────────┘   └───────────────────────────────────┘   └───────────────────────┘  ║
 ║                                                          │                                                ║
 ║                                                          ▼                                                ║
 ║                                                NÚCLEO DEL DOMINIO                                         ║
 ║               ┌──────────────────────────────────────────────────────────────────────────┐                ║
 ║               │ • modelo: Drone, Agricultura, Vigilancia, Piloto, Sensor, Mision         │                ║
 ║               │ • weather: Weather, WeatherObserver, WeatherSubject                      │                ║
 ║               │ • weather.chain: WeatherHandler (Temp, Hum, Wind, Press, Vis), Factory   │                ║
 ║               │ • strategy: ConsumoStrategy (Ahorro, Normal, AltoRendimiento), Ruta      │                ║
 ║               │ • command: DroneCommand (Foto, Escaneo, Temperatura)                     │                ║
 ║               └──────────────────────────────────────────────────────────────────────────┘                ║
 ╚═══════════════════════════════════════════════════════════════════════════════════════════════════════════╝

```


