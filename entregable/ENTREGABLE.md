# DAE Semana 14 — Autenticación, carrito y pedidos

**Alumno:** Fernando Correa Huincho  
**Curso:** Desarrollo de Aplicaciones Empresariales  
**Laboratorio:** DAE Semana 14 — Carrito de compras y pedidos  
**Título del desarrollo:** Tienda Nova, comercio electrónico con Django REST Framework y React  
**Repositorio:** https://github.com/Fernando-Correa-27/DAE_Semana_14

---

## 1. Objetivo

Completar la tienda construida en el laboratorio anterior con el flujo de compra de extremo a extremo: autenticación por token, carrito persistente en el navegador, confirmación de pedidos con precios calculados en el servidor, descuento atómico de existencias y consulta de pedidos limitada al usuario autenticado. La entrega debía conservar el catálogo y las rutas heredadas, documentar las decisiones y respaldar cada requisito con evidencia visual y pruebas automatizadas.

## 2. Resumen de lo implementado

- Aplicación Django `orders` con los modelos `Order` y `OrderItem`.
- Aplicación Django `accounts` con login, logout y un adaptador de autenticación por token aislado para la futura migración a JWT.
- Endpoints `/api/auth/login/`, `/api/auth/logout/` y `/api/orders/` (lista, creación y detalle).
- Verificación de existencias y descuento de stock dentro de una transacción atómica.
- Precios y total calculados exclusivamente en el servidor; la línea guarda una copia del precio de compra.
- Panel de administración con las líneas del pedido en línea.
- Frontend con `AuthContext`, `CartContext`, almacenamiento en `localStorage`, rutas protegidas y pantallas de login, detalle, carrito y pedidos.
- Cliente Axios único con interceptor de `Authorization` y redirección ante `401`.
- CORS restringido a `http://127.0.0.1:5176`, con `Authorization` permitido en el preflight.
- 11 pruebas nuevas de backend, 71 pruebas de frontend, lint y compilación en verde.

## 3. Estructura de la entrega

```text
DAE_Semana_14/
├── backend/
│   ├── accounts/        login, logout y autenticación por token
│   ├── orders/          pedidos, líneas, servicios y control de stock
│   ├── catalog/         categorías y productos
│   ├── config/          settings, urls, CORS, CSP y esquema OpenAPI
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── contexts/    AuthContext y CartContext
│       ├── hooks/       useAuth, useCart, useProduct, useProducts
│       ├── pages/       LoginPage, ProductDetailPage, CartPage, OrdersPage
│       ├── services/    apiClient, authService, orderService
│       └── utils/       authStorage, cartStorage, apiError
├── entregable/
│   ├── capturas/        evidencia visual numerada
│   └── ENTREGABLE.md
└── README.md
```

![Estructura del proyecto](capturas/18-estructura-proyecto.png)

## 4. Modelo de datos

| Modelo | Campos principales | Propósito |
|---|---|---|
| `Order` | `user`, `created_at`, `status`, `total` | Cabecera del pedido; el total queda congelado al confirmar. |
| `OrderItem` | `order`, `product`, `quantity`, `unit_price` | Línea del pedido; guarda el precio unitario del momento de la compra. |
| `Product` | `price`, `stock`, … | Catálogo; el stock tiene una restricción `CHECK (stock >= 0)`. |

Reglas relevantes:

- Un producto no puede repetirse en el mismo pedido (`UniqueConstraint`).
- `quantity` debe ser mayor o igual a 1.
- `unit_price` y `total` usan `DecimalField`, no `float`.
- `OrderItem.product` usa `on_delete=PROTECT`: no se puede borrar un producto que ya forma parte de un pedido.
- La restricción `product_stock_non_negative` impide que una escritura defectuosa deje stock negativo.

## 5. Autenticación y sesión

### 5.1 Servidor

`POST /api/auth/login/` valida las credenciales con `authenticate()`. Si son correctas, obtiene o crea el token y responde:

```json
{
  "user": { "id": 4, "username": "usuario_a", "first_name": "", "last_name": "" },
  "token": "<token>"
}
```

Si las credenciales fallan, responde `401` con un mensaje genérico («Credenciales inválidas.») que no revela si el usuario existe. `POST /api/auth/logout/` elimina el token presentado para que no pueda reutilizarse.

El adaptador `accounts/authentication.py` extiende `TokenAuthentication` y es el único punto que conoce el esquema. Toda la configuración de DRF apunta a esa clase, de modo que el cambio a JWT se concentra en un módulo.

### 5.2 Cliente

