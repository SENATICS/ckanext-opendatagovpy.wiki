1.  [Introducción](#introducci%C3%B3n)
2.  [Creación de una Organización](#creaci%C3%B3n-de-una-organizaci%C3%B3n)
3.  [Inclusión de un usuario a la
    Organización](#inclusi%C3%B3n-de-un-usuario-a-la-organizaci%C3%B3n)
4.  [Aprobación de un Dataset](#aprobaci%C3%B3n-de-un-dataset)
5.  [Conclusión](#conclusi%C3%B3n)

Introducción
============

La metodología de apertura de datos que ofrece CKAN está basada en el
concepto de los datasets.Un dataset de CKAN es una colección de recursos
de datos (como ficheros), junto con una descripción y otra información,
unida a una URL. Los conjuntos de datos son lo que los usuarios ven
cuando buscan un dato.

A su vez, la administración de datasets es responsabilidad de las
organizaciones de CKAN.
Las organizaciones en CKAN son utilizadas para crear, gestionar y
publicar colecciones de datasets. Los usuarios pueden tener diferentes
perfiles en una organización, dependiente de su nivel de autorización
para crear, editar y publicar datasets.

De modo a facilitar la gestión de los datasets, se propone un proceso
para su publicación. Del proceso propuesto participan los siguientes
actores:

-   **Administrador de la Organización:** Encargado de la gestión de la
    organización. Puede agregar, aprobar, editar y eliminar datasets,
    así como también administrar a los miembros de una organización.
-   **Administrador del Sistema:** responsable de la gestión del portal
    CKAN. Cabe destacar que un administrador del sistema es
    necesariamente administrador de todas las organizaciones registradas
    en el portal. Además, tiene permisos adicionales como la posibilidad
    de publicar un dataset sin necesidad de aprobación.
-   **Usuario:** Usuario de CKAN. Una vez añadido a la organización
    puede agregar datasets privados y editar datasets existentes, pero
    no administrar a los miembros de una organización.

El proceso de publicación de un dataset consta de dos etapas: la
creación de un dataset privado por parte del usuario y la posterior
aprobación del administrador de la organización. La siguiente figura
presenta el proceso general de publicación de un dataset.

![dataset\_publish.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/dataset_publish.png?width=900)Este
tutorial presenta los distintos procesos de los cuales es responsable un
administrador, ya sea del sistema o de una organización, necesarios para
la publicación de un dataset en CKAN. En primer lugar, el administrador
es el responsable de gestionar el cumplimiento de los requisitos mínimos
para permitir a un usuario crear un dataset.

Estos requisitos son:

-   Debe existir una organización en la cual publicar el dataset: la
    creación de organizaciones es responsabilidad del administrador del
    sistema.
-   El usuario que desea publicar el dataset debe pertencer a la
    organización: la inclusión de usuarios en una organización es
    responsabilidad del administrador de la misma.

Más información sobre el proceso de creación de datasets por parte de un
usuario puede encontrarse en la página correspondiente de la wiki:
[http://datosparaguay.org/xwiki/bin/edit/herramientas/creacion\_dataset](http://datosparaguay.org/xwiki/bin/view/herramientas/creacion_dataset "Creación de Datasets").

Posteriormente, es responsabilidad del administrador de cada
organización verificar y aprobar para su publicación los datasets
creados por usuarios.

Creación de una Organización
============================

La siguiente figura presenta el proceso de **creación de una
organización** por parte del administrador del sistema.

![Creación de Organización.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/Creaci%C3%B3n%20de%20Organizaci%C3%B3n.png?width=800)

Para crear una organización en un portal CKAN pueden seguirse los
siguientes pasos:

**1.**Ingresar a la página del listado de organizaciones, siguiendo el
enlace en el menú superior de CKAN, y presionar el botón "Agregar
Organización".

![org\_create.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/org_create.png?width=800)

**2.** Completar el formulario de nueva organización, el cual incluye
los siguientes campos:

-   Nombre: para identificar la organización.
-   Descripción: un breve comentario acerca de la organización.
-   Imagen: para utilizar como logo de la organización en el portal.

![org\_create1.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/org_create1.png?width=800)

Una vez completado el formulario de nueva organización, presionar el
botón "Crear Organización" para completar el proceso de creación. Los
pasos a seguir para añadir usuarios a la organización se describen el la
siguiente sección.

Inclusión de un usuario a la Organización
=========================================

Una vez creada la organización, es necesario añadir al usuario a la
misma, de modo a permitirle la creación de datasets. La siguiente figura
presenta el proceso de **inclusión de un usuario a la organización** por
parte del administrador de la misma.

![Inclusión de Usuario a
Organización.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/Inclusión%20de%20Usuario%20a%20Organización.png)

Un usuario puede añadirse a la organización mediante los siguentes
pasos:

**1.** En la página de la organización a la cual se desea agregar al
usuario, presionar el botón "Administrar".

![user\_create.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/Inclusi%C3%B3n%20de%20Usuario%20a%20Organizaci%C3%B3n.png?width=800)

**2.** Se desplegará la página de administración de la organización en
cuestión, donde pueden editarse los diferentes atributos de la misma.
Para añadir un usuario a la organización, ingresar a la pestaña
"Miembros".

![user\_create1.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/user_create.png?width=800)

**3.** A continuación se desplegará la lista de miembros actuales de la
organización con su respectivo rol. Los miembros de una organización
pueden tener uno de los siguientes roles:

-   **Administrador:**responsable de la gestión de datasets y usuarios
    de una organización, como se describió al inicio de este tutorial.
-   **Editor:**puede agregar datasets privados y editar datasets, pero
    no publicar datasets ni gestionar los usuarios de la organización.
    Este es el rol que debe asignarse normalmente para permitir a un
    usuario crear datasets.
-   **Miembro:**puede ver los datasets privados de la organización, pero
    no puede gestionar usuarios ni datasets.

![user\_create2.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/user_create2.png?width=800)

Presionar el botón "Agregar Miembro".

**4.** Se mostrarán en pantallas las opciones para añadir un usuario
existente o para invitar a nuevos usuarios. Si el usuario que se desea
añadir a la organización no está registrado en CKAN, ingresar su
dirección de correo electrónico en el campo correspondiente y presionar
el botón "Agregar Miembro."

![user\_create3.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/user_create3.png?width=800)

CKAN enviará una dirección a la dirección de correo electrónico
proveída, incluyendo un enlace para facilitar el registro del usuario.

**5.** Si el usuario ya está registrado en CKAN, ingresar su nombre de
usuario en el campo correspondiente y seleccionar el rol del usuario
dentro de la organización. De acuerdo al proceso planteado en este
documento, para permitir al usuario crear datasets privados debe
asignársele el rol de **editor**.

![user\_create4.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/user_create4.png?width=800)

Finalmente, presionar el botón "Agregar Miembro". Con esto se habrá
añadido al usuario seleccionado a la organización.

Aprobación de un Dataset
========================

Los datasets creados por usuarios se mantienen privados hasta ser
revisados y publicados por un administrador de la organización. Es
responsabilidad del administrador verificar que el dataset y sus
recursos cumplan con los requisitos mínimos de calidad establecidos para
su publicación. La siguiente figura presenta el proceso de **aprobación
de un dataset** por parte del administrador de la organización.

![Aprobación de Datasets.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/Aprobaci%C3%B3n%20de%20Datasets.png?width=800)

Un dataset puede aprobarse mediante los siguientes pasos:

**1.** En la página de la organización a la cual pertenece el dataset,
seleccionar el dataset que se desea aprobar. Los datasets privados
(pendientes de aprobación) se distinguen mediante una etiqueta de
"Privado" y la figura de un candado*.*

![approve\_dataset.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/approve_dataset.png?width=800)

**2.** En la página del dataset, en la cual se presenta un resumen del
mismo, presionar el botón "Administrar".

![approve\_dataset1.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/approve_dataset1.png?width=800)

**3.** A continuación se desplegará la página de administración del
dataset. Antes de aprobar el dataset, el administrador deberá verificar
los datos que se presentan en esta página.Esto incluye:

-   Los metadatos del datasets que se presentan en el formulario de
    edición.
-   Los metadatos y los archivos y enlaces correspondientes a los
    recursos del dataset, los cuales pueden encontrarse bajo la pestaña
    de "Recursos".

![approve\_dataset2.png](http://datosparaguay.org/xwiki/bin/download/herramientas/aprobacion_dataset/approve_dataset2.png?width=800)

Una vez culminada la verificación del dataset y sus recursos, el
administrador puede cambiar la visibilidad de "Privado" a "Público" y
presionar el botón "Actualizar Conjunto de datos". Con esto el dataset
estará disponible para el público en general.

Si el administrador encuentra algún problema en el dataset o alguno de
sus recursos, el dataset no deberá ser publicado. El administrador puede
describir el problema en un correo electrónico al autor del dataset,
cuya información de contacto se encuentra en el formulario del dataset,
de modo a que el inconveniente sea solucionado. Con esto la aprobación
del dataset queda postergada.

Conclusión
==========

Al finalizar los pasos especificados en este tutorial, se habrá
publicado un dataset para su visualización y utilización por parte de
cualquier visitante del portal CKAN. Aunque podrán hacer uso del mismo,
los usuarios que no formen parte de la organización no podrán modificar
el dataset.
