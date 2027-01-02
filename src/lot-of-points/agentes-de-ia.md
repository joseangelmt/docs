# Agentes de IA
<!-- id: lot-of-points-agentes-de-ia -->

Un agente de inteligencia artificial (IA) externo, como Claude Code, puede conectarse al servidor MCP (*Model Context
Protocol*, protocolo de contexto de modelos) de Lot Of Points. El agente ejecuta código Python para consultar y
modificar las nubes abiertas, la selección y la vista, y para lanzar comandos. Desde Lot Of Points 1.0.36, el agente
también puede crear e instalar extensiones de Python, leer el panel **Salida** y pedir una imagen de la vista 3D.

## Activar el servidor

1. Pulsa **Configuración**, en el engranaje de la barra de título.
2. Selecciona **Asistente de IA** en el menú lateral.
3. Activa el interruptor **Activado** del grupo **Servidor MCP**.
4. Comprueba que el panel **Salida** muestra «Servidor MCP escuchando en http://127.0.0.1:4458/mcp».

Lot Of Points recuerda el ajuste e inicia el servidor cada vez que abres el programa. El servidor responde
únicamente con el programa abierto y no usa el proveedor ni la clave de API (interfaz de programación de
aplicaciones) configurados para el asistente de IA.

Si **Salida** muestra «El puerto 4458 de 127.0.0.1 está en uso. El servidor MCP no se ha iniciado.», cierra el
programa que usa ese puerto, que puede ser otra instancia de Lot Of Points, o escribe otro número en **Puerto**.

## Conectar Claude Code

Instala Claude Code en el mismo equipo que Lot Of Points.

1. En el grupo **Servidor MCP**, pulsa el botón **Copiar** de **Claude Code**. Lot Of Points copia al portapapeles
   una orden con el puerto configurado y el token de autenticación, la credencial que exige el servidor:

   ```
   claude mcp add --transport http lop http://127.0.0.1:4458/mcp --header "Authorization: Bearer <token>"
   ```

2. Abre una consola en la carpeta en la que vas a trabajar con Claude Code.
3. Pega la orden y ejecútala. Claude Code guarda el servidor con el nombre `lop` solo para esa carpeta. Para usar el
   servidor desde cualquier carpeta, añade `--scope user` al final de la orden.
4. Abre Claude Code en esa carpeta y escribe una petición sobre la nube abierta.

## Conectar otro cliente MCP

El cliente tiene que ejecutarse en el mismo equipo y admitir el transporte HTTP (protocolo de transferencia de
hipertexto) de MCP. Configura el cliente con estos datos:

| Dato | Valor |
|---|---|
| Dirección | `http://127.0.0.1:4458/mcp`, con el número de **Puerto** configurado |
| Puerto | El de **Puerto**; el predeterminado es 4458 |
| Cabecera | `Authorization: Bearer <token>` |

La tarjeta **Token** no muestra el token. Para obtener el token, pulsa **Copiar** en **Claude Code**, pega la orden
en un editor de texto y copia el texto que hay entre `Bearer ` y las comillas finales.

El servidor atiende peticiones POST de HTTP. No admite el envío de eventos desde el servidor (SSE, *Server-Sent
Events*) ni las sesiones de MCP.

## Pedir una extensión

Una [extensión](gestor-de-extensiones.md) añade comandos al ribbon de Lot Of Points.

1. Abre Lot Of Points con el servidor activado.
2. Describe al agente el comando que necesitas. Por ejemplo:
   * «Crea en Lot Of Points una extensión con un botón que clasifique como vegetación alta los puntos sin clasificar
     que estén a más de 2 metros sobre el terreno».
   * «Añade a Lot Of Points un botón que me pida dos puntos y escriba en el panel Salida la distancia horizontal y el
     desnivel entre ellos».
3. Lee en Lot Of Points el cuadro **¿Instalar la extensión «nombre»?**. El texto situado bajo **Descripción escrita
   por el agente de IA:** es del agente y puede no coincidir con lo que hace el código.
4. Pulsa **Ver el código** y revisa el código. **Volver** muestra de nuevo la descripción.
5. Pulsa **Instalar** para aceptar la extensión o **Cancelar** para rechazarla.

