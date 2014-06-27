1.  [Introducción](#introducci%C3%B3n)
2.  [Requerimientos](#HRequerimientos)
3.  [Integración de la nube de
    etiquetas](#integraci%C3%B3n-de-la-nube-de-etiquetas)
4.  [Verificación de los resultados](#verificaci%C3%B3n-de-los-resultados)

Introducción
============

En este tutorial se presenta la serie de pasos para la inclusión de una
nube de etiquetas en la página inicial de un portal de CKAN, de modo a
desplegar las etiquetas más populares del sitio.

El resultado que se busca es similar al que puede encontrarse en el
portal de datos de Italia:
[http://opendatahub.it/](http://opendatahub.it/).

![tag\_cloud.png](http://datosparaguay.org/xwiki/bin/download/herramientas/ckan_tag_cloud/tag_cloud.png?width=600)

A diferencia del portal italiano, no se aplicará rotación a las
etiquetas.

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

Integración de la nube de etiquetas
===================================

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

**3.** Añadir el archivo
ckanext-prueba/ckanext/prueba/fanstatic/scripts/d3.layout.cloud.js.

Este archivo contendrá la librería necesaria para la implementación de
la nube de etiquetas, su contenido puede encontrarse en:
[https://github.com/jasondavies/d3-cloud/blob/master/d3.layout.cloud.js](https://github.com/jasondavies/d3-cloud/blob/master/d3.layout.cloud.js).

**4.** Añadir el archivo
ckanext-prueba/ckanext/prueba/fanstatic/scripts/tag-cloud.js, con el
siguiente contenido:

```js
var cwidth = 940;
var cheight = 440;

var words_array = new Array();
var count_array = new Array();

var fill = d3.scale.category20();

function draw(words) {
    console.log(words);
    d3.select("#tag-cloud").append("svg")
    .attr("width", cwidth)
    .attr("height", cheight)
    .append("g")
    .attr("transform", "translate(430,220)")
    .selectAll("text")
    .data(words)
    .enter().append("text")
    .style("font-size", function(d) { return d.size + "px"; })
    .style("font-family", "Impact")
    .style("fill", function(d, i) { return fill(i); })
    .attr("text-anchor", "middle")
    .on("click", function(d) {
         window.location.href="/"+"dataset?tags="+d.text;
         //alert(d.text);
     })
    .attr("transform", function(d) {
     return "translate(" + [d.x, d.y] + ")rotate(" + d.rotate + ")";
    })
    .text(function(d) { return d.text; });
}

function createCloud(data) {

 for(var i = 0 ; i<data.length ; i++){
  words_array[i] = data[i].text;
  count_array[i] = data[i].size;
  //if(i>80) break;
 }

 var minCount = Math.min.apply(null, count_array);
 var maxCount = Math.max.apply(null, count_array);
 var minSize = 20;
 var maxSize = 100;

 d3.layout.cloud()
 .size([cwidth*0.9, cheight*0.9])
 .words(words_array
  .map(
   function(d) {
    var count = count_array[words_array.indexOf(d)];
    var factor = (maxSize-minSize)/(maxCount-minCount);
                var size = minSize + ((maxCount-(maxCount-(count-minCount)))*factor);
    return {text: d, size: size};
        }
  )
 )
       .rotate(0)
       .font("Impact")
       .fontSize(function(d) { return d.size; })
       .on("end", draw)
       .start();
}

$(document).ready(function() {
   createCloud(frequencyList);
});
```

Este archivo contiene la implementación de la nube de etiquetas a
desplegarse en la página principal de CKAN.

**5**. Añadir los recursos necesarios al template
ckanext-prueba/ckanext/prueba/templates/home/index.html.

Dentro del bloque content agregar las siguientes líneas:

```html
<script src="http://d3js.org/d3.v3.min.js"></script>

{% resource 'ckanext-prueba/scripts/d3.layout.cloud.js' %}
{% resource 'ckanext-prueba/scripts/tag-cloud.js' %}
```

Estas líneas incluyen las dependencias necesarias para la nube de
etiquetas.
La implementación de esta funcionalidad depende de la librería
javascript D3.js, la cual permite incluir gráficos SVG en un documento
HTML.

Para más información acerca de D3.js, se recomienda consultar:
[http://d3js.org/](http://d3js.org/).

**6.** A continuación, añadir las siguientes líneas en el mismo archivo:

```html
{% set tags = h.get_facet_items_dict('tags', limit=20) %}

<script type="text/javascript">
   var tagList = {{ h.dump_json(tags)|safe }};
   var frequencyList = tagList.map(function(t){
        return {"text":t["display_name"], "size":t["count"]}
   });
</script>
```

Este fragmento de código se encarga de obtener la lista de las 20
etiquetas más populares, y transformarla al formato requerido por la
librería utilizada.

**7.** Finalmente, en el mismo archivo, añadir el div en el cual se
insertará la nube de etiquetas donde se desee.

```html
<div id="tag-cloud"></div>
```

Verificación de los resultados
==============================

**1.** Iniciar el servidor de CKAN, utilizando paster desde cualquier
directorio.

```bash
paster serve --reload /etc/ckan/default/development.ini
```

**2.** Ingresar a [http://localhost:5000/](http://localhost:5000/) y
verificar que se despliega la nube de etiquetas.
La página inicial de CKAN debe desplegarse de manera similar a la
siguiente captura de pantalla:

![tag\_cloud2.png](http://datosparaguay.org/xwiki/bin/download/herramientas/ckan_tag_cloud/tag_cloud2.png?width=600)

Observación: el resultado visual de este tutorial depende en gran medida
de las etiquetas registradas en la instancia de CKAN. Si al finalizar el
tutorial no se visualiza la nube de etiquetas, intente añadir etiquetas
a los datasets registrados.

Para más información, y como referencia para modificaciones adicionales,
se recomienda consultar
[http://ckan.readthedocs.org/en/latest/theming/index.html](http://ckan.readthedocs.org/en/latest/theming/index.html).
