**REQUERIMIENTOS DE NEGOCIO** 

- **Background:** Tienda en línea "Fashion Trend" se especializa en la venta de ropa y accesorios de moda, pero enfrenta dificultades para que los clientes encuentren productos específicos y obtengan información detallada sobre ellos. Esto genera frustración o perdida de interés en los clientes al no encontrar lo que quieren, y por consecuencia la satisfacción del cliente disminuye y las ventas también. Por otro lado, la gestión manual del inventario y los detalles del producto es lenta y propensa a errores. 

- **¿Por qué es difícil encontrar los productos y obtener detalles sobre estos?** 
  - La falta de una estructura de búsqueda efectiva dentro del sistema en línea, como filtros de búsqueda avanzada o categorías claras, puede dificultar que los clientes encuentren lo que están buscando
  - Descripciones de productos poco claras o incompletas.
- **¿Por qué es difícil la gestión manual del inventario?**
  - Se requiere mucho tiempo, y al ser manual es más fácil el error de ingreso, lo que  puede  generar  descoordinación  el  momento  de  indicar  cuantos productos quedan en stock
- **Oportunidad de negocio:** Desarrollar un sistema de gestión de inventario y catálogo en línea para mejorar la experiencia del cliente y agilizar los procesos internos de la tienda. 
- **Objetivo y criterios de éxito:**  El objetivo es crear una experiencia de compra  memorable al proporcionar a los clientes información detallada y actualizada sobre los productos de moda. Los criterios de éxito se pueden basar en el incremento en la satisfacción del cliente, aumento en las ventas, reducción en los errores de inventario, eficiencia operativa mejorada.
- **Necesidades del cliente y mercado:** En el mercado de la moda, donde se siguen muchas tendencias, es necesario que sea fácil encontrar productos específicos de manera fácil, para que el cliente de la tienda pueda realizar una compra personalizada.** 
- **Riesgos de negocio:** Falta de adopción por parte de los clientes, problemas de seguridad de datos, dificultades en la implementación técnica, competencia en el mercado de la moda en línea.  

**REQUERIMIENTOS** 

Se establecen las siguientes prioridades para implementar:

1. **PA:** prioridad alta
1. **PM:** prioridad media
1. **PB:** prioridad baja

**Requerimientos funcionales**

- RF1.1: Los clientes deberán tener la capacidad de interactuar con un menú  de navegación detallado  en  la  plataforma  de  la  tienda,  en  donde  puedan  **buscar  productos** ya  sea  por categoría,  tipo,  tamaño  y/o  color,  incluyendo  en  los  resultados  de  la  búsqueda  solo  los productos disponibles (PA).
- RF1.2: Los clientes deben poder ver los **detalles del producto**, incluyendo  imágenes de alta calidad, descripción del producto, y precios (PA). 
- RF2: Los administradores deben poder acceder a un **inventario** de la tienda  que indique  en tiempo real  cuantas cantidades hay de cada producto, además de tener la opción de editar esta cantidad cuando sea correspondiente (PA). 
- RF3: Los clientes podrán registrarse en la plataforma creando **cuentas personales**, las cuales les permitirán guardar elementos en su lista de deseos y acceder de manera segura al proceso de compra con un inicio de sesión protegido (PA). 
- RF4: El sistema deberá permitir que los administradores puedan  **agregar, editar y eliminar productos**, así como gestionar el inventario (PA).  
- RF5: Los clientes deben tener la capacidad de **gestionar su compra**, permitiéndoles agregar y eliminar productos del carrito de compras. Además, podrán revisar su selección antes de finalizar la transacción y completar el proceso de compra sin dificultades (PM). 
- RF6: El sistema debe generar informes para permitir a la administración tener información sobre datos y tendencias del mercado. Los informes deberán abarcar una variedad de datos y métricas relevantes, como (PA): 
- Ventas  e  Ingresos:  Información  detallada  sobre  las  ventas  realizadas,  ingresos generados y tendencias de ventas a lo largo del tiempo.
- Inventario: Estado actual del inventario, incluyendo niveles de existencias, productos más vendidos y rotación de inventario.
- Comportamiento del Cliente: Datos sobre el comportamiento de los clientes, como preferencias de productos, frecuencia de compra y segmentación de clientes.

**Requerimientos no funcionales**

- RNF1: El sistema deberá incorporar una  **interfaz de administración intuitiva**, completa y correcta, diseñada para permitir al personal de la tienda gestionar y mantener actualizado el estado de los productos. Esta funcionalidad es esencial para garantizar la eficacia operativa interna, proporcionando una herramienta que se pueda usar  sin necesidad de habilidades técnicas avanzadas (PM). 
- RNF2: El sistema debe ser seguro y proteger la información confidencial de los clientes, como datos  de  pago  que  deberán  ser  controlados  directamente  por  las  herramientas  que administran  los  módulos  de  pago,  la  información  de  usuarios  del  sistema  debe  quedar encriptada en base de datos, además solución debe sopor el estándar OWASP Top 10 (PM). 

