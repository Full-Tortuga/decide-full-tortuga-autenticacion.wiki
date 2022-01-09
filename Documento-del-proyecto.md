# Nombre del proyecto: decide-full-tortuga-3
* Grupo 3
* Curso escolar: 2021/2022
* Asignatura: Evolución y Gestión de la Configuración

## Miembros del equipo con el esfuerzo realizado en el proyecto
| **Miembro**  | **Implicación** |
| ------------- | :-------------: |
| Bogdan, George Laurentiu  | 10 |
| González Moncalvillo, Pablo  | 10  |
| Romero Pozo, José Carlos  | 10  |
| Sampedro Bernal, Marta  | 10 |
| Domínguez Garoz, Irene Xiang  | [1-10]  |
| Villadiego García, Carlos Jesús  | 10 |

## Enlaces de interés:
* Repositorio de código en GitHub:https://github.com/Full-Tortuga/decide-full-tortuga-autenticacion
* Sistema desplegado en Heroku: https://full-tortuga-3.herokuapp.com/
* Cualquier otro enlace de interés:

# Apartados del documento
## Indicadores del proyecto
*(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)*
| **Miembro del equipo**  | **Horas** | **Commits**  | **LoC** | **Test**  | **Issues** | **Incremento** |
| ------------- | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: | ------------- |
| Laurentiu Bogdan, George  | 50 | 25 | 428 | 2 | 5 | Se ha implementado la persistencia del token del usuario logeado para la votación de usuarios. Configuración de pipeline de pruebas automáticas en GitHub Actions. Contenerización de la aplicación en Docker para su despliegue. Implementación de despliegue continuo en heroku al hacer cambios en el código. |
| González Moncalvillo, Pablo  | 75 | 41| 704 | 6 | 4 | Se ha implementado la funcionalidad de registro mediante usuario y contraseña. Creación de formularios para permitir a los usuarios loguearse y registrarse. Configuración de pipeline de pruebas automaticas.  Tests de backend para nueva funcionalidad y de selenium e2e para las nuevas vistas. |
| Romero Pozo, José Carlos  | 40 | 13 | 500 aprox | 4 | 7 | Se ha implementado una página de inicio con bootstrap para el módulo de autenticación. En esta los usuarios podrán registrarse o iniciar sesión con los diferentes métodos implementados por el equipo. Se ha realizado tests con selenium para esta página de bienvenida. |
| Sampedro Bernal, Marta  | 36 | 11 | 481 | 11 | 3 | Se ha implementado la funcionalidad de una APIRest de usuarios junto con todas sus operaciones CRUD. Además se han realizado los correspondientes tests y se ha hecho uso de React Bootstrap para mejorar la interfaz de usuario del registro de usuarios. |
| Domínguez Garoz, Irene Xiang  | HH | XX | YY | ZZ | II | Descripción breve |
| Villadiego García, Carlos Jesús  | 50 | 13 | 400 | 4 | 5 | Se ha encargado de hacer el contenedor de docker que contiene el servicio LDAP para integración continua. Se ha encargado de configurar el backend de LDAP en la plantilla de local_setting.py además del README.md, testing y lógica de todo lo relacionado con LDAP |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:
* decide-full-tortuga-1: Se ha proporcionado una api rest para el acceso a los usuarios y ellos han proporcionado una página de administración de los usuarios
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración

## Resumen ejecutivo

En este módulo decide-full-tortuga-authentication, a partir de ahora decide-auth, se ha realizado el desarrollo de varias funcionalidades que a continuación se describirán brevemente.

- Formularios: frontend y backend para soportar la autenticación y registro de usuarios.
- API Users: una API Rest para tratar con los recursos de los usuarios
- Landing page: una vista sobre información de las nuevas funcionalidades
- Servicio LDAP: permite registrar usuarios y autenticarse mediante LDAP.

Asimismo, se ha implementado una integración y despliegue continuos, CI/CD, para nuestro modulo en el que se ejecutan los tests, se instalan los requisitos, se realiza una cobertura de código, se realizan migraciones de Django y se despliega en Heroku. 

Básicamente, la idea de los incrementos era otorgar nuevas formas de autenticación y creación de usuarios de forma visual para facilitar a las personas que utilicen Decide la creación de sus propios usuarios sin tener que necesitar permisos de Superusers de Django.

