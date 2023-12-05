En la presente página se detallan las actividades realizadas por fecha.

# Actividades previas
* 06/09: creación del proyecto de Node-React e incorporación del banner, con tema light y dark. Primer uso de componentes, props y useState.

# Semana 1
Del 8 al 14 de septiembre, a partir de la entrega del plan de proyecto.

* 11/09: asignación de las primeras historias de usuario mediante Pivotal Tracker
* 11/09: se investiga sobre la ubicación de los archivos locales de MongoDB. Se encuentra un primer inconveniente: al parecer una misma colección puede estar repartida entre varios archivos con nombres ofuscados. Se crean documentos de prueba. Se exportan colecciones vía JSON.

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/89541685/c764d3a4-3820-4fd9-a383-363b59ef9f8f)

# Semana 2
Del 15 al 21 de septiembre

* 17/09: se crea un menú básico con 3 botones para acceder a los 3 listados: usuarios, tarjetas y transacciones.
* 18/09: se investiga el uso de Router y Link para evitar la recarga de página al clickear botones. Se actualizan los mismos.
* 18/09: recepción de materiales por parte de la catedra (Raspberry, Lector Rfid, USB)
* 18/09: instalación de raspbian en USB

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/0b078222-ac30-4595-92b9-74be6fc52c54)

# Semana 3
Del 22 al 28 de septiembre, hasta la consulta previa a la entrega del primer avance.

## General
* 27/09: correcciones varias del plan de proyecto y redacción de las nuevas secciones del informe de avance

## Tablero Web
* 22/09: se agregan colores asociados a cada listado/botón
* 22/09: se investiga el uso de mongoose y express para el backend. Se realiza la separación de la parte web en backend y frontend (dos proyectos de Node). Se crean los primeros modelos, controladores y rutas (APIs) para la obtención de contadores del dashboard. Se realizan las peticiones GET desde React. Primer uso de useEffect.
* 23/09: se estructuran las colecciones (definicion de campos y tipo) de la base de datos. Se agrega también el modelo, controlador y API para cuentas.
* 24/09: se agrega el apartado "Efectivo en cajero" en HomePage, con 2 botones: edit y settings. Este último permite acceder a la pantalla para establecer los límites del cajero (a desarrollar).
* 24/09: se agrega vista de "Agregar tarjeta" y se le da funcionalidad completa. Se importa la librería Axios para facilitar los requests (POST y PATCH). Se analiza las diferencias entre window.location.replace() y navigate(). Se crea el listado de tarjetas, con opciones de baneo y desbaneo también funcionales. Se agrega pantalla simple para insertar usuario y se agrega linkeo de las tarjetas a los clientes.
* 28/09: configuración del broker MQTT en Windows 10, suscripción en backend y pruebas del tema "cajero/efectivo" con React.
* 28/09: clase en facultad, se consulta por actualización del valor "cajero/efectivo" en frontend (ya que en backend con MQTT es "tiempo real"), y se resuelve que una posibilidad es emplear un WebSocket para evitar consultar con GET requests cada cierto período.

## ATM Raspberry
* 24/09: se averiguan las posibilidades de salida HDMI debido a que no será posible usar un monitor de la facultad para visualizar la interfaz simple del cajero. Además de la opción del proyector, también se puede usar un conversor HDMI-USB (obligatorio), y usar una notebook como pantalla.
* 28/09: se bootea desde USB otorgado por cátedra, se conecta a HDMI para visualizar la consola.
* 28/09: se logra realizar una lectura exitosa con el RFID Rc522 sobre una tarjeta de prueba (adjuntar video...)

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/30108808-9edd-4317-8ffb-efe8b23278a6)

# Semana 4
Del 29 de septiembre al 5 de octubre.

## Tablero Web
* 29/09: reemplazo de todas las solicitudes GET (fetch) por Axios.get(url) para simplificación de código.
* 01/10: implementación y prueba del WebSocket para comunicación del tema "cajero/efectivo" en tiempo real entre backend-frontend.
* 03/10: se agregan "PageHeaders" que indican sección actual y permiten volver atrás en los formularios.
* 03/10: control de cantidad y tipo de caracteres en formularios
* 03/10: se diseña y agrega componente de tarjeta de crédito realista para dicho formulario.
* 03/10: corrección de bugs varios por estilos css
* 04/10: creación de tabla para listado de tarjetas con botones para borrado, baneo y desbloqueo.
* 04/10: creación de tabla para listado de usuarios con botón de borrado. Se investiga e implementa el uso de la función aggregate().lookup() de Mongoose como equivalente del JOIN de SQL. También se realiza chequeo de existencia de tarjetas a nombre del cliente al momento de borrar.
* 04/10: se agrega animación de "loading" que dura al menos 200 ms durante la carga de los listados de usuarios y tarjetas.