> **Aviso:** la extensión es código Python que se ejecuta con los permisos de tu cuenta de Windows, al instalarla y en
> cada inicio de Lot Of Points mientras la extensión esté activada. Revisa el código antes de pulsar **Instalar**.

Lot Of Points pide esta confirmación en cada instalación, aunque **Confirmar las operaciones peligrosas** esté
desactivado. Los comandos de una extensión instalada no piden la confirmación de las operaciones peligrosas, tampoco
cuando los lanza el agente.

Si la extensión sustituye a otra con el mismo nombre de fichero, el cuadro lo indica. Si la extensión sustituida está
desactivada, el cuadro avisa además de que la instalación activa la versión nueva.

Los comandos aparecen en el ribbon sin reiniciar, salvo los que hayas desactivado en **Extensiones**. Los paneles y
los cuadros de diálogo de una extensión aparecen o se actualizan al reiniciar Lot Of Points.

Si la extensión necesita paquetes que Lot Of Points no incluye, consulta
[Paquetes de Python](programacion/python/paquetes.md).

## Fichero de la extensión

Lot Of Points guarda cada extensión que instala un agente en un fichero `.py` de `%AppData%\lop\commands`. El agente
elige el nombre, que empieza por una letra y contiene letras minúsculas sin tilde, cifras y guiones bajos.

Para modificar una extensión, pide el cambio al agente, que instala la versión nueva con el mismo nombre de fichero.
Para editar a mano el fichero de la extensión:

1. Abre el fichero con un editor de texto.
2. Guarda los cambios.
3. Reinicia Lot Of Points.

Si el agente instala una extensión con el mismo nombre de fichero, la instalación sustituye tus cambios.

Para desactivar una extensión:

1. Pulsa **Configuración**, en el engranaje de la barra de título.
2. Selecciona **Extensiones** en el menú lateral.
3. Desactiva el interruptor **Habilitada** del fichero de la extensión.

Para eliminar una extensión:

1. Cierra Lot Of Points.
2. Borra el fichero `.py` de la extensión.
3. Abre Lot Of Points.

## Si la instalación falla

La instalación falla si el guion no se carga o si un identificador de comando está repetido. En ese caso, Lot Of
Points restaura la versión anterior del fichero o, si la extensión es nueva, borra el fichero. El panel **Salida**
muestra el motivo y el agente recibe los errores, con los que puede corregir el código y pedir otra instalación.

Si modificas o borras el fichero mientras Lot Of Points lo carga, el programa no deshace tu cambio. Cuando había una
versión anterior, Lot Of Points la conserva en un fichero terminado en `.previous` e indica su ruta en **Salida**.

Si Lot Of Points no puede restaurar o borrar el fichero, o se cierra antes de terminar la instalación, intenta
deshacer la instalación en el siguiente inicio.

## Límites de tiempo de la carga

Los límites se aplican al instalar una extensión, no al iniciar Lot Of Points:

| Tiempo | Qué ocurre |
|---|---|
| 60 segundos desde que empieza la ejecución del guion | Lot Of Points solicita interrumpir el código que el guion ejecuta al cargarse. |
| Hasta 60 segundos más | Si el guion está importando una librería, la interrupción se aplaza. |
| 150 segundos desde que empieza la carga de las extensiones | Si la carga no ha terminado, la instalación falla. |

Lot Of Points no puede interrumpir una llamada bloqueada en código nativo, como la de una librería que no devuelve el
control. Cuando la instalación falla a los 150 segundos:

1. Espera a que termine la carga. Lot Of Points deshace entonces la instalación.
2. Si la carga no termina, cierra Lot Of Points y vuelve a abrirlo. El programa deshace la instalación antes de cargar
   las extensiones.

Lot Of Points rechaza otras instalaciones mientras la carga sigue bloqueada. Si una interrupción llega mientras el
guion importa una librería, puede que tengas que reiniciar Lot Of Points.

