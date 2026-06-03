# BUG REPORTS

# BUG001: [Productos][UI/UX] Las imágenes no coinciden con los productos mostrados

## Descripción

Las imágenes de los productos no coinciden con el nombre y descripción de los mismos. El sistema muestra imágenes incorrectas o repetidas para distintos productos.

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

### Pasos para reproducir

1. Visualizar los productos disponibles.
2. Observar que las imágenes coincidan con el nombre y descripción correspondiente de cada producto.

### Resultado actual

El sistema muestra imágenes incorrectas y repetidas que no corresponden al producto visualizado.

### Resultado esperado

El sistema muestra correctamente el nombre, descripción, precio e imagen correspondiente de cada producto.

### Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

### Severidad

Media

### Prioridad

Alta

### Evidencia

![Las imágenes no coinciden con los productos mostrados](05-evidences/assets/bug001-evidence.png)

### Trazabilidad

* ÉPICA002 – Catálogo de productos
* HU003 – Visualización de productos
* TC006 – Visualización correcta de productos

---

# BUG002: [Filtros][Funcional] Opciones de filtrado no seleccionables

## Descripción

El dropdown de filtros se despliega correctamente, pero las opciones de ordenamiento no pueden ser seleccionadas al hacer click.

---

## Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

---

## Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

---

## Pasos para reproducir

1. Hacer clic en el icono de filtros.
2. Intentar seleccionar una opción de ordenamiento.

---

## Resultado actual

Las opciones del dropdown se visualizan correctamente, pero no responden al hacer click y no se aplica ningún filtro.

---

## Resultado esperado

El sistema debería permitir seleccionar cualquiera de las opciones disponibles y aplicar el ordenamiento correspondiente.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Alta

---

## Prioridad

Media

---

## Evidencia

![Opciones de filtrado no seleccionables](05-evidences/assets/bug002-evidence.mp4)

---

## Trazabilidad

* Épica: EPICA002
* Historia de Usuario: HU004
* Test Case: TC008

---

# BUG003: [Filtros][UX] La flecha de despliegue aparenta ser interactiva

## Descripción

La flecha visualizada junto al texto del filtro aparenta ser un elemento interactivo, pero no realiza ninguna acción al hacer clic sobre ella, generando una experiencia inconsistente para el usuario.

---

## Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

---

## Pasos para reproducir

1. Ubicar la flecha visualizada junto al filtro de productos.
2. Hacer clic sobre la flecha.

---

## Resultado actual

La flecha no realiza ninguna acción visible al interactuar con ella.

---

## Resultado esperado

La flecha debería desplegar las opciones de filtrado o presentar un comportamiento visual consistente con su apariencia interactiva.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Baja

---

## Prioridad

Baja

---

## Evidencia

![La flecha de despliegue aparenta ser interactiva](05-evidences/assets/bug003-evidence.mp4)

---

## Trazabilidad

* Épica: EPICA002
* Historia de Usuario: HU004

---

# BUG004: [Carrito][UX/UI] No se muestra mensaje informativo cuando el carrito se encuentra vacío

## Descripción

Cuando el usuario accede al carrito sin productos agregados, el sistema no muestra ningún mensaje indicando que el carrito se encuentra vacío.

---

## Precondiciones

* Usuario previamente autenticado
* El carrito debe estar sin productos agregados.
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

---

## Pasos para reproducir

1. Hacer click en el botón del carrito
2. Observar el contenido visualizado en el carrito.

---

## Resultado actual

El sistema no muestra ningún mensaje o indicación visual cuando el carrito se encuentra vacío.

---

## Resultado esperado

El sistema debe mostrar un mensaje informativo indicando que no existen productos agregados al carrito.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Baja

---

## Prioridad

Media

---

## Evidencia

![No se muestra el mensaje de carrito vacio en la screen del carrito](05-evidences/assets/bug004-evidence.png)

---

## Trazabilidad

* Épica: EPICA003
* Historia de Usuario: HU005
* Test Case: TC011

---

# BUG005: [Carrito][Funcional] El botón “Remove” no elimina productos desde la página de productos

## Descripción

Al utilizar el usuario `problem_user`, el botón “Remove” no elimina correctamente los productos agregados al carrito desde la página principal de productos.

---

## Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

---

## Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

---

## Pasos para reproducir

11. Añadir un producto haciendo click en el boton "Add to Cart"
2. Eliminarlo desde la página de productos haciendo click en "Remove"
3. Observar el comportamiento del sistema.

---

## Resultado actual

El sistema no elimina el producto del carrito al hacer clic en el botón “Remove” desde la página de productos.

---

## Resultado esperado

El sistema debe eliminar correctamente el producto seleccionado del carrito al interactuar con el botón “Remove”.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Alta

---

## Prioridad

Media

---

## Evidencia

![El boton "Remove" no funciona desde la pagina de productos](05-evidences/assets/bug005-evidence.mp4)

---

## Trazabilidad

* Épica: EPICA003
* Historia de Usuario: HU007
* Test Case: TC015

---

# BUG006: [Checkout][UI/UX] El monto total se visualiza con una cantidad incorrecta de decimales/ceros

## Descripción

En el resumen de compra, el monto total se visualiza con una cantidad excesiva de decimales o ceros, generando una presentación visual incorrecta del importe final.

---

### Precondiciones

* Usuario previamente autenticado
* Tener agregados 2 productos al carrito
* Estar en la pagina del carrito: https://www.saucedemo.com/cart.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`
* First Name: test
* Last Name: testing
* Postal Code: 1234

### Pasos

1. Hacer click en el botón "Checkout"
2. Completar los campos con credenciales validas
3. Hacer click en "COntinue"
4. Observar el monto total visualizado.

---

## Resultado actual

El monto total se muestra con una cantidad excesiva de decimales o ceros.

---

## Resultado esperado

El monto total debe visualizarse con un formato numérico correcto y consistente.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Media

---

## Prioridad

Media

---

## Evidencia

![monto total en screen checkout con cantidad de decimales incorrecta](05-evidences/assets/bug006-evidence.png)

---

## Trazabilidad

* Épica: EPICA004
* Historia de Usuario: HU0010

---

# BUG007: [Checkout][Funcional] El botón “Finish” no realiza ninguna acción

## Descripción

Al utilizar el usuario `error_user`, el botón “Finish” no realiza ninguna acción visible al intentar finalizar la compra, impidiendo completar correctamente el proceso de checkout.

---

### Precondiiones
* Usuario previamente autenticado
* Tener agregados 2 productos al carrito
* Estar en la pagina del carrito: https://www.saucedemo.com/cart.html

### Datos de prueba

* Usuario: `error_user`
* Contraseña: `secret_sauce`
* First Name: test
* Last Name: testing
* Postal Code: 1234

### Pasos

1. Hacer click en el botón "Checkout"
2. Completar los campos con credenciales validas
3. Hacer click en "Continue" 
4. Hacer click en "Finish"

---

## Resultado actual

El botón “Finish” no realiza ninguna acción visible y el usuario no puede finalizar la compra ni acceder al mensaje de confirmación.

---

## Resultado esperado

El sistema debe finalizar correctamente la compra y mostrar el mensaje de confirmación correspondiente.

---

## Entorno

* Aplicación: SauceDemo
* Navegador: Microsoft Edge
* Sistema Operativo: Linux

---

## Severidad

Alta

---

## Prioridad

Alta

---

## Evidencia

![El boton "Finish no realiza ninguna acción"](05-evidences/assets/bug007-evidence.mp4)

---

## Trazabilidad

* Épica: EPICA004
* Historia de Usuario: HU011
* Test Case: TC020




