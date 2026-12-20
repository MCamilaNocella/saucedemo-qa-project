# ÉPICA004 – Finalización de compra

# Test Cases


# HU008 – Iniciar proceso de checkout

## TC016 – Redirección al formulario de checkout

### Precondiciones

* Usuario previamente autenticado
* Tener agregados 2 productos al carrito
* Estar en la página de productos: https://www.saucedemo.com/inventory.html


### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en el boton del carrito
2. Hacer click en el botón "Checkout"

### Resultado esperado

El sistema redirige al usuario al formulario de checkout

### Resultado obtenido

El sistema redirige correctamente al formulario de checkout

### Estado

Passed

---

# HU009 – Completar información de compra

## TC017 – Completar formulario de checkout exitosamente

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

1. Hacer click en el boton "Checkout"
2. Completar formulario con credenciales validas
3. Hacer click en "Continue"

### Resultado esperado

El sistema permite continuar con el proceso de checkout y redirige al usuario a la página de resumen de compra.

### Resultado obtenido

El sistema permite continuar el checkout y redirige al usuario correctamente al resumen de compra.

### Estado

Passed

---

## TC018 – Validación de campos vacíos

### Precondiciones

* Usuario previamente autenticado
* Tener agregados 2 productos al carrito
* Estar en la pagina del carrito: https://www.saucedemo.com/cart.html

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Hacer click en el boton "Checkout"
2. Hacer click en "Continue"

### Resultado esperado

El sistema impide continuar y muestra un mensaje de error

### Resultado obtenido

El sistema impide continuar y muestra el mensaje de error "Error: First Name is required"

### Estado

Passed

---

# HU010 – Visualizar resumen de compra

## TC019 – Visualización del resumen de compra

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
3. Hacer click en "Continue"
4. Observar que el resumen de productos y el total de la compra sean los correctos

### Resultado esperado

El sistema muestra correctamente el resumen de productos y total de compra.

### Resultado obtenido

El sistema muestra correctamente el resumen de productos y total de compra.

### Estado

Passed

---

# HU011 – Confirmar compra

## TC020 – Finalizar compra exitosamente

## Precondiiones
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
3. Hacer click en "Continue" 
4. Hacer click en "Finish"

### Resultado esperado

El sistema finaliza la compra y muestra mensaje de confirmación.

### Resultado obtenido

El sistema finaliza la compra y muestra el mensaje "Thank you for your order!"

### Estado

Passed

## TC021 – Finalizar compra con usuario error_user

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

### Resultado esperado

El sistema finaliza la compra y muestra mensaje de confirmación.

### Resultado obtenido

El botón "Finish" no ejecuta ninguna acción, no se completa la compra.

### Estado

Failed

---

# HU012 – Cancelar compra

## TC022 – Cancelar compra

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

---

### Pasos

1. Hacer click en el botón "Checkout"
2. Completar los campos con credenciales validas
3. Hacer click en "Continue" 
4. Hacer click en "Cancel"

---

### Resultado esperado

El sistema permite cancelar la compra y redirige al usuario a la página de productos

---

### Resultado obtenido

El sistema permite cancelar la compra y redirige al usuario a la página de productos exitosamente.

---

### Estado

Passed

## TC024 – Persistencia de productos en el carrito tras cancelar compra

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

---

### Pasos

1. Hacer click en el botón "Checkout"
2. Completar los campos con credenciales validas
3. Hacer click en "Continue" 
4. Hacer click en "Cancel"
5. Hacer click en el botón del carrito
6. Observar la persistencia de los productos agregados previamente

---

### Resultado esperado

El sistema mantiene los productos agregados previamente en el carrito tras cancelar la compra

---

### Resultado obtenido

Los productos permanencen en el carrito tras cancelar la compra exitosamente

---

### Estado

Passed
