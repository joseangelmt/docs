# Virtual reality window distance (m)
<!-- id: distancia-a-la-ventana-de-realidad-virtual -->
<!-- origen: 0f7d01f6ca081ee57b1561041acdc46eb0a0c5ef -->

Specifies the distance in meters between the head position recorded when the window is centered and the center of the virtual reality window when the stereo type of the [Stereoscopy](estereoscopia.md) option is **Virtual reality**. The window stays fixed when the head moves.

## Possible values

A real number from 0.5 m to 5 m, both included. The dialog box shows the value with two decimals.

Digi3D.AI limits the value to the range from 0.5 m to 5 m when it reads the value from the database and when it saves it. If the value it reads is not a number, Digi3D.AI uses the default value.

When you click **OK**, Digi3D.AI saves the value and applies it in the next frame to the virtual reality session that is running, without restarting Digi3D.AI. Digi3D.AI records the head position when it places the window: the first time it receives a valid head position and every time the window is centered. To measure the distance from the current position of the head, run [CENTER\_VR\_WINDOW](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md). The [VR\_WINDOW\_DISTANCE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) command changes and saves the same value. The [Virtual reality](../../../ventana-fotogrametrica/realidad-virtual.md) page describes how the window is placed in the headset.

<details>
<summary>Where it is stored</summary>

| File | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Folder | `App\Configuration\Scroll` |
| Table | `Doubles` |
| Value | `DistanciaVentanaRealidadVirtual` |
| Default value | 1.2 |

These SQL statements set the value 2.0, whether or not the row exists. Run them in the [Advanced configuration](../../configuracion-avanzada.md) dialog and restart Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Doubles WHERE Value = 'DistanciaVentanaRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Doubles (Key, Value, Data) SELECT Id, 'DistanciaVentanaRealidadVirtual', 2.0 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