- `authStorage.js` lee, guarda y limpia la sesión en `localStorage`, descartando cualquier valor corrupto.
- `AuthContext` restaura la sesión en el primer render y expone `user`, `token`, `isAuthenticated`, `login` y `logout`.
- `apiClient.js` añade la cabecera `Authorization: Token <token>` en cada petición.
- Ante un `401` que no sea del propio login, el interceptor limpia la sesión y redirige a `/login?next=...`.
- `RequireAuth` protege `/orders` en el cliente; la API vuelve a exigir autenticación en el servidor.

### 5.3 Evidencia

**Login correcto desde el contrato REST (contraseña, token y CSRF enmascarados):**

![Login correcto](capturas/03-rest-login-exito.png)

**Login rechazado desde el contrato REST:**

![Login incorrecto](capturas/04-rest-login-error.png)

**Pedidos sin token: `401`:**

![401 sin token](capturas/05-rest-401-sin-token.png)

**Error de credenciales en la interfaz:**

![Error de login en la interfaz](capturas/06-ui-login-error.png)

## 6. Carrito persistente

El carrito es estado de cliente porque todavía no es una compra: mientras el usuario navega, el servidor no debe reservar existencias de un carrito abandonado.

- `CartContext` mantiene una sola lista de líneas para toda la aplicación.
- Cada línea guarda `id`, `name`, `price`, `stock`, `quantity`, `image` y `categoryName`.
- `cartStorage.js` valida el contenido y limita cada cantidad al stock conocido; un dato corrupto se descarta.
- La cabecera muestra el contador total de unidades.
- El catálogo permite agregar sin salir de la página; el detalle permite elegir cantidad.
- Al recargar, el carrito se restaura desde `localStorage`.

## 7. Confirmación del pedido y control de stock

El cliente envía únicamente identificadores y cantidades:

```json
{ "items": [{ "product_id": 4, "quantity": 1 }] }
```

El servicio del servidor ejecuta, dentro de `transaction.atomic()`:

1. Bloquea la fila del producto con `select_for_update()`.
2. Compara la cantidad pedida con el stock disponible.
3. Descuenta con un `UPDATE` condicional (`stock__gte=quantity`).
4. Crea la línea con el precio actual del producto.
5. Suma el total y guarda el pedido.

Si cualquier línea falla, la transacción completa se revierte: no se crea el pedido ni se descuenta stock de las líneas anteriores.

### 7.1 Justificación del descuento de stock

El descuento se realiza **al confirmar el pedido**, no al agregar al carrito, por estas razones:

- **El carrito es tentativo.** Reservar stock al agregar bloquearía unidades para usuarios que nunca terminan la compra. Descontar al confirmar mantiene la disponibilidad real para quien sí compra.
- **La operación debe ser atómica.** El pedido, sus líneas y el descuento ocurren en una sola transacción. Si una línea no alcanza, se revierte todo y la base queda consistente.
- **La condición protege la última unidad.** Dos usuarios pueden leer el mismo stock y competir por él. El `UPDATE ... WHERE stock >= quantity` garantiza que solo una operación gane; la otra recibe `409` y no descuenta nada. Esto se verificó con dos contextos: `usuario_a` obtuvo `201` y `usuario_b` recibió `409` con `available: 0`.
- **SQLite no bloquea filas de verdad.** `select_for_update()` se acepta, pero el bloqueo real lo aporta la condición del `UPDATE`. En PostgreSQL se suman ambos mecanismos.
- **La restricción de base de datos es la última barrera.** Aunque un error de código intentara dejar el stock negativo, `CHECK (stock >= 0)` lo impide.
- **El precio no viaja desde el cliente.** Aunque un cliente manipule el cuerpo y envíe `unit_price`, el serializador de entrada solo acepta `product_id` y `quantity`; el servidor usa `product.price`. La prueba automatizada envía `unit_price: "0.01"` y el pedido se crea con `25.50`.
- **El precio se congela en la línea.** Si el producto cambia de precio más adelante, el pedido histórico conserva el valor con el que se compró.

## 8. Rutas protegidas y aislamiento

- `/orders` exige sesión en el cliente mediante `RequireAuth`.
- `OrderViewSet` usa `IsAuthenticated` y filtra el queryset por `request.user`.
- `GET /api/orders/{id}/` de un pedido ajeno responde `404`, no `403`, para no revelar la existencia del recurso.
- El carrito y el catálogo son públicos; la confirmación requiere sesión.
- El estado de la sesión y del carrito se separa: cerrar sesión no borra el carrito, pero confirmar sí lo vacía tras el `201`.

## 9. Separación servidor / cliente

