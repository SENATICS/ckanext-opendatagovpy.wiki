1.  [Introducción](#introducci%C3%B3n)
2.  [Requerimientos](#requerimientos)
3.  [Integración del banner con CKAN](#integraci%C3%B3n-del-banner-con-ckan)
4.  [Verificación de los resultados](#verificaci%C3%B3n-de-los-resultados)

Introducción
============

En este tutorial se presenta la serie de pasos necesarios para la
inclusión de un banner estilo carrusel en la página inicial de un portal
CKAN, de modo a desplegar imágenes relacionadas a los visitantes del
sitio web.

El resultado que se busca es similar al que puede encontrarse en el
portal de datos de la región italiana de Trentino:
[http://dati.trentino.it/](http://dati.trentino.it/).

![datitrentino.png](http://datosparaguay.org/xwiki/bin/download/herramientas/banner_ckan/datitrentino.png?width=600)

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

Integración del banner con CKAN
===============================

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

**2.** Es necesario ubicarse en el directorio donde se encuentran las
extensiones CKAN. Si el CKAN se encuentra en el directorio
/usr/lib/ckan/default/src/ckan, este directorio se encuentra en:

```bash
cd /usr/lib/ckan/default/src
```

**3.** Modificar el archivo ckanext-prueba/ckanext/prueba/theme.py. El
método update_config debe quedar de la siguiente manera:

```python
def update_config(self, config):

        toolkit.add_template_directory(config, 'templates')
        toolkit.add_public_directory(config, 'public')
        toolkit.add_resource('fanstatic', 'ckanext-prueba')
```

De esta manera se añaden al PATH del CKAN los directorios utilizados por
la extensión para almacenar imágenes, hojas de estilo y archivos
Javascript.

**4.**Crear los directorios necesarios para los recursos a definir. Esto
incluye una carpeta para hojas de estilo, una para imágenes y una para
archivos Javascript.

```bash
cd ckanext/prueba
mkdir -p public/images/home-slider
mkdir -p fanstatic/scripts
mkdir -p fanstatic/styles
```

Las imágenes a utilizar como parte de la extensión se almacenan en el
directorio public.
Los archivos javascript a utilizar deben incluirse en el directorio
fanstatic/scripts.
Por su parte, las hojas de estilo que definen el aspecto visual de la
extensión se almacenan en el directorio fanstatic/styles.

**5.** Añadir las imágenes que formarán parte del banner a desplegarse.
Las dimensiones recomendadas para las imágenes es de 1920x500.
En esta guía se utilizarán los nombres img1.jpg, img2.jpg e img3.jpg
para las imágenes.

**6.** En el directorio fanstatic/scripts, crear un archivo llamado
homepage-slider.js con el siguiente contenido:

```python
$(document).ready(function(){

    var conf = {
        fadeTime: 800,
        rollTime: 6000
    };

    var rollImageInit = function(imgroll) {
        imgroll.children().each(function(idx,item){
            if (idx==0) {
                $(item).show();
            }
            else {
                $(item).hide();
            }
        });
    };

    var rollImageNext = function(imgroll) {
        var imgidx = imgroll.data('rollimg-idx') || 0,
            imgcount = imgroll.children().length,
            nextidx = (imgidx + 1) % imgcount,
            oldimg = $(imgroll.children()[imgidx]);

        imgroll.children().each(function(idx,item){
            if (idx==imgidx) {
                $(item).show().css('z-index', '2');
            }
            else if (idx==nextidx) {
                $(item).show().css('z-index', '1');
            }
            else {
                $(item).hide();
            }
        });

        // To allow attaching extra handlers
        $(imgroll).trigger('roll-start', {
            target: $(imgroll.children()[nextidx]),
            conf: conf
        });

        oldimg.fadeOut(conf.fadeTime);
        imgroll.data('rollimg-idx', nextidx);
    };

    $('.homepage-slider-ng .images-wrapper').each(function(){
        var imgroll = $(this);

        // imgroll.css({
        //     'position': 'relative'
        // });
        // imgroll.children().css({
        //     "position": "absolute",
        //     "top": 0,
        //     "left": 0,
        //     "right": 0,
        // });

        rollImageInit(imgroll);
        setInterval(function(){
            rollImageNext(imgroll);
        }, conf.rollTime);
    });

});
```

Este script se encarga de la animación del banner que se desplegará en
la página principal de CKAN.
Las diferentes funciones que se utilizan para definir la animación del
banner forman parte de la librería javascript jQuery, la cual viene
incluída con la instalación de CKAN. Para más información acerca de las
funcionalidades ofrecidas por jQuery, se recomienda consultar
[http://api.jquery.com/](http://api.jquery.com/).

**7.** En el directorio fanstatic/styles, crear un archivo llamado
prueba.css con el siguiente contenido:

```bash
cd ckanext/prueba
```

```css
/* Homepage CSS */
.main.homepage {
  padding: 0 0 20px 0;
}
.main.homepage .module:first-child .module-heading {
  -webkit-border-top-right-radius: 3px;
  -webkit-border-bottom-right-radius: 3px;
  -webkit-border-bottom-left-radius: 0;
  -webkit-border-top-left-radius: 0;
  -moz-border-radius-topright: 3px;
  -moz-border-radius-bottomright: 3px;
  -moz-border-radius-bottomleft: 0;
  -moz-border-radius-topleft: 0;
  border-top-right-radius: 3px;
  border-bottom-right-radius: 3px;
  border-bottom-left-radius: 0;
  border-top-left-radius: 0;
  -moz-background-clip: padding-box;
  -webkit-background-clip: padding-box;
  background-clip: padding-box;
}
.main.homepage .group-listing .box {
  position: relative;
}

.homepage-slider-ng {
  height: 400px;
  position: relative;
  background: #333;
}
.homepage-slider-ng:before,
.homepage-slider-ng:after {
  position: absolute;
  width: 100%;
  height: 15px;
  z-index: 10;
  content: ' ';
  left: 0;
  right: 0;
}
.homepage-slider-ng:before {
  top: 0;
  background: rgba(0, 0, 0, 0);
  background: -webkit-gradient(linear, left bottom, left top, color-stop(0, rgba(0, 0, 0, 0)), color-stop(1, rgba(0, 0, 0, 0.3)));
  background: -ms-linear-gradient(bottom, rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.3));
  background: -moz-linear-gradient(center bottom, rgba(0, 0, 0, 0) 0%, rgba(0, 0, 0, 0.3) 100%);
  background: -o-linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0));
  filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='rgba(0, 0, 0, 0.3)', endColorstr='rgba(0, 0, 0, 0)', GradientType=0);
}
.homepage-slider-ng:after {
  bottom: 0;
  background: rgba(0, 0, 0, 0);
  background: -webkit-gradient(linear, left bottom, left top, color-stop(0, rgba(0, 0, 0, 0.3)), color-stop(1, rgba(0, 0, 0, 0)));
  background: -ms-linear-gradient(bottom, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0));
  background: -moz-linear-gradient(center bottom, rgba(0, 0, 0, 0.3) 0%, rgba(0, 0, 0, 0) 100%);
  background: -o-linear-gradient(rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.3));
  filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='rgba(0, 0, 0, 0)', endColorstr='rgba(0, 0, 0, 0.3)', GradientType=0);
}
.homepage-slider-ng .text-wrapper {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  height: 400px;
  z-index: 1;
  background-position: center center;
}
.homepage-slider-ng .text-wrapper .text-container {
  color: #fff;
  padding-top: 30px;
  text-align: center;
  text-shadow: #000 2px 2px 5px;
  font-size: 24px;
  line-height: 32px;
  width: 900px;
  margin: 0 auto;
}
.homepage-slider-ng .text-wrapper .text-container h3,
.homepage-slider-ng .text-wrapper .text-container .text-row {
  background: rgba(0, 0, 0, 0.5);
  padding: 0 10px;
  display: inline-block;
  margin: 3px 0;
}
.homepage-slider-ng .text-wrapper .text-container h3 {
  font-size: 32px;
  text-transform: uppercase;
  font-weight: bold;
}
.homepage-slider-ng .text-wrapper .text-container a {
  color: #eee;
  text-decoration: underline;
}
.homepage-slider-ng .boxes-wrapper {
  position: absolute;
  top: 200px;
  left: 0;
  right: 0;
  bottom: 10px;
}
.homepage-slider-ng .boxes-wrapper,
.homepage-slider-ng .boxes-wrapper .home-box {
  z-index: 10 !important;
}

.home-box {
  height: 140px;
  margin: 0 0 20px 0;
  padding: 20px;
  text-align: center;
  background: #eee;
  background: rgba(238, 238, 238, 0.8);
  border: none;
  -webkit-box-shadow: inset 1px 1px 0 #ffffff;
  -moz-box-shadow: inset 1px 1px 0 #ffffff;
  box-shadow: inset 1px 1px 0 #ffffff;
}
.home-box h3 {
  font-size: 24px;
  line-height: 28px;
  margin: 0 0 10px;
}
.home-box .dataset-search {
  margin-top: 20px;
}
.home-box .dataset-search input,
.home-box .dataset-search button {
  margin: 0;
}

.main.homepage #overlapped_widgets{
    position:relative;
    top:-250px;
    z-index:10;
    background:none;
    margin-bottom:-250px;
}
```

Esta hoja de estilo define el aspecto visual de la página principal de
CKAN, donde se desplegará el banner estilo carrusel.

**8.** Editar el archivo templates/home/index.html, de acuerdo al layout
final que se desea lograr. En esta guía, a modo de ejemplo, la página
inicial de contiene el banner con estilo carrusel de fondo, 2 widgets de
CKAN y el widget de Twitter.

Para lograr esto, el contenido de templates/home/index.html debe ser el
siguiente:

```html
{% ckan_extends %}

{% block content %}

{% resource 'ckanext-prueba/scripts/homepage-slider.js' %}
{% resource 'ckanext-prueba/styles/prueba.css' %}


<div class="main homepage">
    {{ self.primary_content() }}
    <div class="container">
        {{ self.secondary_content() }}
    </div>
</div>

{% endblock %}

{% block primary_content %}


<div class="homepage-slider-ng">
    <div class="images-wrapper">

        <div class="text-wrapper" style="background-image:url(/images/home-slider/img1.jpg)">
            <div class="text-container">
                <div><h3>{{ _("Cómo está el tiempo hoy en Asunción") }}</h3></div>
                <div class="text-row">
                    {{ _("todos los <a href=\"{link}\">conjuntos de datos climáticos</a>:").format(link='/group/cat-meteo')|safe }}
                </div>
                <div class="text-row">
                    {{ _("pronósticos diarios, humedad, probabilidades de lluvia")|safe }}
                </div>
            </div>
        </div>

        <div class="text-wrapper"
             style="background-image:url(/images/home-slider/img2.jpg);display:none;">
            <div class="text-container">
                <div><h3>{{ _("ASU, FDO, LMB") }}</h3></div>
                <div class="text-row">
                    {{ _("un tour por las tradiciones de Paraguay") }}
                </div>
                <br>

                <div class="text-row">
                    <a href="/dataset?tags=prodotti+tipici">
                        {{ _("Click aquí para descubrir más") }}
                    </a>
                </div>
            </div>
        </div>

        <div class="text-wrapper" style="background-image:url(/images/home-slider/img3.jpg);display:none;">
            <div class="text-container">
                <div><h3>{{ _("Participa") }}</h3></div>
                <div>
          <span class="text-row">
            {{ _("¿Hay algún conjunto de datos al que te gustaría acceder?") }}
          </span>
                </div>
                <div>
          <span class="text-row">
            {{ _("Escribe a <a href=\"mailto:{email}\">{email}</a>").format(email='info&#64;datos.com.py')|safe }}
          </span>
                </div>
            </div>
        </div>

    </div>

</div>

<div id="overlapped_widgets" role="main">
        <div class="container">
            <div class="row row1">
                <div class="span6 col1">
                    {% snippet 'home/snippets/promoted.html' %}
                </div>
                <div class="span6 col2">
                    {% snippet 'home/snippets/search.html' %}
                </div>
            </div>
        </div>
    </div>


{% endblock %}

{% block secondary_content %}
<div class="container">{{ self.flash() }}</div>

<div class="row group-listing" style="margin-top: 10px;">

    {# ---------- Twitter timeline box ---------- #}
    <div class="span6">
        <div class="box">
            <section class="group-list module module-narrow module-shallow" style="height:300px">
                <a class="twitter-timeline" href="https://twitter.com/user" data-widget-id="458635325376450560">Tweets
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
{% endblock %}
```

**9.** Reinstalar la extensión de CKAN.

```bash
cd /usr/lib/ckan/default/src/ckanext-prueba
python setup.py develop
```

Verificación de los resultados
==============================

**1.** Iniciar el servidor de CKAN, utilizando paster desde cualquier
directorio.

```bash
paster serve --reload /etc/ckan/default/development.ini
```

**2.** Ingresar a [http://localhost:5000/](http://localhost:5000/) y
verificar que se despliega el banner estilo carrusel.\
La página inicial de CKAN debe desplegarse de manera similar a la
siguiente captura de pantalla:

![banner.png](http://datosparaguay.org/xwiki/bin/download/herramientas/banner_ckan/banner.png?width=600)

Para más información, y como referencia para modificaciones adicionales,
se recomienda consultar
[http://ckan.readthedocs.org/en/latest/theming/index.html](http://ckan.readthedocs.org/en/latest/theming/index.html).
