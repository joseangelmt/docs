# Paquetes de Python
<!-- id: lot-of-points-paquetes-de-python -->

Desde Lot Of Points 1.0.36, los guiones de Python pueden importar paquetes que Lot Of Points no incluye, como
PyTorch (`torch`). Instalas los paquetes que Lot Of Points no incluye en una carpeta tuya con pip, el instalador de
paquetes de Python, y eliges esa carpeta en **Configuración**. Lot Of Points y la tienda de extensiones no descargan ni
instalan paquetes.

## Paquetes incluidos

Lot Of Points incluye NumPy, SciPy, scikit-learn y ONNX Runtime, en las versiones que indica la sección
[Entorno distribuido](README.md#entorno-distribuido). Lot Of Points también incluye las siguientes dependencias de
NumPy, SciPy, scikit-learn y ONNX Runtime: joblib 1.6.0, threadpoolctl 3.8.0, narwhals 2.31.0, cloudpickle 3.1.3,
flatbuffers 26.12.11, protobuf 7.37.1 y packaging 26.4. No tienes que instalar los paquetes que incluye Lot Of Points.

## Elegir la carpeta de paquetes

1. Pulsa **Configuración**, en el engranaje de la barra de título.
2. Selecciona **Extensiones** en el menú lateral.
3. En el grupo **Paquetes de Python**, pulsa **Examinar...** y elige la **Carpeta de paquetes de Python**. La carpeta
   puede estar vacía.
4. Reinicia Lot Of Points.

Para ver la ruta completa de la carpeta, mantén el puntero sobre el cuadro **Carpeta de paquetes de Python**: la ruta
aparece en una descripción emergente.

Los guiones del panel **Python**, los comandos de las extensiones y el [agente de IA](../../agentes-de-ia.md)
(inteligencia artificial) pueden importar los paquetes de la carpeta.

Si, al iniciar el intérprete de Python, la carpeta no existe o no responde en 3 segundos, **Salida** muestra «La carpeta
de paquetes de Python «*carpeta*» no existe. Lot Of Points carga los guiones sin usar la carpeta de paquetes de
Python.».

Algunos paquetes instalan en la carpeta archivos `.pth`, que son archivos de configuración de rutas de Python. Los
errores de un archivo `.pth` aparecen en **Salida**, y Lot Of Points usa la carpeta. Si un archivo `.pth` lanza
`SystemExit` o `KeyboardInterrupt`, Lot Of Points no usa la carpeta y **Salida** muestra «No se ha podido añadir la
carpeta de paquetes de Python «*carpeta*». Lot Of Points carga los guiones sin usar la carpeta de paquetes de Python: el
fichero «*archivo .pth*» ha lanzado *excepción*».

> **Aviso:** el código de los paquetes de la carpeta se ejecuta con los permisos de tu cuenta de Windows. Instala en la
> carpeta solo paquetes en los que confíes.

## Instalar un paquete en la carpeta

Lot Of Points no incluye pip. Usa el pip de una instalación de Python 3.13 de 64 bits.

1. Instala Python 3.13 de 64 bits desde [python.org](https://www.python.org/downloads/windows/).
2. Abre PowerShell.
3. Ejecuta este comando, cambiando `D:\PaquetesDeLop` por la ruta de tu carpeta y `torch` por el nombre del paquete:

   ```powershell
   py -3.13 -m pip install --upgrade --target "D:\PaquetesDeLop" torch
   ```

4. Reinicia Lot Of Points.

La opción `--target` indica la carpeta en la que pip instala el paquete y sus dependencias. La opción `--upgrade`
sustituye los archivos de una versión del paquete que ya esté en la carpeta.

## Quitar la carpeta de paquetes de la configuración

1. Pulsa **Configuración** y selecciona **Extensiones**.
2. En el grupo **Paquetes de Python**, pulsa **Quitar**.
3. Reinicia Lot Of Points.

El botón **Quitar** no borra la carpeta ni sus archivos.

## Qué versión se usa

Para cada paquete que importa un guion, Lot Of Points busca en el orden siguiente y usa la primera coincidencia con el
nombre importado:

1. Los paquetes que incluye Lot Of Points.
2. Las carpetas de los guiones cargados: la carpeta del guion y las de las demás extensiones.
3. La carpeta de paquetes de Python.

Si un paquete está en Lot Of Points y en tu carpeta, Lot Of Points usa la versión que incluye. Por ejemplo, pip puede
instalar en tu carpeta otra versión de NumPy como dependencia de un paquete. Lot Of Points sigue usando su NumPy, y un
paquete que necesite la otra versión puede fallar.

Una subcarpeta del guion con módulos de Python necesita un archivo `__init__.py`. Si la subcarpeta no contiene un archivo
`__init__.py`, Python importa en lugar de la subcarpeta un paquete del mismo nombre que esté en la carpeta de paquetes
de Python.

## Declarar los paquetes en un guion

Declara los paquetes que necesita un guion en una cabecera de comentarios al principio del archivo. El formato de la
cabecera es el de la propuesta de mejora de Python 723 (PEP 723), y su contenido es TOML 1.0 (*Tom's Obvious, Minimal
Language*, un formato de texto para archivos de configuración):

```python
# /// script
# requires-python = ">=3.13"
# dependencies = ["torch>=2.6"]
# ///
import lop


@lop.command("ejemplo.version-de-torch", "Versión de PyTorch", existing_tab_id="lop.tab.view")
class RegistraVersionDeTorchCommand(lop.Command):
    def on_start(self):
        import torch

        self.host.log(f"PyTorch {torch.__version__}")
        self.finish()
```

* `dependencies` es la lista de paquetes. Cada elemento lleva el nombre del paquete y, si hacen falta, sus grupos
  opcionales de dependencias (*extras*), condiciones de versión y un marcador de entorno, que es una condición que decide
  si el requisito se aplica. Por ejemplo, `dependencies = ['requests[socks]>=2.32; sys_platform == "win32"']`. Lot Of
  Points rechaza los requisitos que contienen direcciones URL (*Uniform Resource Locator*). Lot Of Points no comprueba un
  paquete cuyo marcador no se cumple en Windows de 64 bits con Python 3.13, como `; sys_platform == 'linux'`.
* `requires-python` es opcional e indica las versiones de Python que admite el guion. Lot Of Points incluye Python 3.13.

Lot Of Points lee la cabecera al cargar los archivos de comandos: los de `%AppData%\lop\commands` y los de la raíz de
cada extensión de la tienda. Lot Of Points no lee la cabecera del guion del panel **Python** ni las cabeceras de los
módulos que importa un guion. Lot Of Points carga un archivo sin cabecera sin comprobar sus paquetes.

## Si falta un paquete

Si un requisito de la cabecera no se cumple, Lot Of Points no ejecuta el archivo, no crea sus botones y escribe el
motivo en **Salida**. Por ejemplo, si falta `torch` y la carpeta de paquetes es `D:\PaquetesDeLop`, el motivo es:

```text
La extensión version_torch.py necesita torch>=2.6, que Lot Of Points no incluye.
Necesitas Python 3.13 de 64 bits (python.org).
Instala los paquetes requeridos en la carpeta de paquetes de Python de la configuración con este comando y reinicia Lot Of Points:
py -3.13 -m pip install --upgrade --target "D:\PaquetesDeLop" "torch>=2.6"
```

Cuando pip puede instalar el paquete que falta o la versión requerida, la última línea del motivo es el comando de pip.
Copia esa línea, ejecútala en PowerShell y reinicia Lot Of Points. Si no has elegido la carpeta, la línea anterior al
comando es «Elige primero la carpeta de paquetes de Python en Configuración > Extensiones. Después ejecuta este comando
con la ruta de esa carpeta y reinicia Lot Of Points:», y el comando lleva el texto «<carpeta de paquetes de Python>» en
lugar de la ruta.

| Motivo | Mensaje en **Salida** |
|---|---|
| La versión instalada en tu carpeta de paquetes no cumple la condición. | «La extensión … necesita …, y en la carpeta de paquetes de Python está instalada la versión ….» A continuación aparecen la línea «Necesitas Python 3.13 de 64 bits (python.org).», la instrucción y el comando de pip, como en el ejemplo. |
| Lot Of Points incluye una versión que no cumple la condición. | «La extensión … necesita …, y Lot Of Points incluye la versión …. Instalar otra versión con pip no cambia el resultado, porque Lot Of Points busca los paquetes primero en su instalación.» |
| Una versión que no cumple la condición está en una carpeta que Lot Of Points busca antes que la carpeta de paquetes de Python. | «La extensión … necesita …, y la carpeta «…» contiene la versión …, que Lot Of Points carga antes que la de la carpeta de paquetes de Python.» |
| `requires-python` no admite Python 3.13. | «La extensión … necesita Python …, y Lot Of Points incluye Python ….» |
| Un requisito contiene una dirección URL, o `===` seguido de caracteres no admitidos. | «La extensión … declara «…». Cada requisito debe nombrar un paquete y puede llevar grupos opcionales de dependencias (extras), condiciones de versión y una condición que decide si el requisito se aplica (marcador de entorno). No se admiten direcciones URL.» |
| La cabecera no es válida. | «La cabecera «# /// script» de la extensión … no es válida: …» |

En el mensaje de una cabecera no válida, el texto que sigue a «no es válida:» indica el motivo en el idioma de la
interfaz, como «el bloque no tiene la línea de cierre «# ///», o alguna de sus líneas no empieza por «#»». Si una
librería de Python detecta el error, el motivo termina con el texto en inglés de la librería, como en «no se ha podido
analizar el contenido de la cabecera: …».

En el panel **Tienda**, la ficha de una extensión muestra «Requisitos de paquetes de Python incumplidos: …» si tu
equipo no cumple alguno de los requisitos de paquetes de Python de la extensión. El aviso no impide instalar la
extensión. Cuando la ficha comprueba una versión sin instalar, no tiene en cuenta los paquetes que incluye el ZIP de esa
versión, así que el aviso puede nombrar un paquete que la extensión incluye.

Lot Of Points comprueba los paquetes declarados y las dependencias de los *extras* declarados. Lot Of Points no
comprueba las dependencias obligatorias de los paquetes declarados: si falta una, Python muestra el error al importar el
paquete.

## Publicar en la tienda con paquetes

Escribe la cabecera en los archivos `.py` de la raíz del ZIP. La [tienda de extensiones](../publicar-en-la-tienda.md)
lee las cabeceras de los archivos `.py` de la raíz del ZIP y combina las listas `dependencies` de esas cabeceras. La
tienda no lee los archivos de las subcarpetas: declara en un archivo de la raíz los paquetes que importan los módulos de
las subcarpetas.

La tienda rechaza el envío a revisión en estos casos:

* Una cabecera no es TOML 1.0, no está cerrada, está repetida en un archivo o contiene un carácter que Python trata
  como un salto de línea, como un retorno de carro suelto.
* `dependencies` no es una lista de textos, o un requisito no cumple la propuesta de mejora de Python 508 (PEP 508).
* Un requisito contiene una dirección URL, tiene un marcador de entorno que Lot Of Points no puede evaluar o lleva `===`
  seguido de caracteres que Lot Of Points no admite, como comillas o `&`.
* `requires-python` no es una lista de condiciones de versión o no admite ninguna versión de Python 3.13, como `>=3.14`
  o `==3.12.*`.
* La versión de la extensión tiene algún requisito que se aplica en Lot Of Points y declara como versión mínima de
  Lot Of Points una anterior a la 1.0.36. Indica 1.0.36 o posterior como versión mínima.

La tienda también rechaza el envío si los archivos `.py` de la raíz superan alguno de estos máximos. Un mebibyte (MiB)
son 1.048.576 bytes. Los dos primeros máximos se aplican también a los archivos `.py` sin cabecera.

| Elemento | Máximo admitido |
|---|---|
| Cada archivo `.py` de la raíz | 4 MiB |
| Todos los archivos `.py` de la raíz, descomprimidos | 16 MiB |
| Contenido TOML de una cabecera | 16.384 caracteres |
| Contenido TOML de todas las cabeceras | 65.536 caracteres |
| `requires-python` y cada requisito | 200 caracteres |
| Requisitos distintos | 50 |

La ficha pública de lotofpoints.xyz muestra en cada versión:

* «Necesita paquetes de Python que Lot Of Points no incluye:», seguido de los requisitos de paquetes que Lot Of Points
  no incluye.
* «Requisitos de versión o de dependencias opcionales («extras») para paquetes de Python incluidos en Lot Of Points:»,
  seguido de los requisitos de paquetes incluidos que tienen condiciones de versión o *extras*.

La ficha no muestra los requisitos que solo nombran un paquete incluido. La tienda no instala los paquetes: cada usuario
de la extensión los instala en su equipo con los pasos de la sección
[Instalar un paquete en la carpeta](#instalar-un-paquete-en-la-carpeta).
