# ÉPICA002 – Catálogo de productos

# HU003 – Visualización de productos

## Historia de Usuario

Como usuario autenticado, quiero visualizar los productos disponibles para conocer su información y seleccionar productos para comprar.

---

# Escenarios BDD

## Escenario 1: Visualización correcta de productos

**Given** el usuario autenticado se encuentra en la página de productos
**When** visualiza los productos disponibles
**Then** el sistema muestra correctamente el nombre, descripción, precio e imagen correspondiente de cada producto

---

# HU004 – Filtro de productos

## Historia de Usuario

Como usuario autenticado, quiero filtrar productos para visualizar los resultados de manera más organizada y eficiente.

---

# Escenarios BDD

## Escenario 1: Filtrar productos por precio de menor a mayor

**Given** el usuario autenticado se encuentra en la página de productos
**When** selecciona el filtro "Price (low to high)"
**Then** el sistema ordena los productos de menor a mayor precio

---

## Escenario 2: Filtrar productos por precio de mayor a menor

**Given** el usuario autenticado se encuentra en la página de productos
**When** selecciona el filtro "Price (high to low)"
**Then** el sistema ordena los productos de mayor a menor precio

---

## Escenario 3: Despliegue de opciones de filtrado mediante el dropdown de filtros

**Given** el usuario autenticado se encuentra en la página de productos
**When** hace click en el dropdown de filtros
**Then** el sistema despliega correctamente las opciones de filtrado disponibles

---
