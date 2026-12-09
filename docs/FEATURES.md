# Funcionalidades

Estado según el código actual. Ver también: [Arquitectura](ARCHITECTURE.md) y [Flujos](FLOWS.md).

✅ funciona · ⚠️ funciona con limitaciones · ❌ no funciona

## Cuentas

| Función | Estado | Notas |
|---|---|---|
| Registro con activación por correo | ✅ | La cuenta nace inactiva |
| Inicio y cierre de sesión | ✅ | Por correo y contraseña |
| Recuperar contraseña | ✅ | Mediante enlace por correo |
| Cambiar contraseña | ✅ | Pide la contraseña actual |
| Editar perfil y foto | ⚠️ | Los usuarios creados con `createsuperuser` no tienen perfil y reciben un 404 |
| Mis pedidos y detalle | ✅ | Solo muestra pedidos pagados |
| Contador de pedidos del panel | ❌ | Fijo en 0 |

## Catálogo

| Función | Estado | Notas |
|---|---|---|
| Inicio con productos recientes | ✅ | Los 8 últimos disponibles |
| Listado por categoría | ✅ | 6 productos por página |
| Filtro por rango de precio | ✅ | Valores predefinidos |
| Búsqueda por nombre o descripción | ⚠️ | Sin paginación e incluye productos no disponibles |
| Ficha de producto | ✅ | Muestra variaciones y disponibilidad |
| Galería de fotos | ❌ | Al pulsar una miniatura no cambia la foto principal |
| Aviso "ya está en el carrito" | ❌ | Fijo en falso |

## Reseñas

| Función | Estado | Notas |
|---|---|---|
| Ver reseñas y promedio | ✅ | |
| Enviar reseña desde la web | ❌ | El formulario nunca se muestra porque la comprobación de compra está desactivada |

## Carrito

| Función | Estado | Notas |
|---|---|---|
| Agregar, quitar y cambiar cantidad | ✅ | Con o sin sesión |
| Variaciones de color y talla | ✅ | Cada combinación es una línea distinta |
| Pasar el carrito de invitado al iniciar sesión | ❌ | Los productos agregados como invitado dejan de verse |

## Pedidos y pagos

| Función | Estado | Notas |
|---|---|---|
| Checkout con datos de envío | ✅ | Requiere sesión |
| Pago simulado (`MP_DEV_MODE=True`) | ✅ | Aprueba sin llamar a Mercado Pago |
| Pago real con tarjeta | ⚠️ | Una sola cuota y número de documento fijo en el código |
| Impuesto | ⚠️ | 2 %, rotulado como IGV (el IGV vigente en Perú es 18 %) |
| Correo de confirmación | ✅ | Se envía al correo de la cuenta |
| Estados del pedido | ⚠️ | Se cambian a mano en el admin |

## Administración

Django Admin en `/admin/` gestiona usuarios, categorías, productos, variaciones, galería, carritos, pedidos y pagos.
