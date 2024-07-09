## Alcances de la solución implementada

### Uso de Selenium

Selenium se utiliza para la automatización de las pruebas, que permite simular las interacciones que tendría un usuario real de la aplicación web sobre distintos navegadores, otorgando la capacidad de probar la compatibilidad en distintos entornos.

## Descripción del trabajo realizado

El proyecto posee las capacidades de CRUD en los productos, permitiendo le creación, lectura, actualización y eliminación de un producto, esto mediante una API que permite la conexión y comunicación con la base de datos en MongoDB, teniendo un Front-End funcional que permite el uso simplificado de la API, no se implementa todavía las funcionalidades para el manejo de las imágenes de los productos ni la separacion de usuarios en cliente y administradores. 

Por otro lado, utilizamos Jenkins para implementar un sistema CI/CD que permita integrar cambios de código de manera continua y desplegar actualizaciones automáticamente. Instalamos Jenkins en la nube y lo configuramos para que ejecute trabajos automáticamente cada vez que se realicen cambios en el repositorio de código fuente, asegurando así un flujo de trabajo eficiente y automatizado. Por último agregamos pruebas con Selenium.

### Problemas y soluciones encontrados

* Problema: Colisiones de Selenium con Cypress en la integración con Jenkins

  Solución: Revisión de documentación y corrección de errores en archivo Jenkinsfile

* Problema: No se entendía porque utilizar Selenium si ya se utilizaba Cypress para pruebas automatizadas

  Solución: Lectura de documentación para comprender que Selenium permite realizar las pruebas automatizadas en distintos navegadores.

* Problema: No se logró encontrar el problema que quedó pendiente de las pruebas de Cypress, el selector no encuentra el elemento
