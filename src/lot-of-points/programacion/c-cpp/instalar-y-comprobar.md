# Instalar y comprobar una DLL
<!-- id: lot-of-points-sdk-instalar -->

Lot Of Points 1.0.35 carga una biblioteca de enlace dinámico (DLL) de extensión que exporta `lop_register_extension`
y está compilada con la versión 0.11 o 0.10 del kit de desarrollo de software (SDK).

Si tienes una DLL compilada con el SDK 0.2, que exporta `lop_register_commands`, Lot Of Points no la carga y escribe en
**Salida** el aviso «declara sus comandos con lop_register_commands, de la version 0.2 del SDK, que esta version no carga».

## Instalar

1. Compila la DLL para Windows de 64 bits.
2. Cierra Lot Of Points antes de sustituir una DLL cargada.
3. Crea `%AppData%\lop\algorithms` si la carpeta no existe.
4. Copia la DLL y sus dependencias en esa carpeta.
5. Abre Lot Of Points.

Lot Of Points busca las dependencias de cada DLL con las opciones de carga de Windows que incluyen la carpeta de la DLL
y los directorios predeterminados del sistema.
El programa carga primero las DLL de `%AppData%\lop\algorithms`, después las de `algorithms` de la instalación y
después las de las extensiones instaladas desde la tienda, por orden alfabético en cada carpeta.
La primera declaración válida de un identificador de comando tiene prioridad.

## Comprobar

1. Abre **Configuración** y selecciona **Extensiones**.
2. Comprueba que la extensión y sus comandos están habilitados.
3. Comprueba los botones en las pestañas declaradas.
4. Abre una nube que cumpla los requisitos del comando.
5. Lanza el comando y consulta **Salida** y, si el comando inicia una tarea, el panel **Tareas en segundo plano**.
6. Pulsa **Deshacer** en la barra de título si el comando ha confirmado una edición y quieres revertirla.

La sección **Utilidades** de `lop_examples.dll` aparece en **Visualización**,
**Selección** y **Clasificación de puntos**.
Un botón habilitado en el gestor puede quedar deshabilitado en el ribbon por los requisitos
`LOP_REQUIRES_*`.

## Si la DLL no aparece

1. Comprueba la ubicación del archivo y su arquitectura de 64 bits.
2. Comprueba que la DLL exporta `lop_register_extension` sin decoración de nombres.
3. Comprueba que la función devuelve `LOP_OK` con la versión del SDK de su cabecera y declara al menos un comando,
   un panel o un cuadro de diálogo válido.
4. Consulta los avisos de **Salida**.

Para inspeccionar las exportaciones, ejecuta `dumpbin /exports mi_dll.dll` desde un entorno que disponga
de esa herramienta. En C++, usa `LOP_SDK_EXTENSION` como explica la [página de C++](cpp.md).

Los avisos llevan el prefijo «Extensiones:» y la ruta del archivo.
El programa escribe algunos avisos sin tildes; estos fragmentos reproducen su texto:

| Fragmento del aviso | Causa |
|---|---|
| `no se puede cargar (error 126)` | Windows no encuentra una dependencia. |
| `no se puede cargar (error 193)` | Windows rechaza el formato del ejecutable; comprueba su arquitectura. |
| `declara sus comandos con lop_register_commands, de la version 0.2 del SDK, que esta version no carga` | La DLL se compiló con el SDK 0.2; compílala con el SDK 0.11. |
| `declara algoritmos por teselas con lop_register, que esta version no carga` | Sus comandos deben declararse con `lop_register_extension` y llamar a `process_tiles`. |
| `lop_register_extension ha fallado al registrar los comandos con las versiones 0.11 y 0.10 del SDK` | La función devuelve un valor distinto de `LOP_OK` con las dos versiones, por ejemplo porque la DLL se compiló con otra versión del SDK. |
| `declara comandos, paneles, cuadros de dialogo, paneles de comando o disposiciones de cuadros del visor de realidad virtual con un array nulo` | Un recuento de `lop_extension` es mayor que 0 y su array es nulo. |
| `ya esta declarado, en esta DLL o en otra` | Un identificador de comando está repetido. |
| `un comando le falta el id o el nombre` | La declaración no tiene `id` o `name`. |
| `declara a la vez existing_tab_id y new_tab_title` | La declaración indica dos pestañas. |
| `no tiene create, on_event o destroy` | Falta una de las tres funciones del comando. |
| `no tiene id, titulo o XAML` | A un panel le falta uno de esos datos. |

Los avisos de otras declaraciones rechazadas nombran el comando, el panel, el cuadro de diálogo o la entrada afectada
e indican el motivo.

Una DLL que no exporta `lop_register_extension`, `lop_register_commands` ni `lop_register` se considera una dependencia
y no produce un aviso.

Si la extensión aparece pero falta el botón de un comando, comprueba los interruptores del gestor y la pestaña declarada.
Un comando sin pestaña no tiene botón. El programa avisa si `existing_tab_id` nombra una pestaña que no existe o una
pestaña contextual.

## Si falla el procesamiento

Consulta en **Salida** el motivo que registra `process_tiles`.
El comando elige las nubes; la función no omite automáticamente una nube inválida de la lista solicitada.
El procesamiento falla si una nube no está abierta, carece de un atributo pedido o no cumple las condiciones
de edición. El modo de solo lectura no exige registro de ediciones ni índices originales.

Si falta el índice de cada punto en el archivo original, regenera el nivel de detalle:
cierra la nube local, elimina su carpeta de caché y abre el original.
Para una nube remota, prepara y publica de nuevo el nivel de detalle con Lot Of Points Studio;
borrar la caché descargada no añade atributos a los datos publicados.
