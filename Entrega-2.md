En esta parte del proyecto, el objetivo era implementar un sistema CI/CD para la aplicación construida en la entrega 1. Para esto, íbamos a incluir dos nuevos requisitos funcionales y abordar cualquier problema pendiente de la primera presentación. Las dos nuevas funcionalidades que decidimos agregar fueron:

1. **Yo como cliente quiero poder seleccionar categorías para encontrar productos de interés.**
   - **Criterios de aceptación**: Dado que el cliente ingresa a la plataforma, cuando seleccione la “barra de búsqueda“, entonces se le permite ingresar categorías preferidas, y los productos que cumplen las categorías van a ser mostrados.

2. **Yo como cliente quiero poder hacer una lista con productos deseados para volver a productos que el cliente le gusta en este momento, en el futuro.**
   - **Criterios de aceptación**: Dado que el cliente ingresa a la plataforma, cuando seleccione la “barra de búsqueda“, entonces se le permite agregar un producto a una lista de deseados, y encontrar este producto mostrado en la lista en un momento más tarde.

## Procedimientos:
Comenzamos instalando Jenkins en la nube e integrando Jenkins con Slack y GitHub. Después, creamos una canalización CI/CD en Jenkins para automatizar tareas basadas en cambios en el repositorio.

## Descripción de la herramienta:
### Jenkins:
Jenkins es un servidor de automatización de código abierto que proporciona cientos de complementos para respaldar la creación, implementación y automatización de cualquier proyecto. En este proyecto, utilizamos Jenkins para implementar un sistema CI/CD que permita integrar cambios de código de manera continua y desplegar actualizaciones automáticamente. Instalamos Jenkins en la nube y lo configuramos para que ejecute trabajos automáticamente cada vez que se realicen cambios en el repositorio de código fuente, asegurando así un flujo de trabajo eficiente y automatizado.

### Ngrok:
Ngrok es una herramienta que proporciona acceso como servicio de API First, agregando conectividad, observabilidad y seguridad a aplicaciones en una sola línea. Ofrece acceso instantáneo a sus aplicaciones en cualquier nube, red privada o dispositivo con autenticación, equilibrio de carga y otros controles críticos. En este proyecto, utilizamos Ngrok para permitir que Jenkins, se comunique con otros servicios externos como GitHub y Slack, facilitando la integración y el flujo de trabajo continuo.

## Descripción del trabajo realizado:

## Detalles del proyecto:

## Dependencias entre la herramienta y la aplicación:

## Problemas encontrados y soluciones:

Al integrar Jenkins con **Github**, el problema que se tuvo al inicio fue que al configurar webhooks en GitHub no se estaba colocando la dirección correcta para conectarlo con el trabajo en Jenkins, sin embargo luego de que se identificó que el error era por eso se pudo resolver fácilmente. 

Por otro lado, al integrar con **Slack**, el problema que hubo fue que inicialmente se habia agregado Jenkins como aplicación directamente, y no funcionó. Sin embargo, leyendo la documentación pudimos notar que había que crear una nueva App en Slack y agregarla al workplace.
