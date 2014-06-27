1.  [Introducción](#introducci%C3%B3n)
2.  [Requisitos](#requisitos)
3.  [Configuración de la
    Autorización](#configuraci%C3%B3n-de-la-autorizaci%C3%B3n)
4.  [Verificación de los resultados](#verificaci%C3%B3n-de-los-resultados)

Introducción
============

La configuración por defecto de CKAN no soporta los procesos de creación
y aprobación de datasets como se describieron en:\
[http://datosparaguay.org/xwiki/bin/view/herramientas/creacion\_dataset](http://datosparaguay.org/xwiki/bin/view/herramientas/creacion_dataset)
[http://datosparaguay.org/xwiki/bin/view/herramientas/aprobacion\_dataset](http://datosparaguay.org/xwiki/bin/view/herramientas/aprobacion_dataset)

Este tutorial presenta la serie de pasos necesarios para adaptar CKAN a
los procesos definidos en las guías mencionadas. Esto incluye
principalmente cambios en los mecanismos de autorización de CKAN.

Requisitos
==========

Para seguir este tutorial es necesario contar con una instalación de la
última versión estable (2.2) de CKAN desde el código fuente, realizada
de acuerdo a los pasos que se detallan en:
[http://datosparaguay.org/xwiki/bin/view/CKAN\_Guide/WebHome](http://datosparaguay.org/xwiki/bin/view/CKAN_Guide/WebHome).

Además, es necesaria una extensión de CKAN, como la que se creó en la
guía para integrar CKAN con el widget de
[Twitter](http://datosparaguay.org/xwiki/bin/view/herramientas/twitter_ckan).
En esta guía se utilizará el nombre ckanext-prueba para la extensión.

Por último, debe existir el plugin para el formulario de datasets, en un
archivo de nombre dataset.py, como se creó en la [guía para añadir
campos
adicionales](http://datosparaguay.org/xwiki/bin/view/herramientas/ckan_metadata).

Configuración de la Autorización
================================

La configuración de CKAN puede adaptarse de acuerdo a los requisitos
establecidos mediante los siguientes pasos:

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

**3.** Editar el archivo de configuración de CKAN. De acuerdo a los
[pasos de la
instalación](http://datosparaguay.org/xwiki/bin/view/CKAN_Guide/WebHome#HInstalaciF3n)
este archivo se encuentra en /etc/ckan/default/development.ini. La parte
final del archivo, bajo el comentario Authorization Settings debe quedar
de la siguiente manera:

```bash
## Authorization Settings
ckan.auth.anon_create_dataset = false
ckan.auth.create_unowned_dataset = false
ckan.auth.create_dataset_if_not_in_organization = false
ckan.auth.user_create_groups = false
ckan.auth.user_create_organizations = false
ckan.auth.user_delete_groups = false
ckan.auth.user_delete_organizations = false
ckan.auth.create_user_via_api = false
ckan.auth.create_user_via_web = true
ckan.auth.roles_that_cascade_to_sub_groups = admin
```

**4.** En el archivo ckanext-prueba/ckanext/prueba/dataset.py añadir los
métodos _user_is_admin y _user_is_sysadmin al final de la clase
PruebaDatasetFormPlugin con lo cual quedaría de manera similar a:

```python
def before_index(self, pkg_dict):
    data_dict = json.loads(pkg_dict['data_dict'])
    extras_name = set()
    extras_description = set()
    extras_attributes = set()
    extras_values = set()

    for resource in data_dict['resources']:
        log.debug(resource)
        if 'schema' in resource:
            try:
                schema = json.loads(resource['schema'])
                for field in schema['fields']:
                    extras_name.add(field['name'])
                    extras_description.add(field['description'])
            except ValueError:
                log.info("Entry 'schema' is not valid JSON. This should not happen.")
            except KeyError:
                log.info("JSON Table Schema syntax problem.")

        if 'dynamic' in resource:
            try:
                for attr in json.loads(resource['dynamic']):
                    extras_attributes.add(attr['key'])
                    extras_values.add(attr['value'])
            except ValueError:
                log.info("Entry 'dynamic' is not valid JSON. This should not happen.")
            except KeyError:
                log.info("Syntax problem. 'key' and 'value' are mandatory for each attribute.")

    pkg_dict['extras_name'] = ' '.join(extras_name)
    pkg_dict['extras_description'] = ' '.join(extras_description)
    pkg_dict['extras_attributes'] = ' '.join(extras_attributes)
    pkg_dict['extras_values'] = ' '.join(extras_values)

    return pkg_dict

def before_view(self, pkg_dict):
    return  pkg_dict

def _user_is_admin(self, group_id):
    user_id = toolkit.c.userobj.id
    group_admins = toolkit.get_action('member_list')(
        data_dict={'id': group_id, 'object_type': 'user', 'capacity': 'admin'})
    user_is_group_admin = user_id in [user[0] for user in group_admins]
    return user_is_group_admin or self._user_is_sysadmin()


def _user_is_sysadmin(self):
    user = toolkit.c.user
    user_is_sysadmin = True
    try:
        toolkit.check_access('sysadmin', {'user': user}, {})
    except toolkit.NotAuthorized:
        user_is_sysadmin = False
    return user_is_sysadmin
```

**5.** En el mismo archivo, añadir el método \_user\_is\_admin a la
lista de *helpers* del plugin. Los helpers Jinja son funciones que están
disponibles posteriormente para ser utilizadas en los templates,
mediante la variable*h*. Para más información acerca de como definir
helpers Jinja para los templates de CKAN, se recomienda consultar: \
[http://ckan.readthedocs.org/en/latest/extensions/plugin-interfaces.html\#ckan.plugins.interfaces.ITemplateHelpers](http://ckan.readthedocs.org/en/latest/extensions/plugin-interfaces.html#ckan.plugins.interfaces.ITemplateHelpers)

A modo de ejemplo, el método get\_helpers de PruebaDatasetFormPlugin
quedaría de la siguiente manera:

```python
def get_helpers(self):
    return {
        'dpy_get_custom_fields': self._get_custom_fields,
        'dpy_user_is_admin': self._user_is_admin
    }
```

**6.** Continuando con los cambios en el archivo
ckanext-prueba/ckanext/prueba/dataset.py Modificar los métodos create y
edit del plugin. Los métodos deben quedar de la siguiente manera:

```python
def create(self, entity):
    if not self._user_is_sysadmin():
        entity.private = True


def edit(self, entity):
    if not self._user_is_admin(entity.owner_org):
        entity.private = True
```

**7.** Crear el archivo
ckanext-prueba/ckanext/prueba/templates/package/snippets/package\_basic\_fields.html
con el siguiente contenido:

```python
{% ckan_extends %}

{% block package_basic_fields_org %}
  {# if we have a default group then this wants remembering #}
  {% if data.group_id %}
    <input type="hidden" name="groups__0__id" value="{{ data.group_id }}" />
  {% endif %}

  {% set dataset_is_draft = data.get('state', 'draft').startswith('draft') or data.get('state', 'none') ==  'none' %}
  {% set dataset_has_organization = data.owner_org or data.group_id %}
  {% set organizations_available = h.organizations_available('create_dataset') %}
  {% set user_is_sysadmin = h.check_access('sysadmin') %}
  {% set show_organizations_selector = organizations_available and (user_is_sysadmin or dataset_is_draft) %}
  {% set show_visibility_selector = (dataset_has_organization and h.dpy_user_is_admin(dataset_has_organization) and not dataset_is_draft)
    or (organizations_available and user_is_sysadmin) %}

  {% if show_organizations_selector and show_visibility_selector %}
    <div data-module="dataset-visibility">
  {% endif %}

  {% if show_organizations_selector %}
    {% set existing_org = data.owner_org or data.group_id %}
    <div class="control-group">
      <label for="field-organizations" class="control-label">{{ _('Organization') }}</label>
      <div class="controls">
        <select id="field-organizations" name="owner_org" data-module="autocomplete">
          {% if h.check_config_permission('create_unowned_dataset') %}
             <option value="" {% if not selected_org and data.id %} selected="selected" {% endif %}>{{ _('No organization') }}</option>
          {% endif %}
          {% for organization in organizations_available %}
            {# get out first org from users list only if there is not an existing org #}
            {% set selected_org = (existing_org and existing_org == organization.id) or (not existing_org and not data.id and organization.id == organizations_available[0].id) %}
            <option value="{{ organization.id }}" {% if selected_org %} selected="selected" {% endif %}>{{ organization.name }}</option>
          {% endfor %}
        </select>
      </div>
    </div>
  {% endif %}

  {% if show_visibility_selector %}
    {% block package_metadata_fields_visibility %}
      <div class="control-group">
        <label for="field-private" class="control-label">{{ _('Visibility') }}</label>
        <div class="controls">
          <select id="field-private" name="private">
            {% for option in [('True', _('Private')), ('False', _('Public'))] %}
            <option value="{{ option[0] }}" {% if option[0] == data.private|trim %}selected="selected"{% endif %}>{{ option[1] }}</option>
            {% endfor %}
          </select>
        </div>
      </div>
    {% endblock %}
  {% endif %}

  {% if show_organizations_selector and show_visibility_selector %}
    </div>
  {% endif %}


  {% if data.id and h.check_access('package_delete', {'id': data.id}) and data.state != 'active' %}
    <div class="control-group">
      <label for="field-state" class="control-label">{{ _('State') }}</label>
      <div class="controls">
        <select id="field-state" name="state">
          <option value="active" {% if data.get('state', 'none') == 'active' %} selected="selected" {% endif %}>{{ _('Active') }}</option>
          <option value="deleted" {% if data.get('state', 'none') == 'deleted' %} selected="selected" {% endif %}>{{ _('Deleted') }}</option>
        </select>
      </div>
    </div>
  {% endif %}

{% endblock %}
```

Este archivo contiene las modificaciones necesarias para el template de
creación y edición de datasets. El cambio más visible es la desaparición
del campo "Visibilidad" al crear un dataset, utilizándose siempre el
valor de "Privado".

Verificación de los resultados
==============================

**1.** Iniciar el servidor de CKAN, utilizando paster desde cualquier
directorio.

``` bash
paster serve --reload /etc/ckan/default/development.ini
```

**2.** Ingresar a [http://localhost:5000/](http://localhost:5000/) con
un usuario que:

-   No sea administrador del sistema.
-   Pertenezca a alguna organización.

Acceder al formulario de nuevo dataset y verificar que no aparezca el
campo "Visibilidad":

![dataset\_empty.png](http://datosparaguay.org/xwiki/bin/download/herramientas/ckan_autorizacion/dataset_empty.png?width=600)

**Observación:** debe tenerse en cuenta que el administrador del sistema
no se verá afectado por esta modificación, siendo el único usuario capaz
de publicar un dataset sin necesidad de aprobación.