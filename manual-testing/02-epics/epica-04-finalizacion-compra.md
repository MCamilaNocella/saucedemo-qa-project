# ÉPICA004 – Finalización de compra

---

# HU008 – Iniciar proceso de checkout

## Historia de Usuario

Como usuario autenticado, quiero iniciar el proceso de compra desde el carrito para continuar con el flujo de checkout.

---

## Escenario BDD

### Escenario 1: Acceso al formulario de checkout

**Given** el usuario autenticado tiene productos en el carrito
**When** accede al carrito y hace click en "Checkout"
**Then** el sistema redirige al usuario al formulario de información de compra

---

# HU009 – Completar información de compra

## Historia de Usuario

Como usuario autenticado, quiero completar mis datos de compra para continuar con el proceso de checkout.

---

## Escenarios BDD

### Escenario 1: Completar formulario de checkout correctamente

**Given** el usuario se encuentra en el formulario de checkout
**When** completa nombre, apellido y código postal
**Then** el sistema permite continuar al resumen de compra

---

### Escenario 2: Intentar continuar con campos vacíos

**Given** el usuario se encuentra en el formulario de checkout
**When** deja campos vacíos y presiona "Continue"
**Then** el sistema muestra un mensaje de error y no permite continuar

---

# HU0010 – Visualizar resumen de compra

## Historia de Usuario

Como usuario autenticado, quiero visualizar el resumen de mi compra para confirmar los productos y el total antes de finalizar.

---

## Escenario BDD

### Escenario 1: Visualización del resumen de compra

**Given** el usuario completó el formulario de checkout
**When** avanza al paso final del checkout
**Then** el sistema muestra el resumen de productos y el total de la compra

---

# HU011 – Confirmar compra

## Historia de Usuario

Como usuario autenticado, quiero confirmar mi compra para finalizar el proceso de checkout.

---

## Escenario BDD

### Escenario 1: Finalizar compra exitosamente

**Given** el usuario se encuentra en el resumen de compra
**When** hace click en "Finish"
**Then** el sistema finaliza la compra y muestra mensaje de confirmación

---

# HU012 – Cancelar compra

## Historia de Usuario

Como usuario autenticado, quiero cancelar el proceso de compra y mantenerr los productos agregados previamente en el carrito

---

# Escenario BDD

## Escenario 1: Cancelar checkout y volver al carrito

**Given** el usuario se encuentra en el proceso de checkout
**When** hace click en el botón "Cancel"
**Then** el sistema redirige al usuario a la página de productos
**And** los productos agregados previamente no se eliminan del carrito

---