| Necesidad | Servidor | Cliente |
|---|---|---|
| Login | `LoginView`: `authenticate()` + `Token.objects.get_or_create()` | `LoginPage`, `AuthContext`, `authStorage`, `authService` |
| Autorización por petición | `TokenAuthentication` y `IsAuthenticated` | Interceptor de `apiClient` que añade `Authorization` |
| Catálogo | `ProductViewSet`, `ProductSerializer`, paginación | `productService`, `useProducts`, `CatalogPage`, `ProductCard` |
| Carrito | Sin estado en el servidor | `CartContext`, `cartStorage`, contador de la cabecera |
| Confirmar pedido | `OrderViewSet.create` + `create_order` atómico | `CartPage`, `orderService.create` |
| Historial | `OrderViewSet.get_queryset` filtrado por usuario | `OrdersPage`, `orderService.list` |
| Protección de pantalla | `IsAuthenticated` en la API | `RequireAuth` y redirección ante `401` |
| Stock | `select_for_update`, `UPDATE` condicional y `CheckConstraint` | Muestra el `409` del servidor y conserva el carrito |
| Administración | `OrderAdmin` con `OrderItemInline` | — |

## 10. Casos de prueba

| N.º | Caso | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| 1 | Login correcto | `POST /api/auth/login/` con credenciales válidas | `200`, usuario público y token | Correcto |
| 2 | Login incorrecto | Contraseña errónea | `401` y mensaje genérico | Correcto |
| 3 | Acceso sin token | `GET /api/orders/` sin cabecera | `401` con `WWW-Authenticate: Token` | Correcto |
| 4 | Carrito persistente | Agregar, recargar, abrir `/cart` | La línea sigue presente y el contador se mantiene | Correcto |
| 5 | Ruta protegida | Abrir `/orders` sin sesión | Redirección a `/login` | Correcto |
| 6 | Confirmar pedido | Confirmar desde el carrito | `201`, carrito vacío y pedido visible | Correcto |
| 7 | Precio manipulado | Enviar `unit_price` distinto | El servidor usa el precio real | Correcto |
| 8 | Stock descontado | Comparar stock antes y después | Disminuye exactamente la cantidad comprada | Correcto |
| 9 | Pedido sin stock | Pedir más unidades que las disponibles | `409` y stock intacto | Correcto |
| 10 | Última unidad | Dos usuarios compiten por la última unidad | Uno recibe `201`; el otro `409` | Correcto |
| 11 | Carrito tras `409` | Confirmar en la interfaz sin stock | Error visible y carrito conservado | Correcto |
| 12 | Aislamiento | Consultar pedidos con dos cuentas | Cada una ve solo los suyos | Correcto |
| 13 | Pedido ajeno | `GET /api/orders/{id}/` de otro usuario | `404` | Correcto |
| 14 | Admin | Abrir un pedido en el panel | Cabecera y líneas en línea | Correcto |
| 15 | Pruebas backend | `python manage.py test` | Todo en verde | 391 OK |
| 16 | Pruebas frontend | `npm test` | Todo en verde | 71 OK |
| 17 | Lint y build | `npm run lint`, `npm run build` | Sin errores | Correcto |

## 11. Capturas

### 11.1 Administración

**Usuarios de prueba (`usuario_a`, `usuario_b`, `admin`); no se muestran contraseñas:**

![Usuarios de prueba](capturas/01-admin-usuarios-prueba.png)

**Pedido #2 en el admin, con la línea de `Auriculares Nova` en línea:**

![Pedido con líneas en el admin](capturas/02-admin-pedido-lineas.png)

**Stock después de las compras: `Auriculares Nova` bajó de 8 a 7 y `Botella Térmica Flow` de 10 a 9:**

![Stock reducido](capturas/12-admin-stock-reducido.png)

### 11.2 Autenticación

Las capturas `03-rest-login-exito.png`, `04-rest-login-error.png`, `05-rest-401-sin-token.png` y `06-ui-login-error.png` se muestran en la sección 5.3. En la primera, la contraseña, el token de autenticación y el token CSRF aparecen enmascarados.

### 11.3 Compra en la interfaz

**Catálogo con una unidad agregada al carrito (contador de la cabecera en 1):**

![Catálogo con carrito](capturas/07-ui-catalogo-carrito.png)

**Detalle del producto con precio, existencias y cantidad:**

![Detalle del producto](capturas/08-ui-detalle-producto.png)

**Carrito después de recargar el navegador: la línea se restauró desde `localStorage`:**

![Carrito tras recargar](capturas/09-ui-carrito-reload.png)

**Pedido confirmado: mensaje de éxito, total del servidor y carrito vacío:**

![Pedido confirmado](capturas/10-ui-pedido-confirmado.png)

### 11.4 Pedidos desde el contrato REST

**Pedido creado desde Swagger: `201`, total `59.90` y token enmascarado:**

![Pedido creado por API](capturas/11-rest-pedido-creado.png)

**Última unidad comprada por `usuario_a`: `201`, `Lámpara Lumen`, total `89.90`:**

