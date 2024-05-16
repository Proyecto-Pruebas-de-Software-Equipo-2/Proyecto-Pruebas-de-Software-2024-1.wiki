# Estrategia de Pruebas utilizadas
*  **Validación de la API con Postman:** Al inicio del proyecto, realizamos pruebas exhaustivas de la API utilizando Postman. Esto garantizó que nuestros puntos finales de API estuvieran funcionando según lo esperado y estableció una base sólida para las pruebas end-to-end posteriores.
* **Pruebas End-to-End con Cypress:** Utilizamos Cypress para realizar pruebas end-to-end, simulando el flujo completo del administrador de la tienda a través de nuestra aplicación, verificando así la funcionalidad.
# Procedimiento de Ejecución de Pruebas
#### Pruebas de API con Postman
1. Configuración del Entorno: Antes de ejecutar las pruebas de la API con Postman, levantar el servidor de la API correctamente.
2. Importación de la Colección de Pruebas: Importar la colección de pruebas de Postman que contiene los escenarios de prueba diseñados previamente para la API.
3. Ejecución de las Pruebas: Ejecutar la colección de pruebas en Postman, asegurándote de que esté apuntando al entorno correcto y utilizando los datos de prueba necesarios.
4. Análisis de los Resultados: Revisar los resultados de las pruebas en Postman para identificar cualquier fallo o comportamiento inesperado en los puntos finales de la API.
5. Registro de Problemas: Si se encontraron problemas durante la ejecución de las pruebas, registrar los detalles en el sistema de seguimiento de problemas para su posterior investigación y resolución.

#### Pruebas End-to-End con Cypress: 
1. Creación de las pruebas: Diseñar las pruebas en cypress y dejarlas en el directorio cypress/e2e/
2. Configuración del Entorno: Servidor de debe estar levantado y funcionando en el puerto 3000.
3. Ejecución de las Pruebas: Para ejecutar las pruebas se usó el comando npm run cy:open para abrir el runner de Cypress. Seleccionar las pruebas que se deseen ejecutar y observar cómo Cypress automatiza las acciones del administrador en la aplicación web, verificando su funcionamiento correcto.
4. Análisis de los Resultados: Revisar los resultados de las pruebas en Cypress para identificar cualquier problema de funcionalidad o comportamiento inesperado en la aplicación web.
5. Registro de Problemas: Registrar las pruebas que salieron mal para su posterior investigación y resolución.

Es importante destacar que cuando una prueba falla en Cypress y se realizan modificaciones en el código relevante, Cypress automáticamente vuelve a ejecutar la prueba actualizada. Esto significa que podemos verificar fácilmente si las correcciones implementadas han solucionado el problema al observar si la prueba pasa exitosamente en la siguiente ejecución

# Casos de prueba

En esta oportunidad los casos de prueba que alcanzaron a ser probados fueron los siguientes: 

**Caso de prueba 8: Agregar un nuevo producto** 

- Descripción: Verifica que el sistema permita a los administradores agregar un nuevo producto al catálogo, independientemente de las características específicas del producto.
- Requerimiento: RF4 
- Precondición:  ~~El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos~~.
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el botón "Crear Producto".
  3. Completar el formulario con los detalles del producto (nombre, talla, descripción, color, categoría, tipo, precio y stock).
  4. Enviar el formulario.
- Entradas: 
  - Nombre del producto: (debe ser un nombre válido y descriptivo del producto)
  - Descripción del producto: (debe ser una descripción clara y completa del producto)
  - Categoría  del  producto:  (debe  seleccionarse  una  categoría  válida  del  catálogo  de categorías) 
  - Tipo:  (debe  indicar si es femenino o masculino, de niño, etc.) 
  - Precio del producto: (debe ser un valor numérico positivo)
  - ~~Imágenes del producto: (debe ingresarse al menos una imagen en alta resolución)~~
  - Talla del producto 
  - Cantidad en inventario: (debe ser un valor numérico positivo)
