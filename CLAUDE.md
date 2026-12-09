# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Tienda online en Django 3.2 + PostgreSQL con pagos por Mercado Pago. Idioma `es-pe`, zona `America/Lima`. Código comentado en español.

## Comandos

El entorno virtual (Python 3.10) está fuera del repo, en `D:\Proyectos GIT\env_ecommerce2026`. `activar.bat` lo activa y levanta el servidor en el puerto 8000.

```powershell
& "D:\Proyectos GIT\env_ecommerce2026\Scripts\Activate.ps1"
pip install -r requeriments.txt      # el nombre del archivo está escrito así
python manage.py runserver
python manage.py makemigrations
python manage.py migrate
python manage.py check
python manage.py loaddata fixture_safe.json
```

Antes de `loaddata fixture_safe.json` hay que crear a mano los 4 primeros usuarios (incluido el superusuario) para evitar conflictos de IDs.

### Tests

Casi no hay tests: solo `applications/category/tests.py`, escrito en estilo pytest. `pytest` y `pytest-django` no están en `requeriments.txt` ni instalados, no existe `pytest.ini`, y por ese import `manage.py test` falla en esa app. Con ambos paquetes instalados:

```powershell
pytest --ds=ecommerce.settings applications/category/tests.py
pytest --ds=ecommerce.settings applications/category/tests.py::test_category_str
```

Para tests con `django.test.TestCase`: `python manage.py test applications.<app>`. No hay linter configurado.

## Configuración

- `ecommerce/settings.py` lee `.env` con un parser propio (`load_env`). Los valores de `.env` **sobrescriben** las variables ya definidas en el shell, y no se interpretan comillas ni comentarios al final de línea.
- `SESSION_COOKIE_SECURE` y `CSRF_COOKIE_SECURE` están siempre en `True`: al probar por HTTP desde una IP que no sea localhost, el login y los POST fallan.
- Producción: Nginx (termina SSL) + Gunicorn en `carrito.duckdns.org`, declarado en `CSRF_TRUSTED_ORIGINS`.
- `MP_DEV_MODE=True` aprueba todo pago con un ID `MP-SIM-...` sin llamar a Mercado Pago.

## Arquitectura

Las apps viven en `applications/` y se importan como `applications.<app>`. Las URLs usan namespaces `app_<nombre>` (`app_store:product_detail`). Las plantillas están todas en `templates/` (no dentro de las apps).

**CBV + services:** las vistas solo orquestan; la lógica de negocio va en `services.py` de cada app.

**Usuario custom** (`users.Account`): login por `email`, extiende `AbstractBaseUser` sin `PermissionsMixin` y nace con `is_active=False` hasta activar por correo. El `UserProfile` solo lo crea `services.register_user`; un usuario creado con `createsuperuser` no lo tiene y el dashboard y la edición de perfil le devuelven 404.

**Context processors** globales: `category.menu_links` (menú de categorías) y `carts.counter` (`cart_count`).

**Carrito:** `CartItem` pertenece a un `user` (autenticado) o a un `Cart` identificado por `session_key` (invitado). Las variaciones (color, talla) se toman de cualquier clave del POST que coincida con `Variation.variation_category`, y dos ítems del mismo producto se agrupan solo si tienen las mismas variaciones.

**Flujo de compra:**
1. `carts:checkout` envía el formulario a `orders:place_order`, que crea la `Order` con `is_ordered=False` y renderiza `orders/payments.html`.
2. El JS de esa plantilla tokeniza la tarjeta y hace `fetch` JSON a `orders:payments`.
3. `process_mp_payment` crea `Payment`, marca la orden, convierte `CartItem` en `OrderProduct`, descuenta stock, vacía el carrito y envía el correo.
4. Redirige a `orders:order_complete?order_number=...&payment_id=...`.

El cálculo de totales (impuesto 2 %) está duplicado en `carts.services.get_cart_totals` y `orders.services.get_cart_totals_for_user`: cambiar ambos.

## Estado incompleto

El README describe más de lo que el código hace:

- El carrito de invitado **no** se fusiona al iniciar sesión: `merge_guest_cart_into_user` está comentado en `LoginView` y sus imports están rotos.
- `ProductDetailView` fija `in_cart=False` y `orderproduct=None`, por lo que el formulario de reseña no se muestra.
- `DashboardView` fija `orders_count=0`.
