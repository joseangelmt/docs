# Passthrough en realidad virtual
<!-- id: passthrough-en-realidad-virtual -->

Indica si la ventana de realidad virtual se muestra sobre la imagen de los alrededores que compone el entorno de ejecución de OpenXR, por ejemplo la de las cámaras del visor (*passthrough*), cuando el tipo de estéreo de la opción [Estereoscopía](estereoscopia.md) es **Realidad virtual**. El *passthrough* depende de que el entorno de ejecución ofrezca el modo de fusión con el entorno `ALPHA_BLEND`.

## Valores posibles

* **Sí**. Si el entorno de ejecución de OpenXR ofrece el modo de fusión con el entorno `ALPHA_BLEND`, Digi3D.AI lo usa y la ventana se muestra sobre la imagen de los alrededores que compone el entorno de ejecución. Si el entorno de ejecución no ofrece `ALPHA_BLEND`, Digi3D.AI elige el modo de fusión como con el valor **No** y la opción no tiene efecto.
* **No**. Digi3D.AI usa el modo de fusión `OPAQUE` y la ventana se muestra sobre el fondo del visor. Si el entorno de ejecución no ofrece `OPAQUE`, Digi3D.AI usa el primer modo que el entorno de ejecución ofrece.

Con Meta Quest Link, el entorno de ejecución de OpenXR no ofrece `ALPHA_BLEND`, así que la opción no tiene efecto y la ventana se ve sobre el fondo del visor.

Al pulsar **Aceptar**, Digi3D.AI guarda el valor y lo aplica en el siguiente fotograma a la sesión de realidad virtual que esté en marcha, sin reiniciar Digi3D.AI. La página [Realidad virtual](../../../ventana-fotogrametrica/realidad-virtual.md) describe la sesión de realidad virtual.

<details>
<summary>Dónde se almacena</summary>

| Archivo | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Carpeta | `App\Configuration\Scroll` |
| Tabla | `Ints` |
| Valor | `PassthroughRealidadVirtual` |
| Valor por defecto | 1 |

Estas sentencias SQL asignan el valor 0, exista o no la fila. Ejecútalas en el cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) y reinicia Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Ints WHERE Value = 'PassthroughRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Ints (Key, Value, Data) SELECT Id, 'PassthroughRealidadVirtual', 0 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
