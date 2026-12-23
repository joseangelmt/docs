# Virtual reality window width (m)
<!-- id: ancho-de-la-ventana-de-realidad-virtual -->
<!-- origen: 026dcdd4eaaa4f7008e0371ab5a7e7ba0950bb36 -->

Specifies the width in meters of the window that shows the photogrammetric window in the virtual reality headset when the stereo type of the [Stereoscopy](estereoscopia.md) option is **Virtual reality**. The height keeps the aspect ratio of the client area of the photogrammetric window.

## Possible values

A real number from 0.3 m to 3 m, both included. The dialog box shows the value with two decimals.

Digi3D.AI limits the value to the range from 0.3 m to 3 m when it reads the value from the database and when it saves it. If the value it reads is not a number, Digi3D.AI uses the default value.

When you click **OK**, Digi3D.AI saves the value and applies it in the next frame to the virtual reality session that is running, without restarting Digi3D.AI. The [VR\_WINDOW\_WIDTH](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md) command changes and saves the same value. The [Virtual reality](../../../ventana-fotogrametrica/realidad-virtual.md) page describes how the window is placed in the headset.

<details>
<summary>Where it is stored</summary>

| File | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Folder | `App\Configuration\Scroll` |
| Table | `Doubles` |
| Value | `AnchoVentanaRealidadVirtual` |
| Default value | 1.0 |

These SQL statements set the value 1.5, whether or not the row exists. Run them in the [Advanced configuration](../../configuracion-avanzada.md) dialog and restart Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Doubles WHERE Value = 'AnchoVentanaRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Doubles (Key, Value, Data) SELECT Id, 'AnchoVentanaRealidadVirtual', 1.5 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
