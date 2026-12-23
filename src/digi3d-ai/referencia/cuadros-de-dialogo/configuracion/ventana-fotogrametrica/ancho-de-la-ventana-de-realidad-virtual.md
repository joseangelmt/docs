# Ancho de la ventana de realidad virtual (m)
<!-- id: ancho-de-la-ventana-de-realidad-virtual -->

Indica el ancho en metros de la ventana que muestra la ventana fotogramétrica en el visor de realidad virtual cuando el tipo de estéreo de la opción [Estereoscopía](estereoscopia.md) es **Realidad virtual**. El alto conserva la relación de aspecto del área cliente de la ventana fotogramétrica.

## Valores posibles

Un número real de 0,3 m a 3 m, ambos incluidos. El cuadro de diálogo muestra el valor con dos decimales.

Digi3D.AI limita el valor al intervalo de 0,3 m a 3 m al leerlo de la base de datos y al guardarlo. Si el valor leído no es un número, Digi3D.AI usa el valor por defecto.

Al pulsar **Aceptar**, Digi3D.AI guarda el valor y lo aplica en el siguiente fotograma a la sesión de realidad virtual que esté en marcha, sin reiniciar Digi3D.AI. La orden [ANCHO\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md) cambia y guarda el mismo valor. La página [Realidad virtual](../../../ventana-fotogrametrica/realidad-virtual.md) describe cómo se coloca la ventana en el visor.

<details>
<summary>Dónde se almacena</summary>

| Archivo | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Carpeta | `App\Configuration\Scroll` |
| Tabla | `Doubles` |
| Valor | `AnchoVentanaRealidadVirtual` |
| Valor por defecto | 1.0 |

Estas sentencias SQL asignan el valor 1.5, exista o no la fila. Ejecútalas en el cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) y reinicia Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Doubles WHERE Value = 'AnchoVentanaRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Doubles (Key, Value, Data) SELECT Id, 'AnchoVentanaRealidadVirtual', 1.5 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
