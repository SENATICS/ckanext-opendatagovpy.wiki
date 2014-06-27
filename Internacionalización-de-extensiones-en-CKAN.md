1.  [Introducción](#introducci%C3%B3n)
2.  [Requerimientos](#requerimientos)
3.  [Configuración de Babel](#configuraci%C3%B3n-de-babel)
4.  [Implementación de un comando Paster de
    Internacionalización](#implementaci%C3%B3n-de-un-comando-paster-de-internacionalizaci%C3%B3n)
5.  [Internacionalización para un
    idioma](#internacionalizaci%C3%B3n-para-un-idioma)
6.  [Actualización del catálogo](#actualizaci%C3%B3n-del-cat%C3%A1logo)
7.  [Verificación de los resultados](#verificaci%C3%B3n-de-los-resultados)

Introducción
============

La implementación de extensiones CKAN es el método recomendado para
introducir modificaciones a una instancia base de CKAN. Esto incluye
cambios en el aspecto visual del portal y nuevas funcionalidades que se
deseen añadir.
Para más información sobre extensiones CKAN, y una guía más detallada
sobre su implementación, se recomienda consultar:
[http://ckan.readthedocs.org/en/latest/extensions](http://ckan.readthedocs.org/en/latest/extensions)

En este tutorial se presenta la serie de pasos necesarios para
internacionalizar los mensajes que forman parte de las extensiones, de
modo a desplegar las modificaciones realizadas sobre el portal CKAN en
diferentes idiomas.

Requerimientos
==============

Para seguir este tutorial es necesario contar con una instalación de la
última versión estable (2.2) de CKAN desde el código fuente, realizada
de acuerdo a los pasos que se detallan en:
[http://datosparaguay.org/xwiki/bin/view/CKAN\_Guide/WebHome](http://datosparaguay.org/xwiki/bin/view/CKAN_Guide/WebHome).

Además, es necesaria una extensión de CKAN, como la que se creó en la
guía para integrar CKAN con el widget de
[Twitter](http://datosparaguay.org/xwiki/bin/view/herramientas/twitter_ckan).
En esta guía se utilizará el nombre ckanext-prueba para la extensión.

Por último, esta funcionalidad se implementa utilizando la herramienta
de internacionalización gettext, la cual puede instalarse ejecutando el
siguiente comando:

sudo apt-get install gettext

Para más información acerca de gettext, se recomienda consultar:
[http://www.gnu.org/software/gettext/](http://www.gnu.org/software/gettext/).

Configuración de Babel
======================

Para la extracción e internacionalización de las cadenas que forman
parte de la extensión CKAN se utiliza la herramienta Babel.
Babel permite extraer los mensajes internacionalizables de los templates
de la extensión y generar catálogos para la traducción de las mismas
a los idiomas deseados. Todo esto mediante un conjunto de comandos
ejecutables.

Para más información acerca de Babel y su utilización, se recomienda
consultar: [http://babel.pocoo.org/](http://babel.pocoo.org/).

A continuación, se describen los pasos necesarios para la configuración
de Babel y su integración con la extensión desarrollada, de modo a
implementar la internacionalización de la misma.

**1.** CKAN se ejecuta en un entorno virtual, de modo a aislar sus
dependencias de otros programas Python que se ejecuten en el equipo. Es
importante activar el entorno virtual de CKAN **SIEMPRE** antes de
realizar alguna actividad relacionada como levantar el servidor,
implementar una extensión, etc.

Para más información acerca de entornos virtuales de Python, se
recomienda consultar:
[http://www.virtualenv.org/en/latest/virtualenv.html](http://www.virtualenv.org/en/latest/virtualenv.html).

Activar el entorno virtual de CKAN, ejecutando el siguiente comando
desde cualquier ubicación:

```bash
. /usr/lib/ckan/default/bin/activate
```

**2.** Es necesario ubicarse en el directorio de la extensión CKAN. Si
el CKAN se encuentra en el directorio /usr/lib/ckan/default/src/ckan,
este directorio se encuentra en:

```bash
cd /usr/lib/ckan/default/src/ckanext-prueba
```

**3.** Crear el archivo babel.cfg, con el siguiente contenido:

```bash
[jinja2: **/templates/**.html]
encoding = utf-8
extensions =
  jinja2.ext.do,
  jinja2.ext.i18n,
  jinja2.ext.with_,
  ckan.lib.jinja_extensions.CkanExtend,
  ckan.lib.jinja_extensions.CkanInternationalizationExtension,
  ckan.lib.jinja_extensions.LinkForExtension,
  ckan.lib.jinja_extensions.ResourceExtension,
  ckan.lib.jinja_extensions.SnippetExtension,
  ckan.lib.jinja_extensions.UrlForExtension,
  ckan.lib.jinja_extensions.UrlForStaticExtension
```

Los templates CKAN utilizan el motor de templating Jinja2, el cual
permite generar contenido dinámico para las páginas. Para más
información acerca de Jinja2, se recomienda consultar
[http://jinja.pocoo.org/docs/](http://jinja.pocoo.org/docs/).

El archivo creado contiene las configuraciones necesarias para la
integración de Babel con los templates Jinja2.

**4.** Crear el archivo setup.cfg, con el siguiente contenido:

```bash
## Babel configuration
##------------------------------------------------------------

[extract_messages]
keywords = translate isPlural
add_comments = TRANSLATORS:
output_file = ckanext/prueba/i18n/ckanext-prueba.pot
width = 80
mapping_file = babel.cfg

[init_catalog]
domain = ckanext-prueba
input_file = ckanext/prueba/i18n/ckanext-prueba.pot
output_dir = ckanext/prueba/i18n

[update_catalog]
domain = ckanext-prueba
input_file = ckanext/prueba/i18n/ckanext-prueba.pot
output_dir = ckanext/prueba/i18n
previous = true

[compile_catalog]
domain = ckanext-prueba
directory = ckanext/prueba/i18n
statistics = true
```

La herramienta setuptools de Python es un gestor de paquetes que
facilita la gestión de dependencias de un proyecto Python, permitiendo
instalar y desinstalar dependencias locales y remotas. Los comandos de
setuptools para la extensión desarrollada son accesibles mediante el
script setup.py. A modo de ejemplo, para instalar una extensión (o
cualquier paquete Python que utilice setuptools) en modo de desarrollo
basta con ejecutar:

```bash
python setup.py develop
```

Para más información acerca de setuptools, se recomienda consultar:
[http://pythonhosted.org//setuptools/](http://pythonhosted.org//setuptools/).

Este archivo contiene las configuraciones necesarias para la integración
de Babel con setuptools.

**5.** Crear el directorio que contendrá los archivos de
internacionalización generados por Babel con el siguiente comando:

```bash
mkdir ckanext/prueba/i18n
```

**6.** Una vez completados los pasos anteriores, es posible extraer los
lenguajes internacionalizables de los templates de la extensión.
Para esto, es necesario tener en consideración algunas cuestiones
básicas.

Todas las cadenas que se desea traducir deben estar definidas dentro de
una expresión en los templates Jinja2. Además, como el inglés es el
idioma por defecto de CKAN, las cadenas deben estar definidas en este
idioma si se desea ofrecer soporte para el mismo en el portal. A modo de
ejemplo, una cadena internacionalizable de bienvenida puede definirse de
la siguiente manera:

```bash
{{ _("Welcome to CKAN!") }}
```

Para extraer todas las cadenas de todos los templates definidos en la
extensión, basta con ejecutar el siguiente comando:

```bash
python setup.py extract_messages
```

El resultado de este comando es un archivo
ckanext/prueba/i18n/ckanext-prueba.pot. Este archivo contiene todas las
cadenas que se extrajeron de los templates. Continuando con el ejemplo,
la cadena de bienvenida definida previamente podría ser representada de
la siguiente manera:

```bash
#: ckanext/datospy/templates/home/index.html:40
msgid "Welcome to CKAN!"
msgstr ""
```

**7.** Seguidamente, se debe inicializar un catálogo de
internacionalización para el idioma al que se desee traducir CKAN.
Considerando el idioma español, esto puede realizarse ejecutando el
siguiente comando:

```bash
python setup.py init_catalog -l es
```

El resultado de este comando es un archivo
ckanext/prueba/i18n/es/LC\_MESSAGES/ckanext-prueba.po. El catálogo es
simplemente un archivo con el mismo formato que el .pot creado en el
paso anterior, en el cual se incluirán las traducciones correspondientes
a cada cadena.

Cada cadena definida en este archivo se deberá traducir al idioma
deseado utilizando el atributo msgstr. Con esto, la cadena de bienvenida
previamente utilizada queda de la siguiente manera:

```bash
#: ckanext/datospy/templates/home/index.html:40
msgid "Welcome to CKAN!"
msgstr "Bienvenido a CKAN!"
```

Implementación de un comando Paster de Internacionalización
===========================================================

Los pasos realizados hasta este punto permiten definir traducciones para
las cadenas que forman parte de la extensión. Sin embargo, CKAN cuenta
con sus propios catálogos de internacionalización y actualmente no
ofrece un mecanismo para integrar los catálogos de las extensiones.

El siguiente desafío es, por tanto, combinar el catálogo de CKAN con el
de la extensión de prueba y reemplazar el catálogo original de CKAN.
Para lograr esto, se desarrolla un comando de paster que implementa esta
funcionalidad.

Paster es un comando que permite realizar la mayoría de las tareas de
administración de CKAN desde la terminal. Para una referencia de las
operaciones que pueden realizarse con paster, consultar:
[http://docs.ckan.org/en/ckan-2.2/paster.](http://docs.ckan.org/en/ckan-2.2/paster.)
Como el comando que se definirá extiende paster, debe ejecutarse desde
el directorio de la extensión de prueba, esto es
/usr/lib/ckan/default/src/ckanext-prueba.

**1.** Crear el archivo ckanext/prueba/translation.py con el siguiente
contenido:

```python
__author__ = 'Rodrigo Parra'

import pylons.config as config
from logging import getLogger
from subprocess import Popen, PIPE
import os

import ckan.plugins.toolkit as toolkit


log = getLogger(__name__)


class TranslationsCommand(toolkit.CkanCommand):
    '''
    Merges CKAN base .po file with .po files defined by extensions.
    Output is generated in the directory specified by ckan.i18n_directory config setting.

    Usage::

        paster translations merge -c <path to config file>

    The commands should be run from the ckanext-datospy directory.
    '''
    summary = __doc__.split('\n')[0]
    usage = __doc__

    CKAN_PO_FILE = '../ckan/ckan/i18n/{0}/LC_MESSAGES/ckan.po'
    CKAN_MO_FILE = '{0}/i18n/{1}/LC_MESSAGES/ckan.mo'
    EXT_FILE = '../{0}/ckanext/{1}/i18n/{2}/LC_MESSAGES/{3}.po'

    def __init__(self, name):
        super(TranslationsCommand, self).__init__(name)
        self.parser.add_option('-l', '--lang', dest='lang',
            default='es', help='Language code of the .po files to merge.')


    def command(self):
        '''
        Parse command line arguments and call appropriate method.
        '''
        if not self.args or self.args[0] in ['--help', '-h', 'help']:
            print TranslationsCommand.__doc__
            return

        cmd = self.args[0]
        self._load_config()

        if cmd == 'merge':
            self._merge_files()
        else:
            log.error('Command "%s" not recognized' % (cmd,))


    def _merge_files(self):
        parent_dir = os.path.join(os.getcwd(), os.pardir)
        extension_dirs = [name for name in os.listdir(parent_dir) if os.path.isdir(os.path.join(parent_dir, name))
                            and name.startswith('ckanext-')]

        files = [self.CKAN_PO_FILE.format(self.options.lang)]
        for dir in extension_dirs:
            file = self._get_file_path(dir)
            if file:
                files.append(file)

        dest_dir = config.get('ckan.i18n_directory')
        if dest_dir:
            output = self.CKAN_MO_FILE.format(dest_dir, self.options.lang)

            msgcat = Popen(['msgcat', '--use-first'] +  files, stdout=PIPE)
            msgfmt = Popen(['msgfmt', '-', '-o', output], stdin=msgcat.stdout, stdout=PIPE)
        else:
            log.error('Config property "ckan.i18n_directory" not set.')


    def _get_file_path(self, dir):
        ext_name =dir.replace('ckanext-', '')
        path = self.EXT_FILE.format(dir, ext_name, self.options.lang, dir)
        if os.path.isfile(path):
            return path
        else:
            return ''
```

Este archivo contiene la implementación del nuevo comando paster. El
comando busca inicialmente todas las extensiones de CKAN que se
encuentran en el directorio padre del PATH de ejecución, esto es,
/usr/lib/ckan/default/src. A continuación, obtiene la lista de los
archivos .po definidos por todas las extensiones para un código de
idioma que recibe como parámetro (por defecto es). Finalmente, combina
los archivos .po de las extensiones y el .po base de CKAN, generando un
único archivo .mo (compilado) como salida.

**2.** Añadir el comando paster a la lista de entry\_points del archivo
setup.py de la extensión. Con esto, la variable entry\_points queda
definida de forma similar a:

```python
entry_points='''
        [ckan.plugins]
        prueba_theme=ckanext.prueba.theme:PruebaThemePlugin
        prueba_dataset = ckanext.prueba.dataset:PruebaDatasetFormPlugin
        prueba_resource = ckanext.prueba.resource:PruebaResourceFormPlugin

        [paste.paster_command]
        translations=ckanext.prueba.translation:TranslationsCommand
    '''
```

**3.** El archivo generado por el comando paster se almacena en un
directorio externo a CKAN, para evitar conflictos con las traducciones
originales.
Es necesario añadir este directorio a las configuraciones de CKAN,
añadiendo la siguiente línea al archivo de configuración development.ini

```bash
ckan.i18n_directory = /home/usuario/ckan/etc/default
```

El directorio utilizado se selecciona únicamente a modo de prueba. Puede
utilizarse cualquier directorio, siempre considerando que el usuario que
ejecutará el comando paster debe contar con permiso de escritura para el
mismo.

Con esta configuración se sobreescribe el directorio de
internacionalización por defecto de CKAN, ubicado en
/usr/lib/ckan/default/src/ckan/ckan. Por tanto, todos los idiomas en los
cuales se desee desplegar el portal CKAN deberán incluirse en el nuevo
directorio de internacionalización.

Internacionalización para un idioma
===================================

Una vez implementado e integrado el comando paster de
internacionalización, los siguientes pasos pueden seguirse para añadir
las traducciones correspondientes a un idioma al portal CKAN.

**1.** Crear la estructura de directorios necesaria. Para el idioma
español, y teniendo en cuenta el directorio de internacionalización
configurado previamente, esto se logra ejecutando el siguiente comando:

```bash
mkdir -p /home/usuario/ckan/etc/default/i18n/es/LC_MESSAGES/
```

**2.** Ejecutar el comando paster de internacionalización.

```bash
paster translations merge -l es -c /home/usuario/ckan/etc/default/development.ini
```

El resultado de este comando es el archivo compilado
/home/usuario/ckan/etc/default/i18n/es/LC\_MESSAGES/ckan.mo, el cual
incluye las traducciones base de CKAN y las traducciones de las
extensiones.

Actualización del catálogo
==========================

Si se añaden cadenas, o se modifican traducciones existentes, es
necesario actualizar el catálogo de traducción siguiendo estos pasos.

**1.** Si se añadieron cadenas, es necesario extraer nuevamente los
mensajes.

```bash
python setup.py extract_messages
```

**2.** Actualizar el catálogo de la extensión.
```bash
python setup.py update_catalog
```

**3.** Ejecutar el comando paster de internacionalización.

```bash
paster translations merge -l es -c /home/usuario/ckan/etc/default/development.ini
```

Verificación de los resultados
==============================

**1.** Iniciar el servidor de CKAN, utilizando paster desde cualquier
directorio.

```bash
paster serve --reload /etc/ckan/default/development.ini
```

**2.** Ingresar a [http://localhost:5000/](http://localhost:5000/) y
seleccionar el idioma cuyas traducciones se desean verificar.
El widget para la selección del idioma se encuentra normalmente en la
esquina inferior derecha y debe ser similar a:

![lang.png](http://datosparaguay.org/xwiki/bin/download/herramientas/ckan_translations/lang.png?width=600)

Una vez seleccionado el idioma deseado, basta con verificar que las
cadenas de la extensión se desplieguen correctamente traducidas.
