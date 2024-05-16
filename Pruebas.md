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
### Caso de prueba 1: Permitir a un administrador añadir un producto del inventario
- **Descripción:** Verificar que un administrador pueda agregar un nuevo producto al inventario correctamente.
- **Requerimiento:** 
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el botón "Crear Producto".
  3. Completar el formulario con los detalles del producto (nombre, talla, descripción, color, categoría, tipo, precio y stock).
  4. Enviar el formulario.
- **Resultado esperado:** Se debe mostrar un mensaje de éxito indicando que el producto fue creado exitosamente y recargar los productos con el último agregado siendo mostrado.
- **Salida esperada:** "Producto creado exitosamente".

### Caso de prueba 2: Permitir a un administrador editar un producto del inventario
- **Descripción:** Verificar que un administrador pueda editar un producto del inventario correctamente.
- **Requerimiento:** 
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el enlace de "Editar" de algún producto de la lista.
  3. Modificar los detalles del producto (nombre, talla, descripción, color, categoría, tipo, precio y stock).
  4. Guardar los cambios.
- **Resultado esperado:** Se debe mostrar un mensaje de éxito indicando que el producto fue editado exitosamente y luego recargar la página.
- **Salida esperada:** "Producto editado exitosamente".

### Caso de prueba 3: Permitir a un administrador borrar un producto del inventario
- **Descripción:** Verificar que un administrador pueda eliminar un producto del inventario correctamente.
- **Requerimiento:** 
- **Pasos a seguir:**
  1. Ingresar a la página de listado de productos.
  2. Hacer clic en el botón de "Eliminar producto" de algún producto de la lista.
  3. ~~Confirmar la eliminación~~ (falta agregar esta lógica todavía).
- **Resultado esperado:** Se debe mostrar un mensaje de éxito indicando que el producto fue eliminado exitosamente.
- **Salida esperada:** "Producto eliminado exitosamente".

En esta oportunidad los casos de prueba que alcanzaron a ser probados fueron los siguientes: 

**Caso de prueba 8: Agregar un nuevo producto** 

- Descripción: Verifica que el sistema permita a los administradores agregar un nuevo producto al catálogo, independientemente de las características específicas del producto.
- Requerimiento: RF4 
- Precondición:  ~~El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos~~.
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
- Precondición:  El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos 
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
- Entradas: 
  - Selección del producto a eliminar (debe existir en el catálogo) 
- Salidas: “Producto eliminado correctamente”
- Resultados  esperados:  El  producto  se  elimina  correctamente  de  la  base  de  datos  de inventario y del catálogo de productos en línea.



# Reporte de resultados