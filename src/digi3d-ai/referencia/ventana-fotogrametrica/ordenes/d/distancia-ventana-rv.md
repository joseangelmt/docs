# DISTANCIA\_VENTANA\_RV
<!-- id: distancia-ventana-rv -->

Asigna la distancia en metros entre la posición de la cabeza registrada al centrar la ventana y el centro de la ventana de realidad virtual, de 0,5 m a 5 m, ambos incluidos. Parámetro: la distancia escrita con punto decimal (por ejemplo, 1.2), o los metros que se suman a la distancia actual o se restan de ella, precedidos de + o - (por ejemplo, -0.2). El valor se limita al intervalo admitido y se guarda en la configuración, y la sesión en marcha lo usa en el siguiente fotograma que dibuja. Sin parámetro, muestra la distancia actual.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | Distancia entre la posición de la cabeza registrada al centrar la ventana y el centro de la ventana de realidad virtual en metros, escrita con punto decimal, por ejemplo `1.2`. Si el número lleva `+` o `-` delante, la orden suma o resta esos metros a la distancia actual, por ejemplo `-0.2`. | Sí |

Sin parámetro, la orden no cambia la distancia y muestra la distancia actual. La orden usa solo el primer parámetro. El número no puede llevar separador de miles ni coma decimal. Una distancia negativa no se puede escribir, porque `-` delante del número indica una resta.

### Ejemplos:

```
DISTANCIA_VENTANA_RV 1.2
DISTANCIA_VENTANA_RV -0.2
```

## Observaciones

La orden cambia y guarda el valor de la opción [Distancia a la ventana de realidad virtual (m)](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md). La orden no necesita una sesión de realidad virtual en marcha: si hay una, la sesión aplica la nueva distancia en el siguiente fotograma. Digi3D.AI mide la distancia desde la posición de la cabeza registrada al colocar la ventana; para medirla desde la posición actual de la cabeza, ejecuta [CENTRAR\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md).

Si el valor, o la suma o la resta con la distancia actual, queda fuera del intervalo de 0,5 m a 5 m, la orden usa el extremo más cercano.

Si no se indica ningún parámetro o el parámetro es un número válido, la orden imprime el mensaje «Distancia a la ventana de realidad virtual: *distancia* m (de *mínimo* m a *máximo* m).», con los tres números escritos con dos decimales, y lo muestra en un globo informativo. *distancia* es el valor ya limitado al intervalo.

Si el parámetro no es un número, la orden no cambia la distancia, reproduce el sonido de error y muestra en un globo de error el mensaje «El parámetro debe ser un número de metros escrito con punto decimal, opcionalmente precedido de + o - para sumar ese número al valor actual o restarlo del valor actual, y se ha recibido «*texto*».», donde *texto* es el parámetro escrito.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [ANCHO\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/a/ancho-ventana-rv.md)<br>[CENTRAR\_VENTANA\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/centrar-ventana-rv.md)<br>[INICIAR\_SESION\_RV](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/iniciar-sesion-rv.md) |
| Nombre interno | {E52324C4-DCB0-4A33-81D3-DBF210B1D008} |
