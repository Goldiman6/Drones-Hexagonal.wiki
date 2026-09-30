```text
 -----------------------------------------------------------------------------
|                                 HEXÁGONO                                    |
|                                                                             |
|   ---------------        -------------------------        ---------------   |
|  | ADAPTADOR     |      | APLICACIÓN              |      | ADAPTADOR     |  |
|  | DE ENTRADA    | ---> | (Casos de Uso)          | ---> | DE SALIDA     |  |
|  |               |      |                         |      |               |  |
|  |DroneController|      | BuscarDroneServicio     |      |PostgresDrone  |  |
|  |.java          |      | CrearDroneServicio      |      |Repository     |  |
|  |(JavaFX UI)    |      | ListarDronesServicio    |      |               |  |
|  |               |      | ActualizarDroneServicio |      |               |  |
|  |               |      | EliminarDroneServicio   |      |               |  |
|   ---------------        -------------------------        ---------------   |
|                                                                             |
|                                 DOMINIO                                     |
|                      Drone · Agricultura · Vigilancia                       |
 -----------------------------------------------------------------------------

<img width="1470" height="366" alt="image" src="https://github.com/user-attachments/assets/34d73cd7-a578-4d89-928a-c8f19a71760f" />

```