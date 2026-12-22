# Thread priority
<!-- id: prioridad-del-hilo -->
<!-- origen: 3406c1a028b1033425796b095c59e7ef9d0106a0 -->

Specifies the priority of the worker thread communicating with encoders in the background. A higher priority improves input device response but uses more computer resources.

Only the Rest4 and TopoMouse Serie input devices use the **Thread priority** option. The other devices in [Configuration of input devices](../../configuracion-de-dispositivos-de-entrada.md) do not use this option.

## Possible values

* **Minimum**.
* **Below normal**.
* **Normal**.
* **Above normal**.
* **Highest**.

<details>
<summary>Where it is stored</summary>

| File | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Folder | `Digi3D\IO\TarjDigi3D` |
| Table | `Ints` |
| Value | `Prioridad` |
| Default value | 2 |

These SQL statements set the value 2, whether or not the row exists. Run them in the [Advanced configuration](../../configuracion-avanzada.md) dialog and restart Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('Digi3D\IO\TarjDigi3D');
DELETE FROM Ints WHERE Value = 'Prioridad' AND Key = (SELECT Id FROM Keys WHERE Path = 'Digi3D\IO\TarjDigi3D');
INSERT INTO Ints (Key, Value, Data) SELECT Id, 'Prioridad', 2 FROM Keys WHERE Path = 'Digi3D\IO\TarjDigi3D';
```

</details>
