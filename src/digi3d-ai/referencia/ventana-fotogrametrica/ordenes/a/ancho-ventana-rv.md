# ANCHO\_VENTANA\_RV
<!-- id: ancho-ventana-rv -->

Asigna el ancho de la ventana de realidad virtual en metros, de 0,3 m a 3 m, ambos incluidos. Parámetro: el ancho escrito con punto decimal (por ejemplo, 1.5), o los metros que se suman al ancho actual o se restan de él, precedidos de + o - (por ejemplo, +0.1). El valor se limita al intervalo admitido y se guarda en la configuración, y la sesión en marcha lo usa en el siguiente fotograma que dibuja. Sin parámetro, muestra el ancho actual.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | Ancho de la ventana de realidad virtual en metros, escrito con punto decimal, por ejemplo `1.5`. Si el número lleva `+` o `-` delante, la orden suma o resta esos metros al ancho actual, por ejemplo `+0.1`. | Sí |

Sin parámetro, la orden no cambia el ancho y muestra el ancho actual. La orden usa solo el primer parámetro. El número no puede llevar separador de miles ni coma decimal. Un ancho negativo no se puede escribir, porque `-` delante del número indica una resta.

### Ejemplos:

```
ANCHO_VENTANA_RV 1.5
ANCHO_VENTANA_RV +0.1
```

## Observaciones

La orden cambia y guarda el valor de la opción [Ancho de la ventana de realidad virtual (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md). La orden no necesita una sesión de realidad virtual en marcha: si hay una, la sesión aplica el nuevo ancho en el siguiente fotograma.

Si el valor, o la suma o la resta con el ancho actual, queda fuera del intervalo de 0,3 m a 3 m, la orden usa el extremo más cercano.

Si no se indica ningún parámetro o el parámetro es un número válido, la orden imprime el mensaje «Ancho de la ventana de realidad virtual: *ancho* m (de *mínimo* m a *máximo* m).», con los tres números escritos con dos decimales, y lo muestra en un globo informativo. *ancho* es el valor ya limitado al intervalo.

Si el parámetro no es un número, la orden no cambia el ancho, reproduce el sonido de error y muestra en un globo de error el mensaje «El parámetro debe ser un número de metros escrito con punto decimal, opcionalmente precedido de + o - para sumar ese número al valor actual o restarlo del valor actual, y se ha recibido «*texto*».», donde *texto* es el parámetro escrito.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [DISTANCIA\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/d/distancia-ventana-rv.md)<br>[CENTRAR\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[INICIAR\_SESION\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md) |
| Nombre interno | {63ADF384-9725-4865-ADF4-A4DA3B43560C} |
