En la presente página se detallan las actividades realizadas por fecha.

# General
* 11/09: asignación de las primeras historias de usuario mediante Pivotal Tracker

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/89541685/c764d3a4-3820-4fd9-a383-363b59ef9f8f)

* 27/09: correcciones varias del plan de proyecto y redacción de las nuevas secciones del informe de avance

# Tablero Web
* 06/09: creación del proyecto de Node-React e incorporación del banner, con tema light y dark. Primer uso de componentes, props y useState.
* 11/09: se investiga sobre la ubicación de los archivos locales de MongoDB. Se crean documentos de prueba. Se exportan colecciones vía JSON.
* 17/09: se crea un menú básico con 3 botones para acceder a los 3 listados: usuarios, tarjetas y transacciones.
* 18/09: se investiga el uso de Router y Link para evitar la recarga de página al clickear botones. Se actualizan los mismos.
* 22/09: se agregan colores asociados a cada listado/botón
* 22/09: se investiga el uso de mongoose y express para el backend. Se realiza la separación de la parte web en backend y frontend (dos proyectos de Node). Se crean los primeros modelos, controladores y rutas (APIs) para la obtención de contadores del dashboard. Se realizan las peticiones GET desde React. Primer uso de useEffect.
* 23/09: se estructuran las colecciones (definicion de campos y tipo) de la base de datos. Se agrega también el modelo, controlador y API para cuentas.
* 24/09: se agrega el apartado "Efectivo en cajero" en HomePage, con 2 botones: edit y settings. Este último permite acceder a la pantalla para establecer los límites del cajero (a desarrollar).
* 24/09: se agrega vista de "Agregar tarjeta" y se le da funcionalidad completa. Se importa la librería Axios para facilitar los requests (POST y PATCH). Se analiza las diferencias entre window.location.replace() y navigate(). Se crea el listado de tarjetas, con opciones de baneo y desbaneo también funcionales. Se agrega pantalla simple para insertar usuario y se agrega linkeo de las tarjetas a los clientes.
* 28/09: configuración del broker MQTT en Windows 10, suscripción en backend y pruebas del tema "cajero/efectivo" con React.
* 28/09: clase en facultad, se consulta por actualización del valor "cajero/efectivo" en frontend (ya que en backend con MQTT es "tiempo real"), y se resuelve que una posibilidad es emplear un WebSocket para evitar consultar con GET requests cada cierto período.
* 29/09: reemplazo de todas las solicitudes GET (fetch) por Axios.get(url) para simplificación de código.

![image](https://github.com/tpII/2023-G3-ATM-RPIWeb/assets/66924320/30108808-9edd-4317-8ffb-efe8b23278a6)

# ATM Raspberry
* 18/09: recepción de materiales por parte de la catedra (Raspberry, Lector Rfid, USB)
* 18/09: instalación de raspbian en USB
* 24/09: se averiguan las posibilidades de salida HDMI debido a que no será posible usar un monitor de la facultad para visualizar la interfaz simple del cajero. Además de la opción del proyector, también se puede usar un conversor HDMI-USB (obligatorio), y usar una notebook como pantalla.
* 28/09: se bootea desde USB otorgado por cátedra, se conecta a HDMI para visualizar la consola. También se logra realizar una lectura exitosa con el RFID Rc522 sobre una tarjeta de prueba.

// hay video...