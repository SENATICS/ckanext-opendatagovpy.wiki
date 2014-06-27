1.  [Introducción](#introducci%C3%B3n)
2.  [Requerimientos](#requerimientos)
3.  [Creación de una extensión de
    CKAN](#creaci%C3%B3n-de-una-extensi%C3%B3n-de-ckan)
4.  [Generación del widget de Twitter](#generaci%C3%B3n-del-widget-de-twitter)
5.  [Integración del widget de Twitter con
    CKAN](#integraci%C3%B3n-del-widget-de-twitter-con-ckan)

Introducción
============

En este tutorial se presenta la serie de pasos necesarios para la
inclusión del widget de Twitter Timeline en la página inicial de un
portal CKAN, de modo a desplegar los tuits de un determinado usuario a
los visitantes del sitio web.

La integración de Twitter al portal de datos CKAN permite utilizar esta
red social para compartir novedades, datos interesantes y, en general,
enriquecer la interacción con la comunidad de personas interesadas en
los datos abiertos.

El resultado que se busca es similar al que puede encontrarse en el
portal de datos de la región italiana de Trentino:
[http://dati.trentino.it/](http://dati.trentino.it/).

![datitrentino.png](http://datosparaguay.org/xwiki/bin/download/herramientas/twitter_ckan/datitrentino.png?width=600)

Requerimientos
==============

Para seguir este tutorial es necesario contar con una instalación de la
última versión estable (2.2) de CKAN desde el código fuente, realizada
de acuerdo a los pasos que se detallan en:
[http://datosparaguay.org/xwiki/bin/view/CKAN\_Guide/WebHome](http://datosparaguay.org/xwiki/bin/view/CKAN_Guide/WebHome).

El tutorial puede seguirse también en la versión 2.1.1 de CKAN, variando
únicamente la ubicación final del widget en la página principal.

Creación de una extensión de CKAN
=================================

El método recomendado para personalizar CKAN es a través de una
extensión de CKAN. Las extensiones permiten modificar las
funcionalidades existentes y añadir nuevas funcionalidades a CKAN sin
modificar el código base del portal. Una extensión de CKAN está
compuesta por un conjunto de plugins, cada uno de los cuales modifica o
añade una funcionalidad de CKAN.

Para más información sobre extensiones y plugins de CKAN, y una guía más
detallada sobre su implementación, se recomienda consultar:
[http://ckan.readthedocs.org/en/latest/extensions](http://ckan.readthedocs.org/en/latest/extensions)

**1.** CKAN se ejecuta en un entorno virtual, de modo a aislar sus
dependencias de otros programas Python que se ejecuten en el equipo. Es
importante activar el entorno virtual de CKAN **SIEMPRE** antes de
realizar alguna actividad relacionada como levantar el servidor,
implementar una extensión, etc.

Para más información acerca de entornos virtuales de Python, se
recomienda consultar:
[http://www.virtualenv.org/en/latest/virtualenv.html](http://www.virtualenv.org/en/latest/virtualenv.html).

Activar el entorno virtual de CKAN.

```bash
. /usr/lib/ckan/default/bin/activate
```

**2.** El directorio de la nueva extensión debe ser el directorio padre
del código fuente de CKAN, de modo a poder gestionar un repositorio
independiente. Por ejemplo, si el CKAN se encuentra en el directorio
/usr/lib/ckan/default/src/ckan, el directorio de la nueva extensión debe
estar en:

```bash
cd /usr/lib/ckan/default/src
```

**3.** Crear la extensión utilizando el comando paster. El último
parámetro del comando define el nombre de la extensión, el cual **DEBE**
empezar con ckanext-. paster es un comando que permite realizar la
mayoría de las tareas de administración de CKAN desde la terminal. Para
una referencia de las operaciones que pueden realizarse con paster,
consultar:
[http://docs.ckan.org/en/ckan-2.2/paster](http://docs.ckan.org/en/ckan-2.2/paster).
El comando paster puede ejecutarse desde cualquier directorio.

En esta guía se utilizará el nombre ckanext-prueba para la extensión.

```bash
paster --plugin=ckan create -t ckanext ckanext-prueba
```

Al ejecutar este comando se solicitan al usuario algunos datos de la
extensión a crear como el autor, la versión, la licencia de
distribución, etc.

![extensioncreate.png](http://datosparaguay.org/xwiki/bin/download/herramientas/twitter_ckan/extensioncreate.png)

Al finalizar la ejecución del comando, se cuenta con el directorio base
de la nueva extensión, el cual presenta la siguiente estructura:

```bash
ckanext-prueba/
    ckanext/
        __init__.py
        prueba/
            __init__.py
    ckanext_prueba.egg-info/
    setup.py
```

**4.** Crear el archivo ckanext-prueba/ckanext/prueba/theme.py, con el
siguiente contenido:

```python
import ckan.plugins as plugins
import ckan.plugins.toolkit as toolkit


class PruebaThemePlugin(plugins.SingletonPlugin):
    plugins.implements(plugins.IConfigurer)
    def update_config(self, config):
        toolkit.add_template_directory(config, 'templates')
```

De esta manera se define un plugin, el cual incluye el directorio
templates de la extensión en el PATH de CKAN.

**5.** Editar el atributo entry_points en el archivo
ckanext-prueba/setup.py para añadir el plugin creado.

```bash
entry_points='''
    [ckan.plugins]    
    prueba_theme=ckanext.prueba.theme:PruebaThemePlugin
''',
```

**6.** Instalar la extensión.

```bash
cd /usr/lib/ckan/default/src/ckanext-prueba
python setup.py develop
```

**7.** En el archivo development.ini de CKAN, añadir el plugin creado a
la lista de plugins habilitados.

```bash
ckan.plugins = stats text_preview recline_preview prueba_theme
```

**8.** Crear el directorio que contendrá el template que se redefinirá.

```bash
cd ckanext/prueba
mkdir -p templates/home/
```

**9.** Se desea insertar el widget de Twitter en la página principal de
CKAN, bajo los widgets predefinidos del portal.
Para modificar un template CKAN, es necesario definir una archivo con el
mismo nombre (en este caso index.html) y en la misma ruta relativa (en
este caso templates/home/) que el template original.
En el directorio templates/home, crear el archivo index.html con el
siguiente contenido:

```python
{% ckan_extends %}

{% block primary_content %}
{{ super() }}
<div role="main">
    <div class="container">
        <div class="row row3">
            <div class="span6">
                <div class="box">
                    <section class="group-list module module-narrow module-shallow">
                        
                    </section>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

Los templates CKAN utilizan el motor de templating Jinja2, el cual
utiliza expresiones para generar el contenido dinámico de las páginas.
A modo de ejemplo, la expresión {% ckan_extends %} indica que el
template index.html de la extensión
hereda del index.html de CKAN, no lo redefine por completo.

La expresión {% block primary_content %} indica que se redefine una
parte del index.html de CKAN, específicamente
el bloque primary_content. Por su parte, la expresión {{ super() }}
permite incluir el contenido del bloque primary_content original en la
versión modificada.

Para más información acerca del motor de templating Jinja2 y sus
expresiones, se recomienda consultar
[http://jinja.pocoo.org/docs/](http://jinja.pocoo.org/docs/).

La etiqueta section, que se encuentra vacía por el momento, es el lugar
donde más tarde se añadirá el widget de Twitter.

Generación del widget de Twitter
================================

Para continuar es necesario contar con las credenciales (nombre y
contraseña) del usuario cuyos tuits se desea desplegar.

**1.** Ingresar a
[https://twitter.com/settings/widgets](https://twitter.com/settings/widgets).

**2.** Hacer clic en el botón “Crear Nuevo”.

**3.** Modificar la altura por defecto en el formulario, a 300.

**4.** Marcar la opción “Deshabilitar la personalización de Twitter”.

**5.** Hacer clic en “Crear Widget”. A un costado, aparecerá el código
HTML que se utilizará para añadir el widget a CKAN.
El código HTML debe ser similar al siguiente ejemplo:

```html
<a class="twitter-timeline" href="https://twitter.com/user" data-widget-id="458635325376450560">Tweets por @user</a>
<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://platform.twitter.com/widgets.js";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","twitter-wjs");</script>
```

Integración del widget de Twitter con CKAN
==========================================

Habiendo generado el widget, se procede a la integración con CKAN.

**1.** Pegar el código HTML del widget en el archivo index.html de la
extensión creada. Con esto, el index.html debe quedar de la siguiente
manera:

```html
{% ckan_extends %}


{% block primary_content %}
{{ super() }}
<div role="main">
    <div class="container">
        <div class="row row3">
            <div class="span6">
                <div class="box">
                    <section class="group-list module module-narrow module-shallow">
                        <a class="twitter-timeline" href="https://twitter.com/user"
                           data-widget-id="458635325376450560">Tweets
                            por @user</a>
                        <script>
                            !function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';
                            if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://platform.twitter.com/widgets.js";
                            fjs.parentNode.insertBefore(js,fjs);}}(document,"script","twitter-wjs");
                        </script>


                    </section>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}
```

De esta manera, se define que el widget de Twitter se incluirá en la
página principal de CKAN, bajo los widgets predefinidos del portal.

**2.** Iniciar el servidor de CKAN, utilizando paster desde cualquier
directorio.

```bash
paster serve --reload /etc/ckan/default/development.ini
```

**3.** Ingresar a [http://localhost:5000/](http://localhost:5000/) y
verificar que se despliega el widget de Twitter.

Debe considerarse que esta guía inserta el widget de Twitter como un
elemento adicional a la página inicial por defecto de CKAN.\
Para modificaciones adicionales, como cambios en el layout o inclusión
de scripts u hojas de estilo adicionales, se recomienda consultar
[http://ckan.readthedocs.org/en/latest/theming/index.html](http://ckan.readthedocs.org/en/latest/theming/index.html).
