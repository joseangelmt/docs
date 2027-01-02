# Gestor de extensiones
<!-- id: lot-of-points-gestor-de-extensiones -->

Las extensiones añaden comandos a Lot Of Points mediante bibliotecas de enlace dinámico (DLL) o archivos
de Python. Un comando puede pedir puntos, seleccionar puntos o [procesar nubes por teselas](algoritmos/README.md).
El gestor permite habilitar o deshabilitar cada extensión y sus comandos.

## Abrir el gestor

1. Pulsa **Configuración**, en el engranaje de la barra de título.
2. Selecciona **Extensiones** en el menú lateral.

La página aparece cuando hay comandos de extensiones instaladas y, desde Lot Of Points 1.0.36, también sin extensiones,
porque contiene el ajuste [Carpeta de paquetes de Python](programacion/python/paquetes.md#elegir-la-carpeta-de-paquetes).
El gestor agrupa los comandos por archivo y muestra el interruptor **Habilitada** y un interruptor por comando.
Deshabilitar una extensión retira todos sus botones; deshabilitar un comando retira ese botón.
Los controles de comandos permanecen desactivados mientras la extensión esté deshabilitada.

El programa aplica los cambios sin reiniciar y reconstruye las pestañas afectadas.
Lot Of Points mantiene cargada la DLL de un comando mientras el comando se ejecuta.
Un comando de Python en ejecución conserva las variables globales de su archivo cargado.

## Instalar extensiones

Para instalar una DLL:

1. Cierra Lot Of Points.
2. Crea `%AppData%\lop\algorithms` si la carpeta no existe.
3. Copia la DLL y sus dependencias en esa carpeta.
4. Abre Lot Of Points.

El programa busca primero en esa carpeta y después en `algorithms` de su instalación.
El programa carga las DLL por orden alfabético dentro de cada carpeta.
Las DLL deben exportar `lop_register_extension`; Lot Of Points no carga extensiones que exporten únicamente
`lop_register_commands` o `lop_register`. Consulta [Instalar y comprobar una DLL](programacion/c-cpp/instalar-y-comprobar.md).

Para instalar comandos de Python:

1. Crea `%AppData%\lop\commands` si la carpeta no existe.
2. Copia los archivos `.py` y sus iconos en esa carpeta.
3. Reinicia Lot Of Points.

El programa carga los archivos habilitados en un hilo de fondo y añade sus comandos después de los de las DLL.
Los comandos de Python que declaran la misma sección en la misma pestaña comparten esa sección.
Consulta [Python](programacion/python/README.md).

## Tienda de extensiones

La tienda de lotofpoints.xyz publica extensiones de Digi21 y de otros desarrolladores. Digi21 revisa cada versión
antes de publicarla. No hace falta registrar el equipo para ver el catálogo ni para instalar una extensión gratuita.
Para instalar una extensión de pago o pedir una demostración, el equipo tiene que estar registrado en una cuenta de
lotofpoints.xyz (**Configuración** > **Licencias** > **Activar este equipo**). Si el equipo no está registrado, Lot Of
Points ofrece activarlo cuando pulsas **Instalar** en una extensión de pago o **Pedir una demostración**.

1. Pulsa la pestaña **Tienda**, en el borde derecho de la ventana principal, para desplegar el panel **Tienda**. El
   panel no se puede cerrar y, si lo mueves, el programa conserva su posición. El panel muestra las extensiones en las
   listas **Instaladas** y **Disponibles**.
2. Selecciona una extensión. La ficha de la extensión seleccionada aparece dentro del panel, con las pestañas
   **Detalles**, **Instrucciones** y **Novedades**.
3. Pulsa **Instalar**, en la fila de la extensión o en su ficha, y confirma la instalación. El botón se llama
   **Instalar la versión X** cuando la extensión ya está instalada o la versión X no es la más reciente del catálogo.
4. Cierra Lot Of Points y vuelve a abrirlo. El programa carga las extensiones instaladas al iniciarse.

El cuadro **Buscar extensiones** filtra las dos listas por el nombre, el resumen, el desarrollador y el identificador de
cada extensión. Las extensiones ocultas no aparecen en el catálogo: pulsa **Buscar con un código de acceso** y escribe
el código o pega el enlace que te haya enviado el desarrollador. El botón **Actualizar el catálogo** vuelve a descargar
el catálogo.

Una extensión de pago necesita una licencia de su módulo activada en el equipo. Mientras la tienda no admita
pagos, el botón **Pedir una demostración** de la ficha crea una licencia de demostración para el equipo, si la
extensión tiene oferta de demostración. Cada cuenta y cada equipo pueden tener una demostración de cada módulo. Las
licencias del equipo aparecen en **Configuración** > **Licencias** y en la página **Mis licencias** de lotofpoints.xyz.

Lot Of Points guarda cada versión instalada en `%LocalAppData%\lop\extensions\<extensión>\<versión>`. Cada vez que
se inicia, el programa comprueba la firma de lotofpoints.xyz del manifiesto de cada versión y el resumen criptográfico de cada
archivo, y no carga una versión con archivos modificados, añadidos o eliminados. De cada extensión, el programa
carga la versión verificada más reciente que admite la versión instalada de Lot Of Points y que Digi21 no ha
retirado de la tienda.

Una compra permite usar las versiones de la extensión publicadas hasta la fecha de fin del soporte incluido en esa compra. Si el soporte terminó antes de la
publicación de la versión instalada, el programa no muestra los botones de los comandos de esa versión.

**Desinstalar** borra todas las versiones instaladas de la extensión. Si Lot Of Points tiene cargados archivos de la
extensión, el programa los borra la próxima vez que se inicia.
## Habilitación y configuración

Las extensiones nuevas aparecen habilitadas.
El programa recuerda las extensiones y los comandos deshabilitados.
Cada extensión se identifica por su nombre de archivo; conservar ese nombre mantiene su estado al actualizarla.
Al arrancar, el programa retira de los ajustes las extensiones que ya no existen en sus carpetas.

Un comando habilitado en el gestor puede tener su botón deshabilitado si no cumple los requisitos declarados.
Por ejemplo, un comando que requiere una nube visible no se puede iniciar cuando todas las nubes están ocultas.
Los botones de los comandos propios que necesitan un documento se deshabilitan cuando no hay ninguna nube abierta.

## Extensiones cuya carga anterior no terminó

Desde Lot Of Points 1.0.36, si Lot Of Points se cierra mientras carga una extensión (un guion de Python, una DLL o una
extensión de la tienda), en el inicio siguiente no carga esa extensión y sigue cargando las demás extensiones
habilitadas. La excepción es que cierres tú la ventana antes de que la carga dure 60 segundos, sin que se haya
producido un error inesperado: en ese caso, el programa vuelve a cargar la extensión.

El programa muestra este texto en un aviso de la ventana principal y, en cada inicio, en el panel **Salida**. En el
texto, *nombre* es el nombre del fichero de la extensión o, si es de la tienda, el nombre de la extensión:

> Lot Of Points no ha cargado la extensión *nombre* porque su carga no terminó la última vez. Puede ser un fallo de
> la extensión, o que Lot Of Points se cerrara en ese momento.

Si cierras el aviso, no vuelve a aparecer y la extensión sigue sin cargarse.

Para volver a cargar la extensión:

1. Pulsa **Cargarla en el próximo inicio** en el aviso. Si has cerrado el aviso, abre **Configuración** >
   **Extensiones** y activa el interruptor **Habilitada** de la extensión.
2. Reinicia Lot Of Points.

Si sustituyes o corriges el fichero de la extensión, Lot Of Points la carga en el inicio siguiente sin que solicites
la carga en el aviso ni habilites la extensión en **Configuración** > **Extensiones**.

## Abrir Lot Of Points sin extensiones

Desde Lot Of Points 1.0.36, si una extensión cierra el programa después de haberse cargado, ábrelo sin extensiones:
Lot Of Points no detecta ese caso y vuelve a cargar la extensión en cada inicio.

1. Cierra Lot Of Points.
2. Mantén pulsada la tecla `Ctrl` mientras abres Lot Of Points.
3. En la pregunta **¿Abrir Lot Of Points sin extensiones?**, pulsa **Sí**.

En una sesión iniciada sin extensiones, Lot Of Points no carga tus guiones de Python, tus DLL ni las extensiones de la
tienda. Los comandos incluidos en Lot Of Points siguen disponibles. El programa no guarda los cambios de la
disposición de los paneles.

Abrir el programa sin extensiones no cambia la configuración: en el siguiente inicio con extensiones, Lot Of Points
carga las extensiones habilitadas. Si sabes qué extensión cierra el programa, impide que Lot Of Points la cargue en
los inicios posteriores. Antes de cerrar la sesión sin extensiones:

* Si la extensión es de la tienda, pulsa **Desinstalar** en el panel **Tienda**.
* Si la extensión no es de la tienda, abre **Configuración** > **Extensiones** y desactiva el interruptor
  **Habilitada** de su fichero.
* Si la extensión no es de la tienda y su fichero no aparece en **Configuración** > **Extensiones**, borra el fichero
  de `%AppData%\lop\commands` o de `%AppData%\lop\algorithms`.

## Diagnósticos y cierre

El panel **Salida** muestra los problemas de carga con el prefijo «Extensiones:».
Lot Of Points conserva la primera declaración válida de cada identificador y muestra un aviso si encuentra otra declaración con ese identificador.
El programa publica cada aviso una vez por sesión.

Las extensiones ejecutan sus cálculos en tareas en segundo plano. Al cerrar Lot Of Points con tareas en marcha,
el programa pide confirmación. Si pulsas **Cerrar y cancelar las tareas**, el programa solicita su cancelación y
muestra «Cancelando las tareas en segundo plano antes de cerrar Lot Of Points…». El programa espera hasta
3 segundos a que terminen las tareas de las extensiones.
