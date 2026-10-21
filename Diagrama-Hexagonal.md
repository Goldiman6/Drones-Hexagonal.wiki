```text
 ---------------------------------------------------------------------------------------------------------
|                                                HEXÁGONO                                                 |
|                                                                                                         |
|   ┌────────────────────────┐         ┌───────────────────────────────┐         ┌────────────────────┐   |
|   │  ADAPTADOR DE ENTRADA  │         │          APLICACIÓN           │         │ADAPTADORES DE SALID│   |
|   │                        │         │        (Casos de Uso)         │         │                    │   |
|   │  DroneController.java  │ ------> │  CrearDroneServicio           │ ------> │PostgresDroneRepo   │   |
|   │  (JavaFX UI:           │         │  ListarDronesServicio         │         │(PostgreSQL BD)     │   |
|   │   DroneView.java)      │         │  ActualizarDroneServicio      │         ├────────────────────┤   |
|   │                        │         │  EliminarDroneServicio        │         │OpenMeteoAdapter    │   |
|   │                        │         │  ConsultarClimaServicio       │ ------> │(Open-Meteo APIs:   │   |
|   │                        │         │                               │         │ Geocoding + Clima) │   |
|   └────────────────────────┘         └───────────────────────────────┘         └────────────────────┘   |
|                                                      │                                                  |
|                                                      ▼                                                  |
|                                                   DOMINIO                                               |
|               Modelos: Drone · Agricultura · Vigilancia · Weather · FlightEvaluation                    |
|               Patrón Observer: WeatherObserver · WeatherSubject                                         |
|               Patrón Chain: WeatherHandler · Temp · Hum · Wind · Press · Vis · Factory                  |
 ---------------------------------------------------------------------------------------------------------

```

<img width="1459" height="336" alt="image" src="https://github.com/user-attachments/assets/84d58539-ed65-4f64-a9f5-bf43c0e91c17" />
