# Resolución de la actividad rápida 
## 1. Elegir 3 flujos del sitio demo: https://www.saucedemo.com/
 * **Flujo 1:** _Login_ 

   Este flujo consiste en las pruebas de inicio de sesión en la aplicación SauceDemo de los diferentes perfiles de usuarios, comprobando el ingreso o no ingreso a la aplicación y la correcta información presentada según el perfil.
 * **Flujo 2:** _Realizar una compra_ 

   Sería considerado como el flujo de interés del negocio y consiste en agregar productos al carrito, ingresar al carrito, continuar con el llenado correcto de la información del checkout y finalizar el pedido.
 * **Flujo 3:** _Inventario_ 

   Es la visualización de la existencia de productos que muestre una imagen, texto, sus precios, botón de añadir al carrito. Además, de que puedan ser ordenados según los criterios disponibles y de ver el detalle uno por uno de cada item.

## 2. Para cada uno, decidir ¿qué automatizar ahora / después / no? (y porqué)
### Flujo 1: _Login_
   * **_Automatizar ahora:_** correcto login con usuario estándar (standard_user), puesto que es la base para que todo el core de la aplicación funcione.
   * **_Automatizar después:_** la navegación en el home y casos de login con los otros tipos de usuario ya que no es tan crítico, pero sí necesario para asegurar quién puede ingresar y qué ver.
   * **_No automatizar:_** la navegación e ingreso a las redes sociales ya que difícilmente cambie y sería un caso de una sola ejecución.
### Flujo 2: _Realizar una compra_
   * **_Automatizar ahora:_** flujo simple y completo de la compra de un solo producto, puesto que se asegura con ello el correcto funcionamiento de la razón de ser de la aplicación SauceDemo. 
   * **_Automatizar después:_** otros casos completos de compra pero con la adición del mismo producto y otros productos, casos de campos obligatorios en el checkout ya que se asegura con ello el correcto pedido de más de un producto.
   * **_No automatizar:_** validaciones de caracteres especiales permitidos, cantidad de caracteres y otros que puedan ser de una sola ejecución.
### Flujo 3: _Inventario_
   * **_Automatizar ahora:_** que exista por lo menos un producto, visualización correcta de los productos que cuente con una imagen, texto, precio y botón Añadir al carrito, para asegurar que se desarrolle una compra.
   * **_Automatizar después:_** el ingreso al detalle de cada producto que coincida la información con la mostrada en la página de inventario, ya que los usuarios teniendo la información completa en el home, poco ingresan al detalle del item.
   * **_No automatizar:_** estilos, diseños o imágenes que se pueden actualizar.

## 3. Indicar si sería: smoke, regresión o e2e
 * **Flujo 1:** _Login_ 

   Es un Smoke Test ya que es un flujo crítico donde se debe asegurar su correcto funcionamiento.
 * **Flujo 2:** _Realizar una compra_ 

   Es un End-To-End Test necesario para verificar que la integración de todos los componentes funciona correctamente de inicio a fin.
 * **Flujo 3:** _Inventario_ 

   Es un Smoke Test y Regression Test ya que sin inventario no se puede completar una compra y además, está más expuesto a afectaciones cuando se haga cambios.