## ATM Raspberry
* 05/10: se crean los programas Python para lectura y escritura de datos en tarjeta mediante RFID.

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/63e1c8ac-0719-41bd-86e4-13d271351c17)

# Semana 5 y 6
Del 6 al 19 de octubre, posterior a la entrega del primer avance. Se presentan dificultades para comunicar la Raspberry y la PC vía MQTT.

* 08/10: se agrega panel de transacciones, con fecha, origen y destinatario. Cuenta con opción de borrado.
* 08/10: se agrega el mensaje "Sin datos" para los 3 paneles en caso de no haber datos en la tabla a mostrar. 
* 18/10: se diseñó e implementó la interfaz que permite establecer los limites de retiro de dinero.
* 19/10: consulta en facultad por problemas MQTT. Se investigaron las posibles causas. Se encontró que se debía a las reglas del Firewall de Windows, y que además se debía editar el archivo de configuración "mosquitto.conf" del broker, instalado en la PC.
* 19/10: se logró realizar una publicación MQTT desde la Raspberry (vía mosquitto_pub) que fue recibida en Windows.  

# Semana 7
Del 20 al 26 de octubre.

## ATM Raspberry 
* 20/10: se crea el programa de Python "CajeroMain" para realizar la lectura de tarjeta y mostrar las opciones disponibles. Se permite la inserción y retiro de efectivo. Se agregan los controles según el efectivo presente en el cajero y se realizan publicaciones MQTT vía librería Paho-MQTT.
* 20/10: se suscribe a los tópicos de límites de extracción y se actualizan las variables globales asociadas. Se agregan también los controles correspondientes al momento de retirar efectivo.
* 21/10: se agrego autenticación para que a la hora de acercar la tarjeta al lector verifique si la misma se encuentra registrada en el sistema.
* 21/10: se agrego autenticación de PIN para poder acceder al menú del cajero. 
* 21/10: se utiliza un total de 4 estados MEF para reducir la cantidad de variables globales
* 21/10: se publica el estado del cajero al iniciar "CajeroMain.py" y al terminar de manera voluntaria vía Ctrl+C.
* 22/10: se crea la clase LimitesConfig encargada de persistir los límites de extracción en un archivo txt de la Raspberry.
* 23/10: se implementa la opción de consulta de saldo y se completan los depósitos y retiros de dinero.
* 24/10: se crea la clase MEF para simplificar el programa principal mediante MEF_Start y MEF_Update (a testear)

## Tablero Web
* 20/10: se agrega el POST para límites de cajeros, y las dos publicaciones correspondientes de MQTT.
* 21/10: se agregaron funciones al controlador (backend) para obtener o reemplazar el monto de una cuenta. 
* 21/10: se muestra el texto "Desconectado" o el efectivo en HomePage, según estado del cajero vía MQTT y socket.
* 23/10: al registrar una tarjeta, ahora también se crea una cuenta asociada para seguir el saldo en la misma.
* 23/10: al eliminar una tarjeta, de momento también se elimina la cuenta que se creó para evitar duplicados.

## Tópicos MQTT
Se decidió usar el prefijo "cajero/" en todos los casos.

* 20/10: "limite_min" y "limite_max", publicados por el backend al completar el formulario de Settings.
* 21/10: "pin_request", publicado por la Raspberry, pasando como mensaje el ID de la tarjeta leída por RFID
* 21/10: "pin_response", publicado por backend, pasando como mensaje "-1" o el PIN correspondiente a la tarjeta solicitada.
* 21/10: "status", publicado por Raspberry, pasando como mensaje "1" al arrancar CajeroMain.py y "0" al desconectarse.
* 23/10: "monto_request", publicado por Raspberry, pasa el ID de la tarjeta.
* 23/10: "monto_response", publicado por backend, pasa el saldo en la cuenta asociada, o el mensaje "-1" en caso de error.
* 23/10: "ingreso_request", publicado por Raspberry, pasa un string combinado del ID de tarjeta y el monto depositado.
* 23/10: "ingreso_response", publicado por backend, pasa el nuevo saldo en la cuenta asociada, o "-1" si hay error.
* 23/10: "retiro_request", publicado por Raspberry, pasa un string combinado del ID de tarjeta y el monto solicitado.
* 23/10: "retiro_response", publicado por backend, pasa el nuevo saldo en la cuenta asociada o un código de error: "-2" si el monto solicitado excede al disponible en cuenta, o "-1" si no se encontró la tarjeta o cuenta en la base de datos.

