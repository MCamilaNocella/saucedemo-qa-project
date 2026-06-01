# ÉPICA003 – Gestión del carrito

# Test Cases


# HU005 – Screen carrito de compras

## TC010 – Acceder a la screen del carrito

### Precondiciones

* Usuario previamente autenticado
* No hay productos agregados al carrito
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en el icono del carrito
2. Verificar que redirija correctamente a la página del carrito de compras

### Resultado esperado

El sistema redirige al usuario correctamente a la screen del carrito.

### Resultado obtenido

El sistema redirige al usuario exitosamente

### Estado

Passed

---

## TC011 – Visualización de carrito vacío

### Precondiciones
* Usuario autenticado
* No hay productos agregados al carrito
* Estar en la pagina del carrito: https://www.saucedemo.com/cart.html

### Datos de prueba
* Usuario: `standard_user`
* Contraseña: `secret_sauce`S

### Pasos
1. Hacer click en el botón del carrito
2. Observar el contenido de la página

### Resultado esperado
El sistema muestra un mensaje indicando que no hay productos agregados

### Resultado obtenido
No se visualiza ningun mensaje en la pantalla.

### Estado
Failed

---

# HU006 Agregar productos al carrito

## TC012 – Agregar productos al carrito

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en "Add to cart" en 2 productos
2. Hacer click en el icono del carrito
3. Verificar que el carrito refleje los productos agregados

### Resultado esperado
El sistema muestra correctamente los productos agregados al carrito con su información correspondiente.

### Resultado obtenido
El sistema muestra correctamente los productos agregados al carrito con su información correspondiente.

### Estado

Passed

---

## TC013 – Cambio de estado del botón "Add to cart" a "Remove"

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en "Add to cart" en un producto
2. Observar el cambio de estado del botón a "Remove"

### Resultado esperado

El botón cambia de "Add to cart" a "Remove" al agregar el producto.

### Resultado obtenido

El botón cambia correctamente de estado.

### Estado

Passed

---

## HU007 – Eliminar productos del carrito


## TC014 – Eliminar producto desde el carrito

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Agregar 2 productos al carrito
2. Hacer click en el botón del carrito
3. Hacer click en "Remove" en uno de los productos

### Resultado esperado

El producto se elimina correctamente del carrito.

### Resultado obtenido

El producto se elimina correctamente del carrito.

### Estado

Passed

---

## TC015 – Eliminar producto desde la página de productos

### Precondiciones

* Usuario autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

### Pasos

1. Añadir un producto haciendo click en el boton "Add to Cart"
2. Eliminarlo desde la página de productos haciendo click en "Remove"

### Resultado esperado

El producto se elimina correctamente desde la página de productos.

### Resultado obtenido

El botón "Remove" no cambia de estado y el sistema no elimina el producto del carrito

### Estado

Failed