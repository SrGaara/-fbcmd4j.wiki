Welcome to the -fbcmd4j wiki!

Nombre: Arturo Abud Nuñez	Matrícula: 2772697
Nombre del curso: 
COMPUTACION EN JAVA	Nombre del profesor: 
Lorenza Illanes Díaz Rivera
Módulo:
2	Actividad:
Avance de EVIDENCIA 2
Fecha:  10/10/2017
Bibliografía: 
FACEBOOK. (2017). Referencia de permisos: inicio de sesión con Facebook. 10/10/2017, de FACEBOOK Sitio web: https://developers.facebook.com/docs/facebook-login/permissions/v2.5
FACEBOOK. (2017). Facebook4J. 10/10/2017, de FACEBOOK Sitio web: http://facebook4j.github.io/en/index.html 
LOGGIN SERVICES. (2017). Apache Log4j 2. 10/10/2017, de LOGGIN.APACHE Sitio web: http://logging.apache.org/log4j/2.x/ 



Objetivo:
Aplicaremos los conocimientos adquiridos en Java a lo largo del curso e introduciremos el uso de librerías de código libre para consumir servicios web y crearemos una aplicación en línea de comando. A partir del tema 4, el participante tendrá las bases suficientes para iniciar la creación de la evidencia del curso. La evidencia será entregada en tres etapas, tratando cada una de lo siguiente:
 Avance 1. Ambiente de desarrollo y requerimientos 
Avance 2. Investigación, diseño y programación. Avance 
3 entrega final. Programación y documentación. 

Procedimiento:
Investigación Para interactuar con Facebook mediante cualquier aplicación, se requiere ser parte de la red de desarrolladores de Facebook (https://developers.facebook.com/) . Como parte de esta entrega incluirás:
1.	La creación de una aplicación en Facebook. Documentar los pasos a seguir para crear la aplicación llamada “fbcmd4j”.

2.	Lista de permisos necesarios de acuerdo a los requerimientos previamente establecidos con base en la documentación del API (https://developers.facebook.com/docs/facebooklogin/permissions/v2.5). 

3.	Investigar y explicar qué son y para qué son los siguientes proyectos de código libre: 

• Facebook4J http://facebook4j.org/en/index.html 
• Log4J2 http://logging.apache.org/log4j/2.x/

•	Pseudocódigo/Algoritmo 
Con base en el diagrama parte de la entrega 1, traducirlo a pseudocódigo. Si es necesario mejorar el diagrama de flujo.

Resultados:
1.	La creación de una aplicación en Facebook. Documentar los pasos a seguir para crear la aplicación llamada “fbcmd4j”.

1-	Actualmente cuento con una cuenta creada ya que anteriormente un maestro lo había solicitado

2-	



 


 


 



 

 








Según FACEBOOK FOR DEVELOPERS “Cada permiso tiene su propio conjunto de requisitos y sus casos de uso recomendados. Todos estos permisos, con excepción del predeterminado public_profile, requieren que actives la opción "Acceso del cliente de OAuth" para tu aplicación, en la pestaña Inicio de sesión con Facebook de tu panel de aplicaciones. No todos los permisos requieren revisión, pero sí la mayoría. Consulta sus detalles para obtener más información sobre cómo utilizarlos en tu aplicación. Recuerda que el uso de estos permisos está sujeto a nuestras políticas de la plataforma y a tu propia política de privacidad.”
DIFERENTES TIPOS DE PERMISOS:
•	ads_management
•	ads_read
•	business_management
•	email
•	instagram_basic
•	instagram_manage_comments
•	instagram_manage_insights
•	manage_pages
•	pages_manage_cta
•	pages_manage_instant_articles
•	pages_messaging
•	pages_messaging_subscriptions
•	pages_messaging_payments
•	pages_messaging_phone_number
•	pages_show_list
•	publish_actions
•	publish_pages
•	public_profile
•	read_audience_network_insights
•	read_custom_friendlists
•	read_insights
•	read_page_mailboxes
•	rsvp_event
•	user_about_me
•	user_actions:{app_namespace}
•	user_actions.books
•	user_actions.fitness
•	user_actions.music
•	user_actions.news
•	user_actions.video
•	user_birthday
•	user_education_history
•	user_events
•	user_friends
•	user_games_activity
•	user_hometown
•	user_likes
•	user_location
•	user_managed_groups
•	user_photos
•	user_posts
•	user_relationship_details
•	user_relationships
•	user_religion_politics
•	user_tagged_places
•	user_videos
•	user_website
•	user_work_history

Permisos obsoletos
•	manage_notifications
•	read_stream
•	read_mailbox
•	user_groups
•	user_status






Investigar y explicar qué son y para qué son los siguientes proyectos de código libre
Facebook4J
Facebook4J es una biblioteca Java no oficial para la API de Facebook Graph. 
Facebook4J cuenta con:
•	100% puro Java - funciona en cualquier plataforma Java versión 5 o posterior
•	Cero dependencias: No se requieren jars adicionales
•	Soporte incorporado de OAuth
Apache Log4j
Es una librería de java la cual permite que la aplicación a desarrollar muestre mensajes los cuales muestren lo que sucede en la aplicación, lo cual es conocido como “LOG”. Se menciona que tiene varias ventajas al ser usado. Algunas de ellas son: ser dinamico, configurable, etc. 
























PSEUDOCODIGO

1)	Encender la computadora
2)	Iniciar el programa
3)	Se pedirá el usuario y contraseña
4)	Si resulta correcto se procede a crear un nuevo archivo. Si es incorrecto se volverá a pedir usuario y contraseña
5)	Se procede a la creación del nuevo archivo. El cual almacenara la información
6)	Si se realizó la creación del archivo entonces se procede a preguntar al usuario que es lo que desea hacer ( a) obtener noticias, b) obtener publicaciones, c) publicar en el muro, d) publicar url)
7)	Se guardan los cambios en el archivo
8)	Se pregunta si desea realizar alguna otra opción ( 1) si, 2) no)
9)	Si resulta ser 1 se debe regresar al punto 6 del pseudocodigo, de lo contrario se cierra el programa
10)	fin





Conclusión:
 Con las investigaciones que realice me doy una idea de los procedimientos de autenticación que deberá llevar el programa así como comprender mejor la estructura de mi programa, ya que este debe contener librerías especiales.
Será un proyecto retador ya que por limitaciones de tiempo y las diversas actividades de otras materias agregara un nivel de dificultad 