- Salidas: “Producto agregado exitosamente” 
- Resultado esperado:  El nuevo producto debe aparecer en el catálogo de productos en línea con la información ingresada. 

**Caso de prueba 9: Editar un producto existente** 

- Descripción: Verifica que el sistema permita a los administradores editar la información de un producto existente en el catálogo, independientemente de las modificaciones que se realicen.
- Requerimiento: RF4 
- Precondición:  ~~El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos~~
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el enlace de "Editar" de algún producto de la lista.
  3. Modificar los detalles del producto (nombre, talla, descripción, color, categoría, tipo, precio y stock).
  4. Guardar los cambios.
- Entradas: 
  - Nombre del producto: (se puede modificar el nombre del producto)
  - Descripción del producto: (se puede modificar la descripción del producto)
  - Categoría del producto: (se puede modificar la categoría del producto)
  - Tipo del producto: (se puede modificar)
  - Precio del producto: (se puede modificar el precio del producto)
  - ~~Imágenes  del  producto:  (se  pueden  agregar,  eliminar  o  reemplazar  imágenes  del producto)~~
  - Cantidad en inventario: (se puede modificar la cantidad en inventario del producto)
- Salidas: “Producto actualizado exitosamente”
- Resultados esperados: La información del producto se actualiza correctamente en la base de datos  de  inventario  y  el  catálogo  de  productos  en  línea  se  actualiza  con  la  información modificada. 

**Caso de prueba 10: Eliminar un producto** 

- Descripción:  Verifica que el sistema permita a los administradores eliminar un producto del catálogo, independientemente del producto que se elimine.
- Requerimiento: RF4 
- Precondición:  ~~El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos.~~
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el botón de "Eliminar producto" de algún producto de la lista.
  3. ~~Confirmar la eliminación~~ (falta agregar esta lógica todavía).
- Entradas: 
  - Selección del producto a eliminar (debe existir en el catálogo) 
- Salidas: “Producto eliminado correctamente”
- Resultados  esperados:  El  producto  se  elimina  correctamente  de  la  base  de  datos  de inventario y del catálogo de productos en línea.

# Reporte de resultados
En la primera prueba, solo pasó el primer test ya que en los otros 2 no aparecía correctamente un mensaje diciendole al administrador que la ejecución había sido exitosa
![Primera prueba](https://private-user-images.githubusercontent.com/102435962/331412110-9783f4bc-25e4-4a5d-8e63-754f6864583c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTU5MDIyMjYsIm5iZiI6MTcxNTkwMTkyNiwicGF0aCI6Ii8xMDI0MzU5NjIvMzMxNDEyMTEwLTk3ODNmNGJjLTI1ZTQtNGE1ZC04ZTYzLTc1NGY2ODY0NTgzYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUxNlQyMzI1MjZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01NjY3MGY2ZWU0MzA2MTUwMjRmNGRjNTUyMDI5ZmM3MzE2ZmY2MGNmMDllZTE4MzVlNjcyNTQwMDkxNWRiOTViJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.IIZHINQA2hN4iUKS-t45QxktQHzFnKUKN-Lk5zTnTRE)
Luego, en la segunda prueba, se corrigió esto y se obtuvo que las 3 pruebas fueron exitosas
![Segunda prueba](https://private-user-images.githubusercontent.com/102435962/331412019-d59208a0-443e-4e71-abe3-22a4822b03b1.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTU5MDI0NDYsIm5iZiI6MTcxNTkwMjE0NiwicGF0aCI6Ii8xMDI0MzU5NjIvMzMxNDEyMDE5LWQ1OTIwOGEwLTQ0M2UtNGU3MS1hYmUzLTIyYTQ4MjJiMDNiMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUxNlQyMzI5MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xYmFjOWE3ZmYxNmY0ZjE2ZDc3NzI0NjhmNWIwZTFiNzQ5MjhjYTc3ZGE3OGY4ZGI4ZGM5MzA5MGFkMTJhNmNhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.nMv27atskXRPGg0FJIHSV1Nog8qMVbOC3n7h4ISZIF4)