**Supuestos complementarios**

- RF7:  La  plataforma  deberá  realizar  cálculos  automáticos  precisos  del  costo  total  de  los productos seleccionados por el cliente durante el proceso de pedido. El monto total calculado debe ser claramente presentado al cliente, garantizando así una comprensión completa del costo asociado con la orden antes de la confirmación final (PB).** 
- RF8: La plataforma debe proporcionar a los clientes la capacidad de ingresar información adicional  crucial  para  el  proceso  de  entrega  de  pedidos,  como  direcciones  de  entrega específicas, notas especiales (PB). 
- RF9: Los clientes deben poder ver la lista de productos seleccionados, con sus opciones  de tallas, colores, etc, total a pagar, medio de pago, la dirección de envío y las notas, antes de confirmar (PB). 
- RF10: Los clientes deben poder realizar el pago de su pedido a través de diferentes métodos, como tarjeta de crédito, WebPay y opción de pago por transferencia bancaria (PB). 
- RF11: El sistema debe enviar una confirmación de pedido al cliente vía correo electrónico, incluyendo detalles del pedido (PB). 
- RF12: El sistema debe mostrar el estado de los pedidos, que son: recibido, en preparación, listo para entrega, en viaje, entregado (PB). 

**CASOS DE USO** 

1. Actualizar cantidad de producto en inventario

|**Nombre** |Actualizar datos de producto  |**RF4** |
| - | - | - |
|**Resumen** |Usuario  quiere  modificar  algún  atributo,  ya  sea  descripción,  categoría, cantidad, etc. de un producto. ||
|**Actores** |Administradores** ||
|**Precondiciones** |Usuario ya inició sesión correctamente con sus credenciales.**  ||
|**Flujos** |<p>**Principal** </p><p>1. El  sistema  muestra  vista  de inventario. </p><p>2. Administrador busca producto y lo selecciona </p><p>3. El  sistema  muestra  las  opciones de  para agregar, editar o eliminar productos.  </p><p>4. El  administrador  realiza  las acciones  necesarias  en  el inventario según sea necesario.</p>||
|**Prioridad** |Alta ||
|**Frecuencia de uso** |Muy alta ||
|**Post condiciones** |Inventario y atributos del producto se actualizan según lo modificado||

2. Buscar productos por criterios específicos

|**Nombre** |Buscar productos por criterios específicos|**RF1.1** |
| - | - | - |
|**Resumen** |Cliente  quiere  buscar  productos  según  filtros  como  categoría,  nombre, tallas, etc.**  ||
|**Actores** |Clientes** ||
|**Precondiciones** |El sistema de gestión de inventario y catálogo en línea  está  operativo.  El cliente tiene acceso a la interfaz de búsqueda.||
|**Flujo** |<p>**Principal**  </p><p>1. El cliente ingresa los criterios de búsqueda  en  la  interfaz  de búsqueda.  </p><p>2. El  sistema  realiza  una  búsqueda en la base de datos de productos</p><p>3. Muestra  los  resultados  que coinciden.** </p>|<p>**Alternativo** </p><p>3\.1  Si  no  coincide  ningún   producto,  se  le  muestra  al cliente que no hay búsquedas que coincidan </p>|
|**Prioridad** |Alta ||
|**Frecuencia de uso** |Muy alta ||
|**Post condiciones** |Cliente visualiza los productos de la búsqueda||

3. Ver detalles del producto 



|**Nombre** |Ver detalles del producto |**RF1.2** |
| - | - | - |
|**Resumen** |Cliente quiere ver detalles completos de un artículo** ||
|**Actores** |Clientes** ||
|**Precondiciones** |El sistema de gestión de inventario y catálogo en línea  está  operativo.  El cliente tiene acceso a la interfaz de búsqueda y ha seleccionado un producto||
|**Flujo** |<p>**Principal** </p><p>1. Cliente selecciona un producto.</p><p>2. El sistema muestra la descripción, imágenes,  precio  y  opción  para comprar </p>||
|**Prioridad** |Alta ||
|**Frecuencia de uso** |Alta ||
|**Post condiciones** |Cliente  visualiza  los  detalles  completos del  producto  seleccionado,  incluyendo imágenes, descripción y precio. ||
4. Realizar compra 



