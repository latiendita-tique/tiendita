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

## Cierre de turno (corte de caja)

Al terminar cada turno, quien atiende oprime **Cerrar turno** en el Punto de venta, cuenta el efectivo y lo escribe. La app calcula lo que debe haber (fondo de caja + ventas del turno − tarjeta/transferencia) y marca si sobra o falta. Un turno cerrado ya no se puede elegir para vender ese día. Administración ve los cortes de turno en **Corte del día** y puede **Reabrir** uno (queda tachado, no se borra). El fondo de caja y si aceptan tarjeta/transferencia se configuran en **Ajustes, Caja**. Los cortes se guardan en la colección `cortes`.