![Última unidad 201](capturas/13-rest-ultima-unidad-201.png)

**El mismo pedido intentado por `usuario_b`: `409`, `available: 0` y token enmascarado:**

![Última unidad 409](capturas/15-rest-ultima-unidad-409.png)

### 11.5 Concurrencia y aislamiento

**La interfaz de `usuario_b` muestra el `409` y conserva el carrito:**

![Carrito conservado tras 409](capturas/14-ui-ultima-unidad-409.png)

**`usuario_a` ve sus tres pedidos:**

![Pedidos de usuario_a](capturas/16-ui-pedidos-usuario-a.png)

**`usuario_b` ve únicamente su pedido #4, no los de `usuario_a`:**

![Pedidos de usuario_b](capturas/17-ui-pedidos-usuario-b.png)

### 11.6 Estructura

La captura `18-estructura-proyecto.png` se muestra en la sección 3.

## 12. Pruebas automatizadas y comandos

```powershell
# Backend: 391 pruebas
cd backend
.\.venv\Scripts\python.exe manage.py test

# Pruebas nuevas de autenticación y pedidos
.\.venv\Scripts\python.exe manage.py test accounts orders -v 1

# Frontend: 71 pruebas, lint y build
cd frontend
npm run lint
npm test
npm run build
```

Resultados:

- `manage.py test`: **391 pruebas OK**.
- `manage.py test accounts orders`: **11 pruebas OK**.
- `npm test`: **71 pruebas OK** en 14 archivos.
- `npm run lint`: sin errores ni advertencias.
- `npm run build`: compilación correcta.
- Preflight CORS: `200`, `Access-Control-Allow-Origin: http://127.0.0.1:5176` y `Authorization` presente en `Access-Control-Allow-Headers`.

## 13. Decisiones

- Se usaron los puertos **8001** (Django) y **5176** (Vite) porque los puertos por defecto estaban ocupados por otros proyectos locales; el origen exacto se declaró en `CORS_ALLOWED_ORIGINS`.
- El token se guarda en `localStorage` y se envía por cabecera, no por cookie; `CORS_ALLOW_CREDENTIALS` queda en `False`.
- La autenticación se encapsuló en `accounts/authentication.py` para que el cambio a JWT del siguiente laboratorio no toque las vistas.
- Se mantuvo el catálogo y las rutas heredadas; la tienda se rotuló como **Tienda Nova** sin eliminar los exámenes ni la cartelera.
- El total se guarda en `Order` y el precio unitario en `OrderItem` para conservar el histórico aunque cambie el producto.
- Se usó Swagger UI como cliente REST de evidencia; su CSP se ajustó para permitir los recursos del CDN y se mantuvo `frame-ancestors 'none'`.
- Las capturas se generaron con Playwright y un enmascarado previo de contraseñas, tokens y CSRF.

## 14. Pendientes

- Migrar de token a JWT en el siguiente laboratorio; el punto de cambio ya está aislado.
- Añadir pruebas de componente e integración para las pantallas de login, carrito y pedidos.
- Valorar un endpoint de reserva temporal de stock si el negocio necesitara bloquear unidades durante el checkout.
- Ocultar las acciones de administración del catálogo a los usuarios que no son personal.

## 15. Conclusiones

### Conclusión 1

El flujo de compra quedó completo y verificado de extremo a extremo. La autenticación por token, el carrito persistente y la confirmación de pedidos funcionan contra la API real; las capturas muestran el login correcto e incorrecto, el `401` sin token, la restauración del carrito tras recargar y el pedido confirmado con el total calculado por el servidor. La separación entre el estado tentativo del carrito y el pedido confirmado evita reservar existencias de compras que nunca se completan.

### Conclusión 2

El control de stock es la parte más delicada y se resolvió con una transacción atómica, un `UPDATE` condicional y una restricción de base de datos. La prueba de la última unidad lo demuestra: `usuario_a` obtuvo `201` y `usuario_b` recibió `409` con `available: 0`, sin que el stock quedara negativo ni se creara un pedido inconsistente. Además, el servidor ignora cualquier precio enviado por el cliente y conserva el precio de compra en cada línea, lo que protege la integridad económica del pedido.

### Conclusión 3

La seguridad se apoyó en capas complementarias: token en cabecera, `IsAuthenticated` en la API, filtrado por usuario, rutas protegidas en React, CORS exacto y enmascarado de credenciales en la evidencia. Las 391 pruebas de backend, las 71 de frontend, el lint y la compilación en verde respaldan el resultado. El siguiente paso natural es sustituir el token por JWT y ampliar la cobertura de pruebas de interfaz, sin rehacer la arquitectura porque el punto de cambio ya está aislado.
