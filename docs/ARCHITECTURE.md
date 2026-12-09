# Arquitectura

Tienda online en Django 3.2 con PostgreSQL y pagos mediante Mercado Pago. Idioma `es-pe`, zona horaria `America/Lima`.

Ver también: [Funcionalidades](FEATURES.md) y [Flujos](FLOWS.md).

## Vista general

```mermaid
flowchart LR
    N["Navegador"] -->|HTTPS| X["Nginx"]
    X -->|"/static y /media"| F["Archivos"]
    X --> G["Gunicorn"]
    G --> D["Django"]
    D --> P[("PostgreSQL")]
    D --> M["Servidor SMTP"]
    D --> MP["API de Mercado Pago"]
    N -->|"tokeniza la tarjeta"| MP
```

En desarrollo, `runserver` reemplaza a Nginx y Gunicorn.

## Aplicaciones

Todas viven en `applications/` y se importan como `applications.<app>`.

| App | Responsabilidad | Prefijo de URL | Namespace |
|---|---|---|---|
| `home` | Página de inicio | `/` | `app_home` |
| `users` | Cuentas, perfil, historial de pedidos | `/users/` | `app_users` |
| `store` | Catálogo, búsqueda, detalle, reseñas | `/store/` | `app_store` |
| `carts` | Carrito y checkout | `/carts/` | `app_carts` |
| `orders` | Pedidos y pagos | `/orders/` | `app_orders` |
| `category` | Categorías (sin URLs propias) | — | — |

## Capas

```mermaid
flowchart LR
    U["urls.py"] --> V["views.py (CBV)"]
    V --> S["services.py"]
    S --> M["models.py"]
    V --> T["templates/"]
    C["context processors"] --> T
```

- Las **vistas** orquestan la petición. La **lógica de negocio** va en `services.py` (`carts`, `orders`, `store`, `users`).
- `users` consulta pedidos directamente desde sus vistas, sin pasar por un servicio.
- Context processors globales: `category.menu_links` (variable `links`) y `carts.counter` (variable `cart_count`).
- `users/mixins.py` define los permisos. Las vistas de cuenta usan `ActiveAccountMixin`.

## Modelo de datos

```mermaid
erDiagram
    Account ||--o| UserProfile : tiene
    Category ||--o{ Product : agrupa
    Product ||--o{ Variation : ofrece
    Product ||--o{ ProductGallery : muestra
    Product ||--o{ ReviewRating : recibe
    Account ||--o{ ReviewRating : escribe
    Cart ||--o{ CartItem : "de invitado"
    Account ||--o{ CartItem : "de usuario"
    Product ||--o{ CartItem : en
    CartItem }o--o{ Variation : con
    Account ||--o{ Order : realiza
    Account ||--o{ Payment : paga
    Payment ||--o{ Order : cubre
    Order ||--o{ OrderProduct : contiene
    Product ||--o{ OrderProduct : vendido
    OrderProduct }o--o{ Variation : con
```

Puntos a tener en cuenta:

- `Account` es el usuario personalizado (`AUTH_USER_MODEL`). Inicia sesión con `email` y no usa `PermissionsMixin`.
- Un `CartItem` pertenece a un `Account` (con sesión iniciada) o a un `Cart` identificado por la clave de sesión (invitado).
- `Product.price` es un entero. Los importes de `Order` son decimales de coma flotante y `Payment.amount_paid` es texto.
- `OrderProduct.product_price` guarda el precio del momento de la compra.
- `Variation` solo admite las categorías `color` y `size`.

## Frontend

- Plantillas Django en `templates/`, con `base.html` como base.
- **Bootstrap 4.3.1** y jQuery. Usar clases de Bootstrap 4 (`ml-2`, `float-right`), no de Bootstrap 5.
- Estilos propios en `static/css/custom.css`, cargado después de `ui.css` y `bootstrap.css`.
- Los scripts pequeños van dentro de su plantilla: efectos del header en `includes/navbar.html`, entrada de cards en `home.html`.
- Las animaciones respetan `prefers-reduced-motion`.

## Configuración

`ecommerce/settings.py` lee `.env` con un cargador propio. Sus valores **sobrescriben** las variables del entorno.

| Grupo | Variables |
|---|---|
| Django | `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` |
| Base de datos | `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` |
| Mercado Pago | `MP_DEV_MODE`, `MP_PUBLIC_KEY`, `MP_ACCESS_TOKEN` |
| Correo | `EMAIL_BACKEND`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` |

Las cookies de sesión y CSRF son siempre `Secure`. El dominio de producción se declara en `CSRF_TRUSTED_ORIGINS`.

## Despliegue

```bash
git pull
pip install -r requeriments.txt
python manage.py migrate
python manage.py collectstatic --noinput
# reiniciar Gunicorn
```

`gunicorn` no está en `requeriments.txt`; se instala aparte. La configuración inicial de Nginx y Gunicorn está en el [README](../README.md).