Si una extensión ya instalada bloquea la carga al iniciar el programa, espera hasta que hayan transcurrido al menos 60
segundos desde el comienzo de la carga de la extensión, cierra Lot Of Points y vuelve a abrirlo. El programa [no carga
esa extensión](gestor-de-extensiones.md#extensiones-cuya-carga-anterior-no-terminó).

En una sesión [abierta sin extensiones](gestor-de-extensiones.md#abrir-lot-of-points-sin-extensiones), Lot Of Points
no instala las extensiones que pide el agente.

## Seguridad

* El servidor está desactivado de forma predeterminada.
* El servidor solo acepta conexiones del propio equipo (`127.0.0.1`) y rechaza las peticiones que envían las páginas
  web de otros sitios.
* Cada petición tiene que incluir el token. Cualquier programa que tenga el token puede usar las herramientas del
  servidor, así que no publiques ni compartas el token.

Con **Confirmar las operaciones peligrosas** activado, Lot Of Points pide confirmación en el cuadro
**Lot Of Points: confirmación de seguridad** antes de ejecutar código del agente que borre o clasifique puntos,
escriba o borre archivos, ejecute programas o acceda a la red. El programa detecta estas operaciones por sus nombres
en el código, así que no detecta todas las formas de invocarlas. Si pulsas **Permitir sin más confirmaciones, durante
esta conversación, los guiones de Python y las descargas que pida el asistente**, el permiso del agente externo dura
hasta que el servidor se detiene.

Cuando el agente pide una imagen de la vista 3D con `capture_view`, Lot Of Points pide permiso en el cuadro
**Lot Of Points: confirmación de seguridad**. Lo pide en cada captura, aunque **Confirmar las operaciones peligrosas**
esté desactivado. La imagen muestra la vista tal como se ve en el momento de la captura, con un máximo de 1600 píxeles
en su lado mayor. El agente puede enviar la imagen a su proveedor de IA. Lot Of Points no guarda la imagen en ningún
fichero.

Desde Lot Of Points 1.0.36, si un agente externo pide permiso y la ventana de Lot Of Points que muestra el cuadro de
permiso no es la ventana activa, el botón de esa ventana en la barra de tareas de Windows parpadea hasta que activas
la ventana.

El asistente del panel **Chat con IA** de Lot Of Points también puede capturar la vista 3D desde la versión 1.0.36. El
asistente pide permiso para enviar las imágenes de la vista 3D la primera vez que la captura en cada conversación. Por
cada imagen que captura el asistente, Lot Of Points añade al panel **Chat con IA** la línea «Imagen de la vista
capturada para enviar a *destinatario*». El destinatario es el proveedor de IA seguido, entre paréntesis, del nombre
del servidor de la dirección del proveedor, por ejemplo «Claude (api.anthropic.com)». Cuando un agente externo
solicita una captura de la vista 3D, Lot Of Points pide permiso para esa captura y no añade ningún mensaje al panel
**Chat con IA**.

Para regenerar el token:

1. Abre **Configuración** > **Asistente de IA**.
2. Pulsa **Regenerar** en **Token**. Lot Of Points reinicia el servidor, que rechaza el token anterior.
3. Abre una consola en la carpeta en la que registraste el servidor y ejecuta `claude mcp remove lop`.
4. Pulsa **Copiar** en **Claude Code** y ejecuta la orden nueva. Si usas otro cliente, cambia su token.

## Herramientas disponibles para el agente

| Herramienta | Qué hace |
|---|---|
| `run_python` | Ejecuta código Python en el intérprete de Lot Of Points y devuelve lo que imprime y los errores. |
| `list_commands` | Lista los comandos con su identificador, rótulo, origen, si se pueden lanzar ahora y su página de ayuda. Desde la versión 1.0.36, indica también las extensiones que Lot Of Points no ha cargado porque su carga no terminó la última vez, salvo las que has desactivado. |
| `get_api_reference` | Devuelve la referencia de la API de Python del programa en ejecución. |
| `install_extension_script` | Instala una extensión de Python, con tu confirmación, y la carga sin reiniciar. Desde la versión 1.0.36. |
| `read_output` | Devuelve las últimas líneas del panel **Salida**. Desde la versión 1.0.36. |
| `capture_view` | Devuelve una imagen de la vista 3D, con tu permiso. Desde la versión 1.0.36. |
| `list_sdk_examples` | Lista los ficheros de los ejemplos oficiales del kit de desarrollo de software (SDK). |
| `read_sdk_example` | Devuelve el texto de un fichero de los ejemplos. |
| `search_sdk_examples` | Busca un texto en los ejemplos. |

Las tres herramientas de ejemplos solo están disponibles si **Consultar los ejemplos del kit de desarrollo de software
(SDK)** está activado cuando se inicia el servidor.
