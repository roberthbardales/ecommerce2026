# Flujos

Ver también: [Arquitectura](ARCHITECTURE.md) y [Funcionalidades](FEATURES.md).

## Registro y activación

```mermaid
sequenceDiagram
    actor U as Usuario
    participant V as users (vistas)
    participant S as users (services)
    participant C as Correo

    U->>V: POST /users/register/
    V->>S: register_user
    S->>S: crea Account inactiva y UserProfile
    V->>S: send_activation_email
    S->>C: enlace con uid y token
    V-->>U: redirige a login
    U->>V: GET /users/activate/uid/token/
    V->>S: activate_user (si el token es válido)
    V-->>U: cuenta activa
```

Una cuenta sin activar ve "Credenciales inválidas" al intentar entrar.

## Recuperar contraseña

```mermaid
flowchart TD
    A["Ingresa su correo"] --> B{"¿Existe la cuenta?"}
    B -->|No| A
    B -->|Sí| C["Recibe un enlace"]
    C --> D{"¿Token válido?"}
    D -->|No| E["Vuelve al login"]
    D -->|Sí| F["Se guarda reset_uid en la sesión"]
    F --> G["Escribe la nueva contraseña"]
    G --> E
```

## Carrito

```mermaid
flowchart TD
    A["Agregar al carrito (POST)"] --> B["Lee color y talla del formulario"]
    B --> C{"¿Con sesión iniciada?"}
    C -->|Sí| D["CartItem ligado al usuario"]
    C -->|No| E["CartItem ligado al Cart de la sesión"]
    D --> F{"¿Misma combinación ya existe?"}
    E --> F
    F -->|Sí| G["Suma 1 a la cantidad"]
    F -->|No| H["Crea una línea nueva"]
```

## Compra y pago

```mermaid
sequenceDiagram
    actor U as Usuario
    participant W as Navegador
    participant D as Django
    participant MP as Mercado Pago

    U->>D: GET /carts/checkout/
    D-->>U: formulario de envío
    U->>D: POST /orders/place-order/
    D->>D: crea Order con is_ordered en falso
    D-->>W: página de pago

    alt Modo real
        W->>MP: datos de la tarjeta
        MP-->>W: token
    else Modo simulado
        W->>W: token ficticio
    end

    W->>D: POST /orders/payments/ (JSON)
    alt Modo real
        D->>MP: crea el cobro
        MP-->>D: id y estado
    else Modo simulado
        D->>D: id MP-SIM aprobado
    end

    alt Aprobado
        D->>D: crea Payment y marca la Order
        D->>D: pasa CartItem a OrderProduct
        D->>D: descuenta stock y vacía el carrito
        D->>D: envía el correo
        D-->>W: order_number y transID
        W->>D: GET /orders/order-complete/
    else Rechazado
        D-->>W: error 400
        W-->>U: muestra el mensaje
    end
```

Detalles importantes:

- Los datos de la tarjeta van del navegador a Mercado Pago. Django solo recibe el token.
- Cada envío del checkout crea una `Order` nueva; las no pagadas quedan en la base de datos.

## Reseñas

```mermaid
flowchart TD
    A["Ficha de producto"] --> B{"¿Con sesión iniciada?"}
    B -->|No| C["Invita a iniciar sesión"]
    B -->|Sí| D{"¿Compró el producto?"}
    D -->|"No (hoy siempre)"| E["Aviso: solo compradores"]
    D -->|Sí| F["Formulario"]
    F --> G["Crea la reseña o actualiza la anterior"]
```
