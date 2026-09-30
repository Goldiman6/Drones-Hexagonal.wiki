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

```

<img width="1459" height="336" alt="image" src="https://github.com/user-attachments/assets/84d58539-ed65-4f64-a9f5-bf43c0e91c17" />
