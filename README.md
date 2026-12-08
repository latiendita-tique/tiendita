# La tiendita

Punto de venta e inventario del snack. Página estática (index.html) con Firebase (Authentication + Firestore).

- `config.js`: configuración pública del proyecto de Firebase.
- `firestore.rules`: reglas de seguridad. Se pegan en la consola de Firebase, Firestore Database, Reglas.

## Roles

| Rol | Qué puede hacer | Quién le abre la cuenta |
|---|---|---|
| Superadministrador | Todo. Ve a todos los usuarios. | Es la primera cuenta que se creó (el dueño). |
| Gerente | Todo lo del negocio y abre cuentas de Administración, Inventarios y Vendedor. No ve al dueño ni a otros gerentes. | El superadministrador |
| Administración | En vivo, Inventario, Corte del día, Ajustes (sin cuentas), anular tickets, precio manual. | Gerente o superadministrador |
| Inventarios | Inventario (artículos, entradas, conteos) y Punto de venta. | Gerente o superadministrador |
| Vendedor | Solo Punto de venta. | Gerente o superadministrador |