Para realizar un seguimiento y organización del proyecto se ha utilizado la interfaz para la herramienta de control de versiones GitHub de forma en la que se han ido integrando todos los cambios e incrementos realizados por todos los miembros, asignando cada uno de estos cambios en tareas creadas en un tablero de proyecto. Este tablero se ha ido actualizando conforme avanzaba el tiempo y se realizaban cambios o incrementos y las tareas definidas en él debían tener declaradas etiquetas, descripción, asignación, proyecto, y, si procede, el pull request asociado.

Para la comunicación se han utilizado las herramientas de mensajería instantánea Whatsapp y Discord. Y para el desarrollo de código se han utilizado las herramientas preferidas por cada integrante. Los cambios o incidencias que han surgido durante la implementación se han tratado a través de Issues de GitHub.

Se ha utilizado una política de gestión de código mediante pull request en las que era necesario al menos 1 revisión por parte de algún compañero para poder integrar el nuevo código en la rama principal. 


### Descripción del sistema
En esta sección se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

#### Diseño del sistema
El sistema originalmente estaba diseñado para trabajar como un sistema REST API, es decir, es necesario que el cliente envie un token de usuario cuando este desee realizar alguna transacción con el servidor.
![arquitectura REST API](https://i.imgur.com/M9gufER.png)

- Backends configurados para authentication: Se han configurado dos backends para el inicio de sesión en el settings.py.
  - django_auth_ldap.backend.LDAPBackend: Permite la autenticación de un usuario en el sistema desde un servidor LDAP externo. Este método no exporta el token de usuario al session por lo que habrá que hacerlo manualmente en el view para inicio de sesión con LDAP.
  - base.backends.AuthBackend: Permite la autenticación de un usuario en el sistema. Este método está diseñado para que exporte el token a la sesión del usuario.

#### Diseño de navegabilidad del sistema
Se han desarrollado dos pantallas o vistas por parte del equipo de trabajo.
La primera vista, corresponde con welcome.html, una vista que ha sido desarrollada mediante Bootstrap, HTML, CSS y JavaScript. En esta pantalla se puede observar una descripción que indica al usuario un resumen del proyecto y los miembros del equipo de trabajo. Esta vista es accesible desde el endpoint `http://localhost:8000/authentication/bienvenida/`. Esta vista también contiene los enlaces:
- SING UP: Registrarse en la base de datos del sistema.
- SING IN: Iniciar sesión en el sistema mediante usuario y contraseña. Con opción de autenticarse con los datos del sistemas o mediante el LDAP externo de la organización.

La segunda vista, es la vista de inicio de sesión integrada que es accesible desde `http://localhost:8000/authentication/login_form/`. Esta vista ha sido desarrollada utilizando el framework de React. puede acceder a su código desde el siguiente [enlace](https://github.com/Full-Tortuga/decide-full-tortuga-autenticacion/tree/master/decide/authentication/templates/authentication_frontend).
Esta vista contiene los siguientes enlaces:
- Login: Tras introducir las credenciales y pulsar en este botón el usuario es redirigido a la página de bienvenida si el login ha sido exitoso o es devuelto al formulario en otro caso.
- Would you prefer to log in via LDAP? Click here: Renderiza la pantalla iniciar sesion con LDAP.
  - Login(Vista LDAP): Tras introducir las credenciales y pulsar en este botón el usuario es redirigido a la página de bienvenida si el login ha sido exitoso o es devuelto al formulario en otro caso.
  - Not a member yet? Click here to join(Vista LDAP): Renderiza la vista para registrarse en la base de datos del sistema.
- Not a member yet? Click here to join: Renderiza la vista para registrarse en la base de datos del sistema.
  - Register(Vista Registro): Tras introducir las credenciales y pulsar en este botón el usuario es redirigido a la página de bienvenida si el login ha sido exitoso o es devuelto al formulario en otro caso.
#### Subsistemas
No se ha requerido implementar ningún nuevo subsistema para los incrementos que se han realizado en este proyecto.
![subsistemas decide](https://i.imgur.com/pydcELl.png)
Decide es un sistema formado por 8 Subsistemas. Como módulo de autenticación nos hemos tenido que integrar con Cabina y Censo.

-Censo: La integración con este módulo no ha supuesto ningún tipo de problema. Este módulo se encarga de asignar usuarios a votaciones. El censo sólo puede ser definido por administradores del sistema y se origina crendo un nuevo objeto de tipo Census desde el panel. En el objeto Census hay que definir una votación activa (Voting, Este módulo es independiente a Authentication) y un User.

Como Authentication no hemos tenido problemas para registrar nuevos usuarios en la aplicación mediante los incrementos definidos (LDAP, Registro mediante aplicación Web y REST API) y asignar estos nuevos usuarios a votaciones.

-Cabina: La integrción con este módulo ha supuesto algunos problemas a la hora de exportar el token de usuario a session de la aplicación. Debido a que decide originalmente estaba diseñado para trabajar como un sistema REST API la cabina solicita el token de usuario para verificar si el usuario se encuentra en el censo de la votación a la que quiere acceder. 
Dado que en el incremento se han definido varios medios de autenticación en la configuración, no en todos se exporta el token de usuario a la sesión.
#### Cambios del proyecto
- Registro de usuario en la Base de Datos del Sistema: Ahora un usuario sin permisos en el sistema puede registrarse para poder participar en votaciones. Antes de este incremento un usuario sólo podía ser registrado a través de un administrador. Para registrase es necesario introducir los siguientes datos: Nombre, Apellidos, Correo electrónico, Nombre de usuario, Contraseña y Confirmación de contraseña.
- Inicio de sesión de usuarios registrados en la Base de Datos del Sistema: Ahora un usuario puede autenticarse en el sistema introduciendo las credenciales de Nombre de usuario y contraseña introducidas en el registro. 
- Inicio de sesión de usuarios registrados en un servidor LDAP externo al Sistema: Ahora un usuario puede autenticarse en el sistema introduciendo las credenciales de Nombre de usuario y contraseña registradas en un servidor LDAP externo al sistema y gestionado por la organización. No es posible registrarse en el sistema vía LDAP como usuario sólo es posible iniciar sesión si pertenecemos a la organización.
- Vista de inicio de sesión integrado: Pantalla realizado utilizando tecnologías como HTML, CSS, JavaScript, Bootstrap y React. Muestra información acerca del inicio de sesión en el sistema y redirige al usuario a la vista de inicio de sesión integrada, donde el usuario podrá elegir el método para autenticarse en el sistema.  
- API de usuarios del sistema: API REST de usuario que permite realizar operaciones o consultas sobre los usuarios registrados en el sistema. Por ejemplo, devolver un objeto JSON de todos los usuarios registrados en el sistema.

### Visión global del proceso de desarrollo
En esta sección se va a detallar el proceso de desarrollo seguido y las herramientas que se han utilizado a lo largo de dicho proceso. Se va a dar una introducción a la motivación de la elección del módulo de autenticación, luego se va a detallar las herramientas utilizadas, cuáles son sus ventajas en comparación con otras herramientas. Una vez cubierto esos temas se va a tratar el propio proceso de desarrollo, desde la concepción del cambio en el proyecto hasta su puesta en producción, finalmente se va a poner un ejemplo de un cambio concreto que se podría realizar en este módulo.

#### Elección del módulo a desarrollar
El proyecto decide está dividido en múltiples módulos, esto es importante a tener en cuenta ya que va a influenciar de manera significativa el proceso de desarrollo y la elección de las herramientas a utilizar para cada equipo. 
Nuestro equipo ha elegido el módulo de autenticación, este módulo es el encargado de proveer una interfaz a los demás módulos para gestionar la autenticación y autorización de usuarios. 

Es de vital importancia la definición de un correcto proceso de desarrollo, ya que este módulo es clave en el sistema, un incremento mal gestionado podría abrir las puertas a vulnerabilidades que afectarían gravemente el sistema de votación y sus resultados, por ejemplo robando la identidad de otros usuarios y modificando sus votos, o aún más grave, acceder como super usuario y cambiar el resultado de los votos.

#### Herramientas utilizadas en el desarrollo
La elección de las herramientas adecuadas es de gran importancia, ya que estas son el núcleo del proceso de desarrollo, el uso de unas u otras herramientas va a determinar qué protocolos se van a seguir para la gestión de cambios, así como para la gestión de incidencias y la gestión de código fuente.

Para el propio desarrollo de código se ha utilizado la última versión de Visual Studio Code IDE (VS Code). La motivación para el uso de esta herramienta es bastante clara, VS Code es uno de los entornos de desarrollo integrado más utilizado en la actualidad, y no nos sorprende, proporciona facilidades para el desarrollo de código de manera íntegra para todo tipo de lenguajes de programación.

En nuestro caso el proyecto decide consta principalmente de código Python3, pero no se limita a ello, hay ficheros de configuración y ficheros .env de entorno. Para la parte del frontend hay ficheros html y javascript, nosotros hemos usado además Node, que se explicará más adelante, y librerias de frontend como React junto a JSX que añade el lenguaje de marcado integrado en el código. Se ha utilizado además TypeScript para el desarrollo de código para las vistas, ya que es un superconjunto de JavaScript y proporciona mecanismos de seguridad como los tipos de las variables, para asegurarse de no cometer fallos humanos como equivocarse en el tipado de código.
Para el despliegue de la aplicación se han escrito ficheros en Dockerfile y en docker-compose.yml

Como puede ver hay una gran mezcla de lenguajes por lo que tener múltiples entornos de desarrollo no sería lo más óptimo, además, otros entornos de desarrollo que proporcionan soporte para múltiples lenguajes no funcionan igual de bien o se quedan cortos en funcionalidad en comparación con VS Code.

VS Code proporciona una funcionalidad de autocompletado para cualquier extensión de fichero de manera instantánea, además mediante la instalación de extensiones gratuitas desde el market place podemos dotarnos de funcionalidades desarrolladas por la comunidad. VS Code viene con múltiples terminales integradas, lo que facilita la ejecución de comandos de manera paralela de manera sencilla.
Por último y más importante, es gratuito.

La tecnología utilizada para la gestión de código fuente es Git.
Git se ha convertido en el estándar mundial para el control de versiones. ¿Qué es exactamente?

Git es un sistema de control de versiones distribuido. Esto significa que un clon local del proyecto es un repositorio de control de versiones completo. Estos repositorios locales plenamente funcionales permiten trabajar sin conexión o de forma remota fácilmente. Los desarrolladores confirman su trabajo localmente y, a continuación, sincronizan su copia del repositorio con la copia en el servidor. Este paradigma es distinto del control de versiones centralizado, donde los clientes deben sincronizar el código con un servidor antes de crear nuevas versiones.

Para la gestión de incidencias y como repositorio central se ha utilizado la plataforma de GitHub.
Github es un portal para gestionar las aplicaciones que utilizan el sistema Git. Además de permitirte mirar el código y descargarte las diferentes versiones de una aplicación, la plataforma también hace las veces de red social conectando desarrolladores con usuarios para que estos puedan colaborar mejorando la aplicación.

También tiene un sistema de seguimiento de problemas, para que otras personas puedan hacer mejoras, sugerencias y optimizaciones en los proyectos. Ofrece también una herramienta de revisión de código, de forma que no sólo se pueda mirar el código fuente de una herramienta, sino que también se pueden dejar anotaciones para que su creador o tú mismo después si es tu proyecto las podáis revisar. Se pueden crear discusiones también alrededor de estas anotaciones para mejorar y optimizar el código.

#### Ciclo de vida del desarrollo
El ciclo de desarrollo comienza con la concepción de una idea de cambio por ejemplo la implementación de autenticación mediante redes sociales, para concretar la idea y obtener una descripción del cambio que se pretende desarrollar más detallada se va a crear una issue en el tablero del proyecto de GitHub y se va a colocar en el estado To Do, este es el estado en el que las tareas están hasta que un desarrollador decide empezar su desarrollo.

Una vez que se quiera empezar el desarrollo de una tarea se va a pasar al estado de In Progress, luego dependiendo de qué tipo sea la issue se va a crear una rama en Git llamada feature/*, fix/*, test/*, release/*... En este caso vamos a crear la rama feature/autenticacion-redes-sociales

Se debe usar Git para clonar el repositorio localmente y configurarlo en tu entorno local, esto es algo que se hace una sola vez para configurar el proyecto, una vez que se tenga configurado solo hará falta hacer pull de las ramas en las que se desee trabajar y checkout.

Ahora usando VS Code abriremos la carpeta del proyecto local y trabajaremos en la tarea a desarrollar, se irán haciendo commits y push de los cambios para que quede registrado cómo ha ido evolucionando el sistema.

Una vez terminado el desarrollo de la tarea se pasará en el tablero de GitHub a In Review y se creará una Pull Request desde la rama correspondiente hacia master, se enlazará dicha pull request a la tarea y añadiremos reviewers para que puedan comprobar el código que hemos hecho.
Cuando se crea el Pull Request se ejecutarán Actions de manera automática para ejecutar funciones de testeo entre otras cosas para asegurar la calidad del código.

Los reviewers podrán añadir comentarios, hacer peticiones de cambio o aprobar la pull request. En el caso de que se soliciten cambios habrá que modificar lo que se solicite y volver a hacer commit y push a la rama del pull request.
Una vez aprobada la pull request se procederá a hacer merge, pueden suceder dos cosas, que se pueda hacer merge directamente o que haya conflictos. En el caso de haber conflictos se deben resolver localmente haciendo merge de la otra rama a la actual y haciendo push de los ficheros que se han mergeado. 

Cuando se hayan resuelto los conflictos y la pull request esté aprobada se pasará la tarea a Done en el tablero y se hará merge de la pull request.
Una vez mergeado el código se ejecutará el Action de despliegue, que desplegará el código actualizado a producción.

### Entorno de desarrollo (800 palabras aproximadamente)
Para llevar a cabo este proyecto se ha utilizado, en general, el mismo entorno de desarrollo por todos los miembros del equipo salvo con algunas diferencias. En primer lugar se ha usado un Sistema Operativo Linux, ya sea Ubuntu en la versión 20.04 LTS o Fedora en la versión workstation 35, instalado bien en un disco duro externo o bien en una partición del disco de la máquina. Por otro lado, se ha utilizado VS Code (como se ha mencionado anteriormente) en su versión 1.60 o superior para implementar software. En cuanto al despliegue es importante tener instalado una distro de Linux y cumplir una serie de requisitos para que funcione el sistema al completo.

> Los pasos a seguir para poder instalar el sistema son:
1. En primer lugar se deberán instalar las dependencias necesarias para ejecutar el proyecto sin problemas. Esto se hará con el comando:

`sudo apt-get install build-essential python3-dev python2.7-dev libldap2-dev libsasl2-dev tox lcov valgrind chromium-browser chromium-chromedriver`

Además, se deberá tener instalado y activo un entorno virtual python.

`python3 -m venv nombreDirectirio`

`source python3EnvDec/bin/activate`

Instalaremos el paquete integrado para Python wheel para que las distintas herramientas que se utilizan sean interoperables:

`pip install wheel`

Para desactivar este entorno virtual: `deactivate`

2. Cabe destacar que se ha usado la base de datos MongoDB en el proyecto. Por lo tanto, será necesaria la instalación de esta base de datos siguiendo las instrucciones de la [documentación oficial](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) para el SO Ubuntu.

3. Clonar el repositorio remoto en nuestra máquina local con

`git clone https://github.com/Full-Tortuga/decide-full-tortuga.git`

Hay que modificar los ficheros de configuración local_settings.py y settings.py para el correcto funcionamiento del proyecto. Hay un ejemplo de local_settings.py llamado local_settings.example.py.

4. Una vez hecho esto, y corriendo la base de datos, es necesario instalar las dependencias del proyecto que están en el fichero requirements.txt.

`pip install -r requirements.txt`

5. Para configurar e iniciar el cliente LDAP debemos seguir los siguientes pasos:
* Iniciar el servidor LDAP desde docker:
`docker run  -p 389:389 \
            -d carvilgar1us/decideldap`
* Para verificar que el contenedor está corriendo correctamente el servicio sldap:

`ldapsearch -x -b "dc=decide, dc=org" -H ldap://:389`

* El siguiente paso es añadir objetos a la organización:

`sudo su -`

`vim basedn.ldif`

* Copiar lo siguiente en el fichero que se ha creado anteriormente:

`dn: ou=people,dc=decide,dc=org
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=decide,dc=org
objectClass: organizationalUnit
ou: groups`

* Ejecutar el siguiente comando:

`ldapadd -x -D cn=admin,dc=decide,dc=org -W -f basedn.ldif`

* Se debe obtener la siguiente respuesta:

`adding new entry "ou=people,dc=decide,dc=org"`
`adding new entry "ou=groups,dc=decide,dc=org"`

* Para añadir usuarios genere una contraseña mediante el comando y cópiela en el portapapeles, la necesitará para el siguiente paso:

`slappasswd`

* y cree un fichero con la siguiente información y recuerde copiar la contraseña que generó en el paso anterior en userPassword:

`vim ldapusers.ldif`

* Información a copiar en el fichero creado:

`dn: uid=foobar,ou=people,dc=decide,dc=org
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: foo
sn: bar
mail: foobar@gmail.com
userPassword: {SSHA}Zn4/E5f+Ork7WZF/alrpMuHHGufC3x0k
loginShell: /bin/bash
uidNumber: 2000
gidNumber: 2000
homeDirectory: /home/foobar


dn: cn=foobar,ou=groups,dc=decide,dc=org
objectClass: posixGroup
cn: foobar
gidNumber: 2000
memberUid: foobar`

* Ejecutar la siguiente instrucción:

`ldapadd -x -D cn=admin,dc=decide,dc=org -W -f ldapusers.ldif`

* Si se obtiene la siguiente salida, se han realizado correctamente todos los pasos:

`adding new entry "uid=foobar,ou=people,dc=decide,dc=org"`
`adding new entry "cn=foobar,ou=groups,dc=decide,dc=org"`

> Para poder desplegar el sistema en local (opción utilizada durante el desarrollo), tenemos que seguir todos los pasos anteriores y, además, los siguientes pasos:

1. Con la base de datos, el entorno virtual y el servicio sldap iniciados, realizamos las siguientes instrucciones:

`python ./manage.py makemigrations`

`python ./mange.py migrate`

`python ./manage.py runserver`

2. Accedemos a la URL que hemos configurado en local_setting y settings y podremos acceder al sistema.

> También podemos desplegar el sistema mediante una imagen Docker. (Completar)

### Ejercicio de propuesta de cambio
Se nos presenta el siguiente cambio:

“Una vez se registre un usuario, la aplicación redireccionará a este a la página de bienvenida con la sesión iniciada del usuario”

Actualmente, cuando un usuario se registra en nuestro sistema, este redirecciona al usuario a la página de inicio de sesión para que el mismo se conecte.

Para la propuesta del cambio se debería crear una **issue** con un título y la descripción correspondiente a la modificación.

¿Cómo se abre una issue?

1. Nos dirigimos al menú superior de nuestro repositorio en www.github.com y clicamos en la sección “Issues”.

2. En la presente pantalla encontramos un botón que debemos pulsar: “New issue”. Este nos abre un formulario a rellenar con el título y la descripción anteriormente mencionados.

3. En el menú de la derecha podremos asignar la issue a miembros en concreto del equipo, etiquetar la issue según prioridad o tipo (bug, documentation, feature, etc.), ligarla a nuestro proyecto y tras originarla en “Submit new issue”, también podríamos asignarla a una pull request, si fuera el caso.

Una vez abierta la issue, se trataría de cerrarla. Para ello, antes de todo, abrimos la terminal y nos situamos en la carpeta de nuestro proyecto (suponemos que lo tenemos correctamente funcionando en nuestro equipo local). Lo primero que debemos hacernos es asegurarnos de que estamos “al día” y que los cambios que realicemos se harán en la última versión existente del proyecto.

1. Hacemos `git checkout master` para asegurarnos de que estamos en la rama master.

2. Acto seguido tecleamos `git pull` y de esta forma tendremos actualizado nuestra versión local.

Tras hacer esto, para no ver comprometido el funcionamiento de la rama principal, se creará una **rama** nueva en la que se harán todos los cambios oportunos y los commits que se consideren necesarios.

1. Con el comando `git checkout -b task` originaremos una nueva rama llamada “task” y al mismo tiempo estamos moviéndonos a esta (para enviar nuestra rama local al servidor, deberemos hacer `git push origin task`).

2. Una vez en la rama, generaremos todos los cambios pertinentes y cuando queramos subirlos a la rama en remoto tendremos que hacer lo siguiente.

    2.1. Tras hacer los cambios, los comprobamos `git status` esto nos dirá los archivos modificados, nuevos y borrados.

    2.2. Podremos añadir archivos al commit con `git add <file>` o descartar los cambios realizados en el directorio de trabajo con `git restore <file>`.

    2.3. Una vez que hayamos añadido todos los archivos que queremos en el commit, escribimos `git commit -m “Mensaje del commit”` y ya solo quedaría hacer `git push` para que la rama en remoto esté actualizada.

3. Cuando se crea terminada la tarea se procederá a mergear la rama master en la creada para resolver posibles conflictos entre ellas antes de hacer la pull request.

    3.1. La rama master ha podido seguir actualizándose mientras se realizaba la tarea, por lo que tendremos que repetir los pasos ya mencionados (`git checkout master` → `git pull`).

    3.2. Una vez actualizada volveremos a nuestra rama (`git checkout task`) y efectuaremos el merge con `git merge master`.

    3.3. Esta última operación puede dar lugar a conflictos como ya se ha dicho, si eso sucede, la operación se abortará y se le dirá que debe resolverlos.

        3.3.1. Si hay conflictos, podemos resolverlos en nuestro entorno de desarrollo como podría ser VS Code. Al abrir el proyecto, nos mostrará los archivos con conflictos y nos dará la opción de conservar los cambios de nuestra rama, los de master o una combinación de ambos.

        3.3.2. Tras resolver los conflictos se tendrá que hacer de nuevo un commit con los nuevos cambios y un push de la misma forma que se explicó anteriormente.

    3.4. Si no hubiera conflictos simplemente se haría `git push` tras el merge.

Ya tenemos nuestra rama actualizada con los cambios de master, ¿cómo hacemos ahora para que esté en la rama principal y todo el mundo tenga acceso al cambio propuesto?

Para ello se crea una **pull request** de la siguiente forma:

1. En el menú superior de nuestro repositorio de Github, a la derecha de “Issues”, se encuentra “Pull requests”, ahí dentro podremos pulsar en “New pull request”.

2. En esa ventana le daremos a “Create pull request” con la rama que nos interesa y podremos rellenar datos como los anteriores mencionados en la creación de la issue y asignar la tarea de tal manera que cuando se mergee la pull request, se cerrará su correspondiente issue automáticamente.

3. Una vez creada, se ejecutarán las actions especificadas en el proyecto y si se ejecutan bien y un miembro del equipo la aprueba, el mergeo se desbloqueará.

4. Puede darse el caso de que antes de mergearse, algún miembro del equipo pida que se realicen más cambios en la rama o bien que no pase los checks de las actions. En esos casos se deberán solucionar los asuntos en la rama de nuevo y volver a repetir el proceso de mergeo. 


### Conclusiones y trabajo futuro
Este proyecto nos ha servido para aprender a trabajar en grupos grandes donde dependíamos los unos de los otros: No solo teníamos que coordinarnos con nuestro equipo, sino que teníamos que hacer un esfuerzo por integrarnos con otros por lo que debía haber un compromiso de responsabilidad y confianza por ambas partes además de un sentido de la adaptabilidad a los cambios.

Esto nos ha llevado a adquirir las llamadas habilidades “soft” que son tales como la comunicación, la negociación y resolución de conflictos, el liderazgo, capacidad de trabajar bajo presión y gestión del tiempo, etc. a través de las issues y pull requests entre otros.

Para organizarnos hemos puesto en marcha un modelo de organización democrático, puesto que todos estábamos involucrados y hablábamos las cosas entre nosotros antes de realizar cualquier gran cambio. Estos cambios venían reflejados después en los commits que se hacían en las respectivas ramas.

Finalmente, tras haber vivido dicha experiencia, ¿qué más cambios se podrían aportar para mejorar el presente proyecto?

Antes de comenzar con el desarrollo del mismo, se plantearon distintos incrementos, de los cuales solo se ha hecho una parte por lo que una buena propuesta sería implementar todo lo planteado en un principio que era:

* Registro y autenticación mediante correo electrónico
* Registro y autenticación mediante protocolos OAuth2 que se integraría con redes sociales