En la siguiente figura se muestra la versión inicial de CajeroMain.py, previa al agregado de autenticación vía PIN

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/6712b066-8ce4-4966-93c7-c916f8e5b21c)

# Semanas 8 y 9
Del 27 de octubre al 9 de noviembre, fecha de entrega del segundo avance.

## ATM Raspberry
* 05/11: se investiga y crea una primera interfaz gráfica (GUI en reemplazo de CLI) mediante Tkinter. De momento solo se muestra un texto en el centro de la pantalla y la fecha y hora en la parte inferior, actualizada cada segundo. Branch: GUI
* 05/11: se agregan controles de error en las operaciones de consulta, depósito y retiro de dinero.
* 06/11: correcciones del código de MEF, grabaciones para el informe de avance y comienzo de redacción
* 09/11: entrega por ideas y consulta presencial. Se plantea la existencia de interfaz gráfica (GUI) para el cajero, pero no mediante Tkinter, sino un mini-servidor web realizado en Django. La posibilidad de realizar transacciones pasa a objetivo secundario, y la encriptación de datos como posibles mejoras para una futura continuación.

Tkinter en Windows vs Linux (no funcional en Raspbian Lite):

# Semanas 10 y 11
Del 10 al 23 de noviembre. En dicha última fecha, se mostró el funcionamiento de la App Flask en clase de consulta, dando el visto bueno para comenzar la redacción del informe.

## RPI Flask
* 14/11: se crea una aplicación sencilla de Flask con las pantallas de "Esperando tarjeta" e "Ingreso PIN". Se agrega sonido al presionar las teclas del cajero (NumPad, Enter y Backspace)
* 16/11: se agrega chequeo de PIN y pantalla de Menú con opción funcional de "Terminar".
* 18/11: se agrega la MEF y sus estados, en base a lo desarrollado previamente para la versión por consola (CLI). Se añade la fecha y hora al Menú y la pantalla de consulta de saldo. También se agrega una pantalla intermedia "PIN Ack", mientras se recibe el PIN del backend, y una pantalla de error.
* 20/11: se implementan los depósitos y retiros de dinero, y se agregan los límites de cajero desarrollados para CLI.
* 20/11: se publica estado al iniciar y detener el servidor. Se permite elegir opción del menú con el NumPad o los botones mostrados por HTML.
* 20/11: se agrega opción "Realizar transferencia", que permite ingresar CBU y muestra el nombre de la persona asociada.
* 21/11: se crea la clase Suscriptor para separar los callbacks de MQTT de las vistas y APIs de Flask.
* 22/11: se termina la implementación primaria de transferencias, pidiendo CBU y monto a transferir, y cambiando dichos valores en las cuentas.
* 23/11: se corrige estado Error, reasignando los mensajes luego de realizar cambio de estado.

## PC Admin
* 18/11: se añade CBU automático al momento de crear una tarjeta/cuenta.
* 20/11: se implementa instancia Axios para simplificar URLs en el index.js del backend.

## Tópicos MQTT
* 20/11: "cbu_request" publicado por Raspberry, pasando el CBU ingresado en Flask.
* 20/11: "cbu_response" publicado por PC, pasando el nombre de la cuenta asociada al CBU.
* 22/11: "transfer_request" publicado por Raspberry, pasando tarjeta origen, CBU destino y monto a transferir.
* 22/11: "transfer_response" publicado por PC, pasando el nuevo saldo en la cuenta origen.

# Semana 12
Del 24 al 30 de noviembre. Se prevee tener una versión semi-finalizada del informe para la clase de consulta.

## Optimizaciones
* 24/11: se diferencian los errores de tarjeta bloqueada y tarjeta no registrada al momento de autenticación.
* 24/11: se adelanta control de CBU origen y destino distintos a la consulta CBU Info Request
* 24/11: se reduce el número de consultas a MongoDB por operación guardando el cardID en RPI
* 25/11: se combinan los tópicos "cajero/limite_min" y "cajero/limite_max" en "cajero/limites"
* 26/11: se persiste el efectivo en cajero en txt, similar a los limites del cajero
* 29/11: denominación getAll para obtener todos los documentos en controladores.

## Frontend
* 26/11: se agrega página para ver el listado de cuentas (CBU, alta, cliente y saldo)
* 29/11: se agrega sonido de error leve para estado Error en Flask.

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/48c7d1f7-2295-4757-9cf7-e56c5a7025ee)

# Semana final
Hasta la entrega del informe completo.

* 4/12: restricción de número de tarjeta irrepetible al registrar.
* 4/12: "res" en then de peticiones POST para esperar por respuesta.
* 4/12: editor de efectivo funcional para HomePage usando Modal.
* 4/12: tópico "cajero/efectivo" es publicado también por backend.