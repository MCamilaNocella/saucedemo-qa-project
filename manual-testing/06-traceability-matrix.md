# Matriz de Trazabilidad

| Épica | Historia de Usuario | Test Cases | Bugs Relacionados |
|---------|---------|---------|---------|
| EPICA001 – Autenticación | HU001 – Login | TC001, TC002, TC003, TC004, TC005 | - |
| EPICA001 – Autenticación | HU002 – Logout | TC023 | - |
| EPICA002 – Catálogo de productos | HU003 – Visualización de productos | TC006 | BUG01 |
| EPICA002 – Catálogo de productos | HU004 – Filtro de productos | TC007, TC008, TC009 | BUG02, BUG03 |
| EPICA003 – Gestión del carrito | HU005 – Agregar productos al carrito | TC010, TC011 | BUG04 |
| EPICA003 – Gestión del carrito | HU006 – Visualizar carrito | TC012, TC013 | - |
| EPICA003 – Gestión del carrito | HU007 – Eliminar productos del carrito | TC014, TC015 | BUG05 |
| EPICA004 – Finalización de compra | HU008 – Iniciar proceso de checkout | TC016 | - |
| EPICA004 – Finalización de compra | HU009 – Completar información de compra | TC017, TC018 | - |
| EPICA004 – Finalización de compra | HU010 – Visualizar resumen de compra | TC019 | BUG06 |
| EPICA004 – Finalización de compra | HU011 – Confirmar compra | TC020, TC021 | BUG07 |
| EPICA004 – Finalización de compra | HU012 – Cancelar compra | TC022, TC024 | - |


# Trazabilidad de Bugs

| Bug | Épica | Historia de Usuario | Test Case |
|---------|---------|---------|---------|
| BUG01 | EPICA002 | HU003 | TC006 |
| BUG02 | EPICA002 | HU004 | TC008 |
| BUG03 | EPICA002 | HU004 | N/A |
| BUG04 | EPICA003 | HU005 | TC011 |
| BUG05 | EPICA003 | HU007 | TC015 |
| BUG06 | EPICA004 | HU010 | TC019 |
| BUG07 | EPICA004 | HU011 | TC021 |