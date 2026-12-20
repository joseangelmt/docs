# Virtual reality passthrough
<!-- id: passthrough-en-realidad-virtual -->
<!-- origen: 26de36250aea3e01d4bb33913e3bb9756efcf49b -->

Specifies whether the virtual reality window is shown over the image of the surroundings that the OpenXR runtime composes, for example the image from the cameras of the headset (*passthrough*), when the stereo type of the [Stereoscopy](estereoscopia.md) option is **Virtual reality**. Passthrough depends on the runtime offering the `ALPHA_BLEND` environment blend mode.

## Possible values

* **Yes**. If the OpenXR runtime offers the `ALPHA_BLEND` environment blend mode, Digi3D.AI uses it and the window is shown over the image of the surroundings that the runtime composes. If the runtime does not offer `ALPHA_BLEND`, Digi3D.AI chooses the blend mode as with the **No** value and the option has no effect.
* **No**. Digi3D.AI uses the `OPAQUE` blend mode and the window is shown over the background of the headset. If the runtime does not offer `OPAQUE`, Digi3D.AI uses the first mode that the runtime offers.

With Meta Quest Link, the OpenXR runtime does not offer `ALPHA_BLEND`, so the option has no effect and the window appears over the background of the headset.

When you click **OK**, Digi3D.AI saves the value and applies it in the next frame to the virtual reality session that is running, without restarting Digi3D.AI. The [Virtual reality](../../../ventana-fotogrametrica/realidad-virtual.md) page describes the virtual reality session.

<details>
<summary>Where it is stored</summary>

| File | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Folder | `App\Configuration\Scroll` |
| Table | `Ints` |
| Value | `PassthroughRealidadVirtual` |
| Default value | 1 |

These SQL statements set the value 0, whether or not the row exists. Run them in the [Advanced configuration](../../configuracion-avanzada.md) dialog and restart Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Ints WHERE Value = 'PassthroughRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Ints (Key, Value, Data) SELECT Id, 'PassthroughRealidadVirtual', 0 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
