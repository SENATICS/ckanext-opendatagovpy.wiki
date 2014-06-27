1.  [Requerimientos](#requerimientos)
2.  [Instalación](#instalaci%C3%B3n)
3.  [Ingresar al sitio por primera vez](#ingresar-al-sitio-por-primera-vez)
4.  [Estructura de CKAN](#estructura-de-ckan)
    1.  [Datasets y recursos](#datasets-y-recursos)
    2.  [Usuarios, organizaciones y
        autorización](#usuarios-organizaciones-y-autorizaci%C3%B3n)
5.  [Administración del sitio](#administraci%C3%B3n-del-sitio)
    1.  [Guía para el sysadmin](#gu%C3%ADa-para-el-sysadmin)
        1.  [Configuraciones básicas](#configuraciones-b%C3%A1sicas)
        2.  [Gestión de organizaciones y
            datasets](#gesti%C3%B3n-de-organizaciones-y-datasets)
    2.  [Guía para el usuario
        registrado](#gu%C3%ADa-para-el-usuario-registrado)
        1.  [Registrarse e iniciar sesión](#registrarse-e-iniciar-sesi%C3%B3n)
        2.  [Características para los
            editores](#caracter%C3%ADsticas-para-los-editores)
            1.  [Crear datasets](#crear-datasets)
            2.  [Editar datasets](#editar-datasets)
            3.  [Agregar recursos a un
                dataset](#agregar-recursos-a-un-dataset)
            4.  [Borrar un dataset](#borrar-un-dataset)
            5.  [Crear una organización](#crear-una-organizaci%C3%B3n)
            6.  [Gestionar organizaciones](#gestionar-organizaciones)
        3.  [Encontrar datos](#encontrar-datos)
            1.  [Búsqueda en la web](#b%C3%BAsqueda-en-la-web)
            2.  [Búsqueda dentro de una
                organización](#b%C3%BAsqueda-dentro-de-una-organizaci%C3%B3n)
            3.  [Explorar datasets](#explorar-datasets)
        4.  [Personalización](#personalizaci%C3%B3n)
        5.  [Servicio de noticias](#servicio-de-noticias)
        6.  [Perfil de usuario](#perfil-de-usuario)

6.  [CKAN API](#ckan-api)

Requerimientos
==============

-   Python
-   PostgreSQL
-   libpq
-   pip
-   virtualenv
-   Git
-   Apache Solr
-   Jetty
-   OpenJDK 6

Para más información acerca de CKAN ir a:
[http://docs.ckan.org/en/latest/contents.html](http://docs.ckan.org/en/latest/contents.html)

Instalación
===========

Existen dos maneras de instalar CKAN, "from package" y "from source".
Como el SO utilizado para la guía es Ubuntu 12.04, el tipo de
instalación que se va a utilizar es "from package".

Si se desea instalar CKAN en un la última versión de Ubuntu, la 14.04,
existen algunos problemas ocasionados por la versión de las dependencias
que se instalan. Particularmente, se esperan problemas en la
configuración de:

-   solr-jetty
-   apache2

La documentación para solucionar estos problemas, y otros que puedan
presentarse durante la instalación en Ubuntu 14.04, puede consultarse
siguiendo este enlace:
[https://github.com/ckan/ckan/issues/1651](https://github.com/ckan/ckan/issues/1651)

Para una guía de instalción "from source" ir a:
[http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html).

Asegurarse de tener los siguientes paquetes, de lo contrario
instalarlos: python-dev, postgresql, libpq-dev, python-pip,
python-virtualenv, git-core, solr-jetty, openjdk-6-jdk y apache2.

1. Actualizar el índice de paquetes de Ubuntu:

    ```bash
    sudo apt-get update
    ```

2. Instalar los paquetes que requiere CKAN:

    ``` bash
    sudo apt-get install -y nginx libapache2-mod-wsgi libpq5
    ```

3. Crear los directorios y el entorno virtual para CKAN:

    ```bash
    mkdir -p ~/ckan/lib
    sudo ln -s ~/ckan/lib /usr/lib/ckan
    mkdir -p ~/ckan/etc
    sudo ln -s ~/ckan/etc /etc/ckan
    
    sudo mkdir -p /usr/lib/ckan/default
    sudo chown `whoami` /usr/lib/ckan/default
    virtualenv --no-site-packages /usr/lib/ckan/default
    . /usr/lib/ckan/default/bin/activate
    ```

4. Instalar el paquete CKAN desde el repositorio raíz:

    ```
    pip install -e 'git+https://github.com/okfn/ckan.git@ckan-2.2\#egg=ckan'
    pip install -r /usr/lib/ckan/default/src/ckan/requirements.txt
    ```

    Observación: verificar con pip freeze si la instalación se realizó
    correctamente.

5. Crear un usuario ckan\_default:

    Importante: verificar que el entorno virtual no esté activado.

    ```programming
    sudo -u postgres createuser -S -D -R -P ckan_default
    ```

6. Crear una base de datos ckan\_default, cuyo propietario debe ser el
usuario ckan\_default:

    ```bash
    sudo -u postgres createdb -O ckan_default ckan_default -E utf-8
    ```

7. Crear el archivo de configuración de CKAN:

    ```bash
    sudo mkdir -p /etc/ckan/default
    sudo chown -R 'whoami' /etc/ckan/
    . /usr/lib/ckan/default/bin/activate
    cd /usr/lib/ckan/default/src/ckan
    paster make-config ckan /etc/ckan/default/development.ini
    ```

8. Editar el archivo de configuración (development.ini):

    ```bash
    sqlalchemy.url = postgresql://ckan_default:pass@localhost/ckan_default
    ckan.site_id = default
    ```

9. Editar el archivo de configuración (production.ini):

    ```bash
    sqlalchemy.url = postgresql://ckan_default:pass@localhost/ckan_default
    ```
    
    Observación: reemplazar "pass" por la contraseña del usuario
    ckan_default de la base de datos postgres.

10. Editar el archivo de configuración de jetty (/etc/default/jetty):

    ```bash
    NO_START=0 # (line 4)
    JETTY_HOST=127.0.0.1 # (line 15)
    JETTY_PORT=8983 # (line 18)
    ```

 Observación: también podría ser necesario setear la variable
 JAVA\_HOME=/usr/lib/jvm/java-6-openjdk-amd64/.

11. Iniciar el servicio jetty:

    ```bash
    sudo service jetty start
    ```

12. Comprobar que se instaló correctamente yendo a:
[http://localhost:8983/solr/](http://localhost:8983/solr/), allí debería
abrirse la página de bienvenida de Solr.

13. Reemplazar el archivo schema.xml que viene por default para apuntar
al que trae el paquete de instalación de CKAN:

    ```bash
    sudo mv /etc/solr/conf/schema.xml /etc/solr/conf/schema.xml.bak
    sudo ln -s /usr/lib/ckan/default/src/ckan/ckan/config/solr/schema-v.xml
    /etc/solr/conf/schema.xml
    ```

    Observación: reemplazar "schema-v.xml" con alguno de los archivos schema
    disponibles en el directorio CKAN.

14. Reiniciar el servicio jetty:

    ```bash
    sudo service jetty restart
    ```

15. Cambiar la url de Solr en el archivo de configuración de CKAN
(development.ini):

    ```bash
    solr_url=http://127.0.0.1:8983/solr
    ```

16. Inicializar la base de datos de CKAN y crear enlace a who.ini:

    ```bash
    cd /usr/lib/ckan/default/src/ckan
    paster db init -c /etc/ckan/default/development.ini
    
    ln -s /usr/lib/ckan/default/src/ckan/who.ini /etc/ckan/default/who.ini
    ```

17. Iniciar el servicio que levantará el sitio CKAN:

    ```bash
    cd /usr/lib/ckan/default/src/ckan
    paster serve /etc/ckan/default/development.ini
    ```

18. Ir a el sitio CKAN:
[http://localhost:5000/](http://localhost:5000/ckan)

Ingresar al sitio por primera vez
=================================

1. El primer paso para poder loguearse al sitio por primera vez es
crear un usuario administrador. Para ello, ingresar al entorno virtual y
ejecutar el comando:

    ```bash
    paster --plugin=ckan sysadmin add admin
    --config=/etc/ckan/default/development.ini
    ```

    La primera vez que ingrese al sitio, le pedirá configurar el usuario y
    contraseña del administrador.
    
    También desde el sitio podrá crear nuevos usuarios, los cuales podrán
    loguearse en el sitio y realizar cambios en el mismo.

2. Si se desea crear datos de prueba, ejecutar:

    ```bash
    paster --plugin=ckan create-test-data
    --config=/etc/ckan/default/development.ini
    ```

3. Si se desea cambiar el título del sitio CKAN, ir a los archivos de
configuración (development.ini/production.ini) y cambiar:

    ```bash
    ckan.site_title = "Mi Título"
    ```
    
    Observación: para que los cambios en los archivos de configuración sean
    visibles, reiniciar el Apache.

Estructura de CKAN
==================

Datasets y recursos
-------------------

Para CKAN los datos son publicados en unidades denominadas "datasets".
Un dataset es un conjunto de datos, por ejemplo: las estadísticas de
crimen por región, las cifras de gasto para un departamento del
gobierno, o las lecturas de temperatura de varias estaciones
meteorológicas.

Cuando los usuarios buscan un dato, los resultados de la búsqueda serán
datasets individuales.

Un dataset contiene dos cosas:

Información o metadatos acerca de los datos. Por ejemplo, el título y el
publicador, fecha, formatos disponibles, etc.

Un serie de recursos, que mantienen los datos en sí. Un recurso puede
estar en formato CVS, PDF, XML, etc.

Usuarios, organizaciones y autorización
---------------------------------------

Los usuarios de CKAN pueden registrarse con cuentas de usuario y
loguearse. Normalmente no es necesario iniciar sesión en el sitio para
buscar o visualizar datos, pero sí es necesario para todas las funciones
de publicación: creación de datasets, modificación, etc; siempre que el
usuario tenga los permisos apropiados.

Usualmente, cada dataset pertenece a una organización. Una instancia
CKAN puede contener cualquier número de organizaciones. Por ejemplo, las
organizaciones podrían ser cada departamento de un estado, cada cual con
su propio flujo de trabajo y autorizaciones.

El administrador de una organización puede añadir usuarios individuales
a ella, con diferentes roles según el nivel de autorización necesario.
Un usuario en una organización podrá crear datasets que pertenecerán a
la organización de la cual es miembro.

Los datasets que no pertenezcan a ninguna organización, podrán ser
modificados por cualquier usuario registrado.

Administración del sitio
========================

Guía para el sysadmin
---------------------

El sysadmin es quien posee control total sobre una instancia de CKAN.
Solo se pueden agregar sysadmins por medio del comando paster.

### Configuraciones básicas

Acceder a la página de administración vía url:
[http:/<my-ckan-url\>/ckan-admin.](http://<my-ckan-url>/ckan-admin/trash/.)

-   Título del sitio.
-   Estilo: se puede elegir uno de cinco esquemas de colores como tema
    del sitio.
-   Logo.
-   About: texto que será mostrado en la página "about".
-   Texto de introducción: el cual aparecerá en la página principal del
    sitio.
-   CSS: para cambios de estilo simples.
-   Entre otros.

![customize\_look\_and\_feel.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/customize_look_and_feel.jpg)

### Gestión de organizaciones y datasets

El sysadmin tiene acceso completo a las cuentas de usuarios,
organizaciones y datasets.

Por ejemplo, para añadir o eliminar usuarios de una organización,
cambiar el rol de un usuario en la organización, eliminar la
organización o editar su descripción, etc; se debe visitar la página
principal de organizaciones. Desde allí el sysadmin podrá realizar todas
las funciones de administración de la organización.

Similarmente, para editar, actualizar o borrar un dataset, se debe
visitar la página de datasets y utilizar el botón "Edit". Como sysadmin
se podrán visualizar todos los datasets del sitio, incluyendo aquellos
que son privados de una organización.

Para eliminar un dataset permanentemente ir a:
[http:/<my-ckan-url\>/ckan-admin/trash/.](http://<my-ckan-url>/ckan-admin/trash/.)

Guía para el usuario registrado
-------------------------------

### Registrarse e iniciar sesión

![register\_account.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/register_account.jpg)

### Características para los editores

#### Crear datasets

1. Se puede acceder a la ventana de Crear dataset de dos maneras:

    -   Haciendo click en el botón "Datasets" del menú principal y luego en
        el botón "Add Dataset".
    -   Haciendo click en el botón "Organizations" del menú principal. Luego
        seleccionar la página de la organización que será propietaria del
        dataset y luego en el botón "Add Dataset".

2. La información que se deberá proporcionar acerca del dato es la
siguiente:

    -   Título: breve y específico.
    -   Descripción: una descripción más detallada del dataset, inlcuyendo
        información como de dónde provienen los datos, etc.
    -   Tags: para ayudar a la gente a encontrar los datos.
    -   Licencia: información acerca del tipo de licencia del dato, para que
        la gente sepa cómo puede utilizar los datos.
    -   Organización: propietario del dataset. Aquí se deplegarán todas las
        organzaziones a las cuales pertenezca el usuario.
        
    ![add\_dataset\_1.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/add_dataset_1.jpg)

3. Una vez llenados los campos de la sección anterior, hacer click en
el botón "Next: Add Data".

    ![add\_dataset\_2.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/add_dataset_2.jpg)

    Aquí es donde el usuario podrá añadir uno o más recursos los cuales
    contendrán los datos para el dataset.

4. Agregar recursos al dataset.

    -   Nombre: el nombre del recurso.
    -   Descripción: una breve descripción del recurso.
    -   Formato: CSV, XLS, JSO, PDF, etc.

5. Si se quiere agregar más recursos al dataset, hacer click en el
botón "Sava and another". Una vez finalizada la carga de recursos, hacer
click en el botón "Next: Additional Info".

    ![add\_dataset\_3.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/add_dataset_3.jpg)

    Aquí se deberán completar los datos adicionales que se deseen.

6. Hacer click en el botón "Finish" para guardar el dataset.

#### Editar datasets

Un dataset puede ser editado por el usuario que lo creo, o por cualquier
miembro de la organización propietaria del mismo.

1. Ir a la página de datasets. Allí se listarán todos los datasets.

2. Seleccionar el dataset que se desea editar y luego hacer click en el
botón "Edit".

3. CKAN abrirá la página de edición y allí se podrá cualquier
informacióndel dataset.

4. Al finalizar, hace click en el botón "Update dataset" para salvar
los cambios.

    ![edit\_dataset.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/edit_dataset.jpg)

#### Agregar recursos a un dataset

1. Ir a la página de edición del dataset.

2. En el costado izquierdo, hacer click en el botón "Add new resource".

3. Al finalizar la edición, hacer click en el botón "Update resource" o
"Add new resource" para guardar los cambios. Alternativamente hacer
click en "Delete resource" si desde eliminarlo.

#### Borrar un dataset

1. Ir a la página de edición del dataset.

2. Hacer click en el botón "Delete".

3. CKAN mostrará un cuadro de diálogo. Para finalizar el borrado haer
click en "Confirm".

#### Crear una organización

1. Ir a la página de organizaciones.

2. Hacer click en el botón "Add Organization".

3. CKAN mostrará la página de "Create an Organization".

4. Completar los datos requeridos: nombre de la organización y
opcionalmente, una descripción y una imagen.

5. Hacer click en el botón "Create Organization" y se guardarán los
cambios.

    ![create\_organization.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/create_organization.jpg)

#### Gestionar organizaciones

Cuando un usuario crea una organización, CKAN automáticamente convierte
a ese usuario en el administrador de la organización.

Entrando a la página de la organización, se podrá visualizar el botón
"Admin". Haciendo click en dicho botón, CKAN mostrará la página de
administración.

Desde allí se podrá:

-   Info: Editar la información de la organización.
-   Miembros: Añadir, remover o cambiar roles de acceso para los
    diferentes usuarios miembros de la organización.

    ![manage\_organization.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/manage_organization.jpg)

Por defecto CKAN ofrece tres roles: miembro, editor y administrador.

### Encontrar datos

#### Búsqueda en la web

Para encontrar datasets en CKAN, se puede escribir cualquier combinación
de palabras en la caja de búsqueda de cualquier página. CKAN mostrará la
primera página de resultados de la búsqueda.

Para búsquedas con demasiados resultados, CKAN provee una variedad de
filtros que son de mucha ayuda. Los filtros pueden combinarse.

Si los datos se encuentran divididos por áreas geográficas, es posible
ejecutar CKAN con una extensión que permite la búsqueda por medio de la
selección de determinadas áreas en el mapa.

    ![search\_the\_site.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/search_the_site.jpg)

#### Búsqueda dentro de una organización

Si se desea buscar un dato de una organización en particular, basta con
ingresar a la página de dicha organización y realizar allí la búsqueda.

#### Explorar datasets

Una vez encontrado el dataset de interés, CKAN mostrará la página del
mismo. Esto incluye:

-   El nombre, descripción y cualquier otra información acerca del
    dataset.
-   Link y breves descripciones de cada uno de sus recursos.

![exploring\_datasets.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/exploring_datasets.jpg)

La página del dataset también contiene otras dos tablas:

-   Activity stream: historial de cambios del dataset.
-   Related items: links a páginas web relacionadas con el dataset.

Si el dataset es de interés, se puede hacer click en el botón "Follow"
para ser notificado cuando hayan cambios.

### Personalización

### Servicio de noticias

En la parte superior de la página, seleccionar "Dashboard". CKAN
mostrará las noticias del usuario. Esto permite visualizar los cambios
en los datasets de los cuales el usuario es seguidor, así como los
cambios en los datasets de organizaciones de las cuales es usuario es
seguidor.

Si se desea dejar de seguir un dataset, ir a la página del dataset y
hacer click en el botón "Unfollow".

 ![manage\_news\_feed.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/manage_news_feed.jpg)

### Perfil de usuario

Un usuario registrado puede cambiar su información en cualquier momento.
Para ello, se debe hacer click en el botón de configuración (la rueda
dentada) en la parte superior de la página.

Una vez realizadas las modificaciones, hacer click en el botón "Update
Profile" para que salvar los cambios.

![manage\_user\_profile.jpg](http://datosparaguay.org/xwiki/bin/download/CKAN_Guide/WebHome/manage_user_profile.jpg)

CKAN API
========

Es una potente API de estilo RPC que expone todas las características
básicas de CKAN a clientes de la API. Toda la funcionalidad básica de un
sitio web CKAN (todo lo que se puede hacer con la interfaz web y más)
puede ser utilizado por código externo que llama a la API CKAN.

Por ejemplo, por medio del uso de la API de CKAN su aplicación puede:
obtener listas con formato JSON de conjuntos de datos; grupos de un
sitio u otros objetos CKAN, conseguir una plena representación JSON de
un conjunto de datos, de recursos o de otro objeto; la búsqueda de
paquetes o recursos que respondan a una consulta; crear, actualizar y
eliminar bases de datos, recursos y otros objetos; conseguir un flujo de
actividad de los conjuntos de datos que recientemente cambiaron en un
sitio.

Para una documentación detalla acerca de CKAN API ir a:
[http://docs.ckan.org/en/latest/api.html](http://docs.ckan.org/en/latest/api.html).
