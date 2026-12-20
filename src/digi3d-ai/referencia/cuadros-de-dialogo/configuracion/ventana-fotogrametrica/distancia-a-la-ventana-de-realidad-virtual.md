# Distancia a la ventana de realidad virtual (m)
<!-- id: distancia-a-la-ventana-de-realidad-virtual -->

Indica la distancia en metros entre la posición de la cabeza registrada al centrar la ventana y el centro de la ventana de realidad virtual cuando el tipo de estéreo de la opción [Estereoscopía](estereoscopia.md) es **Realidad virtual**. La ventana se queda fija cuando se mueve la cabeza.

## Valores posibles

Un número real de 0,5 m a 5 m, ambos incluidos. El cuadro de diálogo muestra el valor con dos decimales.

Digi3D.AI limita el valor al intervalo de 0,5 m a 5 m al leerlo de la base de datos y al guardarlo. Si el valor leído no es un número, Digi3D.AI usa el valor por defecto.

Al pulsar **Aceptar**, Digi3D.AI guarda el valor y lo aplica en el siguiente fotograma a la sesión de realidad virtual que esté en marcha, sin reiniciar Digi3D.AI. Digi3D.AI registra la posición de la cabeza cuando coloca la ventana: la primera vez que recibe una posición válida de la cabeza y cada vez que se centra la ventana. Para medir la distancia desde la posición actual de la cabeza, ejecuta [CENTRAR\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md). La orden [DISTANCIA\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md) cambia y guarda el mismo valor. La página [Realidad virtual](../../../ventana-fotogrametrica/realidad-virtual.md) describe cómo se coloca la ventana en el visor.

<details>
<summary>Dónde se almacena</summary>

| Archivo | [Digi3DNET.db](../../../archivos/archivo-de-configuracion-digi3dnet.db.md) |
| :--- | :--- |
| Carpeta | `App\Configuration\Scroll` |
| Tabla | `Doubles` |
| Valor | `DistanciaVentanaRealidadVirtual` |
| Valor por defecto | 1.2 |

Estas sentencias SQL asignan el valor 2.0, exista o no la fila. Ejecútalas en el cuadro de diálogo [Configuración avanzada](../../configuracion-avanzada.md) y reinicia Digi3D.AI:

```sql
INSERT OR IGNORE INTO Keys (Path) VALUES ('App\Configuration\Scroll');
DELETE FROM Doubles WHERE Value = 'DistanciaVentanaRealidadVirtual' AND Key = (SELECT Id FROM Keys WHERE Path = 'App\Configuration\Scroll');
INSERT INTO Doubles (Key, Value, Data) SELECT Id, 'DistanciaVentanaRealidadVirtual', 2.0 FROM Keys WHERE Path = 'App\Configuration\Scroll';
```

</details>