|**Nombre** |Realizar compra |**RF5** |
| - | - | - |
|**Resumen** |Comprende  el  proceso  de  compra,  permitiendo  a  los  clientes  agregar elementos al carrito, revisar su selección y completar la transacción ||
|**Actores** |Clientes** ||
|**Precondiciones** |El sistema de gestión de inventario y catálogo en línea  está  operativo.  El cliente tiene acceso y ha iniciado sesión.** ||
|**Flujo** |<p>**Principal** </p><p>1. Cliente  selecciona  producto(s)  y lo(s) agrega al carrito de compras. </p><p>2. El sistema  actualiza y muestra el contenido del carrito. </p><p>3. Cliente  revisa  la  selección  y procede al pago </p><p>4. Cliente  ingresa  datos correspondientes para el pago</p><p>5. El sistema procesa la transacción y completa la compra. </p>|<p>**Alternativo** </p><p>Si  ocurre  un  error  durante  el proceso de pago: </p><p>5\.1.  El  sistema  muestra mensaje de error   </p><p>6\.1. Sistema ofrece corregir la    información  o  elegir  otro método de pago. </p><p>7\.1.  Cliente intenta de nuevo. </p>|
|**Prioridad** |Alta ||
|**Frecuencia de uso** |Muy alta ||
|**Post condiciones** |Inventario se actualiza según lo comprado, cliente recibe una confirmación del pedido.**  ||
|**Otra información** |Cliente debe tener la opción de cancelar la compra en cualquier momento.||

5. Generar informes 



|**Nombre** |Generar informes |**RF6** |
| - | - | - |
|**Resumen** |El administrador accede a la interfaz de generación de informes para obtener datos  y  tendencias  del  mercado,  facilitando  la  toma  de  decisiones estratégicas. ||
|**Actores** |Administradores ||
|**Precondiciones** |El  sistema  de  gestión  de  inventario  está  operativo.  El  administrador  ha iniciado sesión con credenciales correctas.||
|**Flujo** |<p>**Principal** </p><p>1. Administrador accede a la interfaz de generación de informes. </p><p>2. El  sistema  muestra  las  opciones de informes. </p><p>3. Administrador selecciona informe deseado. </p><p>4. Sistema genera el informe usando los  datos  disponibles  en  la  base de datos. </p><p>5. El  informe  se  muestra  al administrador  para  su visualización y análisis. </p>|**Alternativo** |
|**Prioridad** |Media ||
|**Frecuencia de uso** |Media ||
|**Post condiciones** |Se genera un informe con los datos y tendencias del mercado solicitados por el administrador.** ||

**REGLAS DE NEGOCIO** 

- **Hechos:** 
  - Los productos deben tener al menos una categoría asignada para su clasificación.
  - Cada producto debe tener una descripción y un precio definidos.
- **Restricciones:** 
  - Los  clientes  deben  iniciar  sesión  para  agregar  productos  a  su  lista  de  deseos  o completar una compra.** 
  - El stock de un producto no puede ser menor que cero.
- **Habilitadores de Acción:** 
  - La disponibilidad de un producto en el inventario habilita su compra por parte del cliente.** 
  - La sesión iniciada habilita al cliente para agregar productos a su lista de deseos o completar una compra.** 
- **Inferencias:** 
  - Si un cliente agrega un producto al carrito, pero no completa la compra dentro de un período de tiempo especificado, se considera como una acción pendiente y puede recibir recordatorios automáticos.
  - Si se compra un producto, se debe descontar del inventario automáticamente.
- **Computaciones:** 
  - El sistema puede calcular automáticamente el total de ventas diarias, semanales o mensuales para proporcionar informes sobre el rendimiento de la tienda.
  - Se  puede  calcular  la  cantidad  de  productos  vendidos  en  un  período  de  tiempo determinado para mantener un seguimiento del inventario y la demanda.
  - El costo total de un pedido se calcula sumando los precios de todos los productos seleccionados, más los impuestos y gastos de envío, si corresponde.

**CASOS DE PRUEBA** 

**Caso de Prueba 1: Búsqueda de Productos por Categoría**

- Descripción:  Verificar  que  los  clientes  puedan  buscar  productos  por  categoría  en  la plataforma. 
- Requerimiento: RF1.1 
- Precondición: El cliente está en la página de inicio de la tienda en línea.
- Entradas: Cliente selecciona una categoría específica desde el menú de navegación.
- Salidas: Lista de productos disponibles en la categoría seleccionada.
- Resultado  Esperado:  El  cliente  visualiza  solo  los  productos  disponibles  en  la  categoría seleccionada. 

**Caso de Prueba 2: Visualización de Detalles del Producto**

