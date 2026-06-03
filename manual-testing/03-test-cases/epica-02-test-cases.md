# ÉPICA002 – Catálogo de productos

# Test Cases


# HU003 – Visualización de productos

## TC006 – Visualización correcta de productos

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

### Pasos

1. Visualizar los productos disponibles.
2. Observar que las imágenes coincidan con el nombre y descripción correspondiente de cada producto.

### Resultado esperado

El sistema muestra correctamente el nombre, descripción, precio e imagen correspondiente de cada producto.

### Resultado obtenido

El sistema muestra imágenes incorrectas y repetidas que no coinciden con la información de los productos.

### Estado

Failed

---

# HU004 – Filtro de productos

## TC007 – Filtrar productos por precio de menor a mayor

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en el icono de filtros.
2. Seleccionar la opción "Price (low to high)".
3. Observar el orden de los productos.

### Resultado esperado

El sistema ordena correctamente los productos de menor a mayor precio.

### Resultado obtenido

El sistema ordena correctamente los productos de menor a mayor precio.

### Estado

Passed

---

## TC008 – Filtrar productos por precio de mayor a menor

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `problem_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en el icono de filtros.
2. Seleccionar la opción "Price (high to low)".
3. Observar el orden de los productos.

### Resultado esperado

El sistema ordena correctamente los productos de mayor a menor precio.

### Resultado obtenido

El dropdown se despliega correctamente, pero al seleccionar la opción "Price (high to low)" el filtro no es aplicado y los productos permanecen sin cambios.

### Estado

Failed

---

## TC009 – Despliegue de opciones de filtrado mediante el dropdown

### Precondiciones

* Usuario previamente autenticado
* Estar en la página de productos: https://www.saucedemo.com/inventory.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Iniciar sesión con credenciales válidas.
2. Hacer click en el dropdown de filtros.
3. Observar el correcto despliegue de las opciones de filtrado.

### Resultado esperado

El sistema despliega correctamente las opciones de filtrado.

### Resultado obtenido

El sistema despliega correctamente las opciones de filtrado.

### Estado

Passed