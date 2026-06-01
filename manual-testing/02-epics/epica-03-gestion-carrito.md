# ÉPICA003 – Gestión del carrito

---

# HU005 – Screen carrito de compras

## Historia de Usuario

Como usuario autenticado, quiero acceder al carrito de compras mediante un botón visible en la pagina principal para poder visualizar los productos agregados

---

## Escenario BDD

### Escenario 1: Acceso a la screen del carrito

**Given** el usuario autenticado se encuentra en la página de productos
**When** hace click en el botón del carrito
**Then** el sistema redirige al usuario a la página del carrito
**And** se muestra un mensaje indicando que el carrito está vacio

---

# HU006 – Agregar productos al carrito

## Historia de Usuario

Como usuario autenticado, quiero poder agregar productos al carrito para poder seleccionarlos y comprarlos posteriormente.

---

## Escenario BDD

### Escenario 1: Agregar producto al carrito exitosamente

**Given** el usuario autenticado se encuentra en la página de productos
**When** hace click en el botón "Add to cart" de un producto
**Then** el sistema agrega el producto al carrito
**And** el texto del botón cambia a "Remove"


# HU007 – Eliminar productos del carrito

## Historia de Usuario

Como usuario autenticado, quiero poder eliminar productos del carrito para modificar mi compra antes de finalizarla.

---

## Escenario BDD

### Escenario 1: Eliminar producto del carrito

**Given** el usuario tiene productos en el carrito
**When** hace click en el botón "Remove" dentro del carrito
**Then** el sistema elimina el producto del carrito correctamente

### Escenario 2: Eliminar producto desde la página de productos

**Given** el usuario añadió productos en el carrito
**When** hace click en el boton "Remove" desde la página de productos
**Then** el sistema elimina el producto correctamente
**And** el estado del boton pasa a "Add to Cart"

---
