# ÉPICA001 – Autenticación

# Test Cases


# HU001 – Login

## TC001 – Login exitoso

### Precondiciones

* Usuario previamente registrado.
* Estar en la página de login: https://www.saucedemo.com/

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Completar el campo Username con un usuario válido.
2. Completar el campo Password con una contraseña válida.
3. Hacer click en el botón "Login".

### Resultado esperado

El sistema permite el acceso a la plataforma y redirige al usuario a la página de productos.

### Resultado obtenido

El sistema permite el acceso a la plataforma y redirige al usuario a la página de productos.

### Estado

Passed

---

## TC002 – Login exitoso utilizando la tecla ENTER

### Precondiciones

* Usuario previamente registrado.
* Estar en la página de login: https://www.saucedemo.com/

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

### Pasos

1. Completar el campo Username con un usuario válido.
2. Completar el campo Password con una contraseña válida.
3. Presionar la tecla ENTER.

### Resultado esperado

El sistema permite el acceso a la plataforma y redirige al usuario a la página de productos.

### Resultado obtenido

El sistema permite el acceso a la plataforma y redirige al usuario a la página de productos.

### Estado

Passed

---

## TC003 – Login con contraseña inválida

### Precondiciones

* Usuario previamente registrado.
* Estar en la página de login: https://www.saucedemo.com/

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret12345`

### Pasos

1. Completar el campo Username con un usuario válido.
2. Completar el campo Password con una contraseña inválida.
3. Hacer click en el botón "Login".

### Resultado esperado

El sistema impide el acceso a la plataforma y muestra un mensaje de error.

### Resultado obtenido

El sistema impide el acceso a la plataforma y muestra el mensaje:

> Epic sadface: Username and password do not match any user in this service

### Estado

Passed

---

## TC004 – Login con usuario no registrado

### Precondiciones

* Estar en la página de login: https://www.saucedemo.com/

### Datos de prueba

* Usuario: `usuario_invalido`
* Contraseña: `secret_sauce`

### Pasos

1. Completar el campo Username con un usuario no registrado.
2. Completar el campo Password.
3. Hacer click en el botón "Login".

### Resultado esperado

El sistema impide el acceso a la plataforma y muestra un mensaje de error.

### Resultado obtenido

El sistema impide el acceso a la plataforma y muestra el mensaje:

> Epic sadface: Username and password do not match any user in this service

### Estado

Passed

---

## TC005 – Login con campos vacíos

### Precondiciones

* Estar en la página de login: https://www.saucedemo.com/

### Datos de prueba

N/A

### Pasos

1. Dejar vacíos los campos Username y Password.
2. Hacer click en el botón "Login".

### Resultado esperado

El sistema impide el acceso a la plataforma y muestra un mensaje de error.

### Resultado obtenido

El sistema impide el acceso a la plataforma y muestra el mensaje:

> Epic sadface: Username is required

### Estado

Passed

---
# HU002 – Logout

## TC023 – Logout exitoso

### Precondiciones

* Usuario autenticado en la plataforma.
* Haber iniciado sesión previamente con credenciales válidas.
* URL: https://www.saucedemo.com/inventory.html

---

### Datos de prueba

* Usuario: `standard_user`
* Contraseña: `secret_sauce`

---

### Pasos

1. Iniciar sesión con credenciales válidas.
2. Abrir el menú lateral (hamburger menu).
3. Hacer click en la opción “Logout”.

---

### Resultado esperado

El sistema cierra la sesión correctamente y redirige al usuario a la página de login.

---

### Resultado obtenido

El sistema cierra la sesión correctamente y redirige al usuario a la página de login.

---

### Estado

Passed