- Descripción: Verificar que los clientes puedan ver los detalles completos de un producto.
- Requerimiento: RF1.2 
- Precondición: El cliente selecciona un producto de la lista de resultados de búsqueda.
- Entradas: Cliente hace clic en un producto para ver detalles.
- Salidas: Imágenes, descripción y precio del producto seleccionado.
- Resultado Esperado: El cliente puede ver todos los detalles relevantes del producto.

**Caso de Prueba 3: Acceso al Inventario por Administradores**

- Descripción: Verificar que los administradores puedan acceder al inventario de la tienda.
- Requerimiento: RF2 
- Precondición: El administrador ha iniciado sesión en la interfaz de administración.
- Entradas: Administrador selecciona la opción de ver inventario.
- Salidas: Lista de productos con sus cantidades actuales.
- Resultado Esperado: El administrador puede ver el estado actual del inventario.

**Caso de Prueba 4: Registro de Clientes** 

- Descripción: Verificar que los clientes puedan registrarse en la plataforma.
- Requerimiento: RF3 
- Precondición: Cliente accede a la página de registro.
- Entradas: Datos de registro (correo, contraseña, nombre, teléfono) con información personal. 
- Salidas: “Confirmación de registro exitoso”. 
- Resultado Esperado: El cliente puede crear una cuenta y acceder de manera segura al proceso de compra. 

**Caso de Prueba 5: Agregar Producto al Carrito de Compras** 

- Descripción: Verificar que los clientes puedan agregar productos al carrito de compras.
- Requerimiento: RF5 
- Precondición: Cliente ha iniciado sesión y está viendo los detalles de un producto.
- Entradas: Cliente hace clic en "Agregar al Carrito".
- Salidas: Actualización del carrito de compras con el producto agregado.
- Resultado Esperado: El producto se agrega correctamente al carrito de compras del cliente.

**Caso de Prueba 6: Generación de Informes de Ventas** 

- Descripción: Verificar que el sistema genere informes de ventas para la administración.
- Requerimiento: RF6  
- Precondición: Administrador accede a la interfaz de generación de informes.
- Entradas: Administrador elige la opción de informe de ventas.
- Salidas: Informe detallado con datos de ventas y tendencias.
- Resultado Esperado: La administración recibe información precisa sobre las ventas realizadas y los ingresos generados. 

**Caso de Prueba 7: Funcionalidad de Pago** 

- Descripción:  Verificar  que  los  clientes  puedan  completar  el  proceso  de  pago  utilizando diferentes métodos. 
- Requerimiento: RF10 
- Precondición: Cliente ha finalizado la selección de productos en el carrito de compras.
- Entradas: Cliente elige un método de pago y proporciona los detalles necesarios.
- Salidas: “Confirmación de pago exitoso”. 
- Resultado  Esperado:  El  cliente  completa  la  transacción  de  manera  segura  utilizando  el método de pago elegido. 

**Caso de prueba 8: Agregar un nuevo producto** 

- Descripción: Verifica que el sistema permita a los administradores agregar un nuevo producto al catálogo, independientemente de las características específicas del producto.
- Requerimiento: RF4 
- Precondición:  El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos.
- Entradas: 
  - Nombre del producto: (debe ser un nombre válido y descriptivo del producto)
  - Descripción del producto: (debe ser una descripción clara y completa del producto)
  - Categoría  del  producto:  (debe  seleccionarse  una  categoría  válida  del  catálogo  de categorías) 
  - Precio del producto: (debe ser un valor numérico positivo)
  - Imágenes del producto: (debe ingresarse al menos una imagen en alta resolución)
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
  - Precio del producto: (se puede modificar el precio del producto)
  - Imágenes  del  producto:  (se  pueden  agregar,  eliminar  o  reemplazar  imágenes  del producto) 
  - Cantidad en inventario: (se puede modificar la cantidad en inventario del producto)
- Salidas: “Producto actualizado exitosamente”
- Resultados esperados: La información del producto se actualiza correctamente en la base de datos  de  inventario  y  el  catálogo  de  productos  en  línea  se  actualiza  con  la  información modificada. 

**Caso de prueba 10: Eliminar un producto** 

- Descripción:  Verifica que el sistema permita a los administradores eliminar un producto del catálogo, independientemente del producto que se elimine.
- Requerimiento: RF4 
- Precondición:  El  administrador  debe  estar  logueado  en  el  sistema  con  permisos  de administración de productos.
- Entradas: 
  - Selección del producto a eliminar (debe existir en el catálogo) 
- Salidas: “Producto eliminado correctamente”
- Resultados  esperados:  El  producto  se  elimina  correctamente  de  la  base  de  datos  de inventario y del catálogo de productos en línea.
