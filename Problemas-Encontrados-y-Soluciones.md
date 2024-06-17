Hasta el momento la mayoría de dificultades en el desarrollo de la aplicación se han dado por la inexperiencia con las tecnologías.

# Desarrollo de Aplicación

En el caso del desarrollo de la aplicación, los errores fueron:

* Problema: Conexión entre la API y la base de datos.
  
  Solución: Uso de el paquete "mongoose" para facilitar la conexión y la comunicación.

* Problema: Pérdida de datos al recargar páginas que hacen request a los datos de un producto especifico.

  Solución: id del producto es guardado de manera local al momento de hacer por primera vez la query, en recargas siguientes se utiliza el valor de id almacenado para repetir la query 

# Testing

En el caso del testing, los errores fueron:
* Problema: Fallar en la identificación de los elementos a ser clickeados para automatizar el ingreso de datos.
  
  Solución: Simplificar las pruebas identificando el primer producto que encuentre, en lugar de un producto en especifico que se había diseñado para las pruebas. 

