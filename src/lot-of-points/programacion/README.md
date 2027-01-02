# Programación
<!-- id: lot-of-points-programacion -->

Lot Of Points permite añadir comandos en C, C++ y Python mediante su kit de desarrollo de software (SDK).
Cada comando puede consultar las nubes abiertas, pedir un punto al usuario, seleccionar puntos, procesar nubes
por teselas y cargar un GeoPackage como capas. El programa llama a los comandos en el hilo de la interfaz. Las
peticiones al usuario son asíncronas y los cálculos se ejecutan en tareas en segundo plano.

El SDK de [C y C++](c-cpp/README.md) permite distribuir los comandos como bibliotecas de enlace dinámico
(DLL) de Windows de 64 bits. La cabecera de C es `lop_sdk.h`; la cabecera `lop/sdk.hpp` proporciona las clases
de C++.

[Python](python/README.md) ofrece las mismas operaciones del anfitrión mediante `lop.Host` y `lop.TaskHost`, y declara
botones con `@lop.command`. Los archivos de comandos se instalan en `%AppData%\lop\commands`.

Desde Lot Of Points 1.0.36, si el proceso de Lot Of Points termina durante la carga de una extensión, por ejemplo por
un fallo en el código de nivel de módulo de un guion o en `lop_register_extension`, el programa no carga la extensión
en el inicio siguiente. Si el usuario cierra Lot Of Points durante una carga que ha durado 60 segundos o más, el
programa trata la carga como bloqueada y tampoco carga la extensión. Consulta [Extensiones cuya carga anterior no
terminó](../gestor-de-extensiones.md#extensiones-cuya-carga-anterior-no-terminó).

Para distribuir los comandos a otros usuarios, publícalos en la [tienda de extensiones](publicar-en-la-tienda.md)
de lotofpoints.xyz. El usuario instala las extensiones desde el panel **Tienda**. Para los comandos que declaran
un módulo, Lot Of Points comprueba que una licencia activada en el equipo incluya ese módulo.

El panel **Python** permite ejecutar guiones para controlar el visor mediante `lop.viewer` y lanzar órdenes
con `lop.run_command`. El panel ejecuta el texto del editor; los comandos instalados se ejecutan desde sus
botones del ribbon.

Un [agente de inteligencia artificial](../agentes-de-ia.md) externo, como Claude Code, puede escribir e instalar
extensiones de Python mediante el servidor MCP (*Model Context Protocol*, protocolo de contexto de modelos) de
Lot Of Points, desde la versión 1.0.36.
