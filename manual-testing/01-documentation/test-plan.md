# Test Plan – SauceDemo

## 1. Introducción

El presente documento describe la planificación y estrategia de pruebas realizadas sobre la aplicación web SauceDemo, enfocadas en validar las funcionalidades principales del flujo de compra de un e-commerce.

Las pruebas fueron ejecutadas de manera manual con el objetivo de detectar defectos funcionales, visuales y de experiencia de usuario dentro de los módulos críticos de la aplicación.

---

## 2. Objetivo

Validar el correcto funcionamiento de las funcionalidades críticas del sistema, asegurando una experiencia consistente para el usuario durante el flujo de compra.

---

## 3. Alcance

Las pruebas incluidas en este proyecto abarcan las siguientes funcionalidades:

* Login
* Logout
* Visualización de productos
* Filtros de productos
* Gestión del carrito
* Checkout
* Confirmación y cancelación de compra

---

## 4. Funcionalidades fuera de alcance

Las siguientes áreas no fueron contempladas dentro del alcance de testing:

* Pruebas de performance
* Pruebas de seguridad
* Pruebas de accesibilidad
* Pruebas de compatibilidad mobile
* Testing de APIs
* Automatización de pruebas

---

## 5. Estrategia de testing

Para la ejecución de pruebas se utilizaron distintos tipos de validaciones:

* Pruebas funcionales
* Pruebas exploratorias
* Validaciones positivas y negativas
* Validaciones UI/UX

Durante el testing se utilizaron distintos perfiles de usuario provistos por SauceDemo (`standard_user`, `problem_user` y `error_user`), ya que presentan comportamientos diferenciados que permitieron ampliar la cobertura de pruebas y detectar defectos funcionales y visuales.

---

## 6. Ambiente de pruebas

* Aplicación: SauceDemo
* Tipo de aplicación: E-commerce web
* Navegador utilizado: Microsoft Edge
* Sistema operativo: Linux
* Tipo de testing: Manual

---

## 7. Historias de usuario testeadas

### ÉPICA001 – Autenticación

* HU001 – Login
* HU002 – Logout

### ÉPICA002 – Catálogo de productos

* HU003 – Visualización de productos
* HU004 – Filtro de productos

### ÉPICA003 – Gestión del carrito

* HU005 – Agregar productos al carrito
* HU006 – Visualizar carrito
* HU007 – Eliminar productos del carrito

### ÉPICA004 – Finalización de compra

* HU008 – Iniciar proceso de checkout
* HU009 – Completar información de compra
* HU010 – Visualizar resumen de compra
* HU011 – Confirmar compra
* HU012 – Cancelar compra

---

## 8. Ejecución de pruebas

### Total de Test Cases ejecutados:

24

### Resultados:

* Passed: 17
* Failed: 7

---

## 9. Defectos encontrados

Durante el proceso de testing se detectaron defectos relacionados con:

* Visualización incorrecta de productos
* Problemas funcionales en filtros
* Inconsistencias UI/UX
* Gestión del carrito
* Problemas en el flujo de checkout

---

## 10. Riesgos detectados

Los principales riesgos identificados fueron:

* Inconsistencias visuales que afectan la experiencia del usuario.
* Funcionalidades con comportamientos distintos según el tipo de usuario.
* Problemas funcionales dentro del flujo de compra.
* Elementos visuales con comportamiento confuso o inconsistente.
* Posibles fallos críticos durante la finalización del checkout.

---

## 11. Conclusión

La aplicación presenta un flujo funcional general estable utilizando el usuario `standard_user`. Sin embargo, durante las pruebas realizadas con usuarios alternativos (`problem_user` y `error_user`) se detectaron múltiples defectos funcionales y visuales que afectan la experiencia de usuario y la consistencia del sistema.

El proyecto permitió validar funcionalidades críticas del flujo de compra, documentar defectos encontrados y generar documentación QA completa compuesta por historias de usuario, criterios de aceptación BDD, test cases y bug reports.

Las pruebas realizadas permitieron identificar tanto errores funcionales críticos como inconsistencias visuales y de experiencia de usuario, aportando una visión general del estado actual de la aplicación y sus principales riesgos.