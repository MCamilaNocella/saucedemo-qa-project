# ÉPICA001 – Autenticación

## HU001 – Login

### Historia de Usuario

Como usuario registrado, quiero iniciar sesión en la plataforma para acceder a las funcionalidades del sistema.

---

# Escenarios BDD

## Escenario 1: Login exitoso mediante botón Login

**Given** el usuario se encuentra en la página de login
**When** ingresa credenciales válidas
**And** hace click en el botón "Login"
**Then** el sistema permite el acceso y redirige a la página de productos

---

## Escenario 2: Login exitoso utilizando la tecla ENTER

**Given** el usuario se encuentra en la página de login
**When** ingresa credenciales válidas
**And** presiona la tecla ENTER
**Then** el sistema permite el acceso y redirige a la página de productos

---

## Escenario 3: Login con contraseña inválida

**Given** el usuario se encuentra en la página de login
**When** ingresa un usuario válido y una contraseña inválida
**And** hace click en el botón "Login"
**Then** el sistema impide el acceso y muestra un mensaje de error

---

## Escenario 4: Login con usuario no registrado

**Given** el usuario se encuentra en la página de login
**When** ingresa un usuario no registrado
**And** hace click en el botón "Login"
**Then** el sistema impide el acceso y muestra un mensaje de error

---

## Escenario 5: Login con campos vacíos

**Given** el usuario se encuentra en la página de login
**When** deja vacíos los campos Username y Password
**And** hace click en el botón "Login"
**Then** el sistema impide el acceso y muestra un mensaje de error

---

## HU002 – Logout

### Historia de Usuario

Como usuario autenticado, quiero cerrar sesión para salir de forma segura del sistema.

---

# Escenarios BDD

## Escenario 1: Logout exitoso

**Given** el usuario se encuentra autenticado en la plataforma
**When** hace click en la opción de logout desde el menú
**Then** el sistema cierra la sesión
**And** redirige al usuario a la página de login

---

