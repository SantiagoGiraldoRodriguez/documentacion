---
id: rutas-api
title: Referencia de Rutas API
sidebar_position: 10
---

# Referencia de Rutas API

Documento de referencia con las **12 rutas de módulos** del backend, generado a partir del código fuente real (`app.js` y `routes/`). Usado como guion para el video de demostración del backend.

**Base URL producción:** `https://modamagica-backend.onrender.com`
**Base local:** `http://localhost:3000`

## 1. Auth — Autenticación y Autorización

Rutas dedicadas a inicio de sesión, registro y tokens específicos de autenticación.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/auth/login` | Login de Admin/Superadmin (rol 1 o 2) |
| POST | `/api/auth/login-cliente` | Login de cliente de tienda (rol 3) |
| POST | `/api/auth/register` | Registrar nuevo cliente (queda inactivo hasta verificar) |
| POST | `/api/auth/verify` | Verificar cuenta con código de 6 dígitos |
| POST | `/api/auth/resend-code` | Reenviar código de verificación |
| POST | `/api/auth/recovery-request` | Recuperar contraseña — paso 1 (solicitar código) |
| POST | `/api/auth/recovery-verify` | Recuperar contraseña — paso 2 (verificar código) |
| POST | `/api/auth/recovery-reset` | Recuperar contraseña — paso 3 (nueva contraseña) |
| GET | `/api/auth/users` 🔒 Admin | Listar todos los usuarios |
| PUT | `/api/auth/update-role` 🔒 Admin | Cambiar rol de un usuario |

:::info Nota
No existen `/logout` ni `/profile` o `/me` — la sesión se maneja solo por expiración del JWT en el frontend.
:::

## 2. Pagos — Pasarela Mercado Pago

Endpoints para la pasarela de pago Mercado Pago (Checkout Pro).

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/pagos/crear-preferencia` | Crea la preferencia de pago a partir de un `id_pedido` |
| POST | `/api/pagos/webhook` | Recibe notificaciones automáticas de Mercado Pago (aprobado / pendiente / rechazado) |

:::info Nota
El endpoint real es `crear-preferencia`, no `checkout` ni `create-payment-intent` (eso es de Stripe). No existe `GET /api/pagos/:id` — el estado del pago se consulta vía `GET /api/pedidos/:id` (campo `estado_pago`).
:::

## 3. Reservas — Apartado Temporal de Stock

Bloqueo de stock por 15 minutos mientras el producto está en el carrito, para evitar sobreventa.

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/reservas/disponibilidad` | Consulta stock real vs. reservado por otras sesiones |
| POST | `/api/reservas` | Crea o renueva una reserva (session_id + variante + cantidad) |
| DELETE | `/api/reservas` | Libera una reserva puntual (quitar del carrito) |
| DELETE | `/api/reservas/sesion` | Libera todas las reservas de una sesión (confirmar compra / vaciar carrito) |

:::info Nota
No hay `GET /api/reservas` ni `GET /api/reservas/:id` — el modelo no usa ID individual consultable, se identifica por `session_id + variante`. Tampoco hay `PUT .../cancel`; cancelar es un `DELETE`.
:::

## 4. Descuentos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/descuentos/productos-activos` | Productos disponibles para aplicar un descuento |
| POST | `/api/descuentos/aplicar` | Validar y aplicar un código en el checkout |
| GET | `/api/descuentos` | Listar todos |
| GET | `/api/descuentos/:id` | Detalle |
| POST | `/api/descuentos` | Crear (Admin) |
| PUT | `/api/descuentos/:id` | Editar |
| DELETE | `/api/descuentos/:id` | Eliminar |

## 5. Pedidos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/pedidos` | Todos los pedidos |
| GET | `/api/pedidos/clientes` | Listado de clientes |
| GET | `/api/pedidos/productos` | Productos disponibles para pedido |
| GET | `/api/pedidos/descuento/:codigo` | Validar código de descuento |
| GET | `/api/pedidos/cliente/:id_usuario` | Pedidos de un cliente específico |
| GET | `/api/pedidos/:id` | Detalle de un pedido |
| POST | `/api/pedidos` | Crear pedido (procesa el carrito) |
| PUT | `/api/pedidos/:id/estado` | Cambiar estado del pedido |
| DELETE | `/api/pedidos/:id` | Eliminar pedido |

## 6. Productos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/productos/tienda` | Catálogo público (storefront) |
| GET | `/api/productos` | Todos los productos (Admin) |
| GET | `/api/productos/:id` | Detalle de un producto |
| POST | `/api/productos` | Crear producto (Admin) |
| PUT | `/api/productos/:id` | Editar información, stock o precio |
| DELETE | `/api/productos/:id` | Eliminar producto |

## 7. Usuarios

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/usuarios` | Listar todos (Admin) |
| GET | `/api/usuarios/:id` | Ver perfil de un usuario |
| POST | `/api/usuarios` | Crear usuario |
| PUT | `/api/usuarios/:id/perfil-tienda` | Actualizar perfil de tienda (cliente) |
| PUT | `/api/usuarios/:id` | Actualizar datos (dirección, teléfono, rol) |
| DELETE | `/api/usuarios/:id` | Eliminar / suspender cuenta |

## 8. Categorías

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/categorias` | Listar todas las categorías |
| GET | `/api/categorias/:id` | Detalle de una categoría |
| POST | `/api/categorias` | Crear categoría (Admin) |
| PUT | `/api/categorias/:id` | Renombrar o modificar |
| DELETE | `/api/categorias/:id` | Eliminar (bloqueado si tiene productos asociados) |

:::info Nota
No existe `GET /api/categorias/:id/productos` — para filtrar productos por categoría se usa el listado general de `/api/productos` con el filtro correspondiente.
:::

## 9. Colores

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/colores` | Listar colores |
| POST | `/api/colores` | Crear color |
| PUT | `/api/colores/:id` | Editar color |
| DELETE | `/api/colores/:id` | Eliminar color |

## 10. Tallas

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/tallas` | Listar tallas |
| POST | `/api/tallas` | Crear talla |
| PUT | `/api/tallas/:id` | Editar talla |
| DELETE | `/api/tallas/:id` | Eliminar talla |

## 11. Imágenes

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/imagenes/:id_producto` | Imágenes de un producto |
| POST | `/api/imagenes/:id_producto` | Subir imágenes (multipart) |
| PUT | `/api/imagenes/principal/:id_imagen` | Marcar imagen como principal |
| DELETE | `/api/imagenes/:id_imagen` | Eliminar imagen |

## 12. Recovery (link por email)

Flujo alternativo de recuperación de contraseña vía link con token UUID (independiente del flujo de código de Auth).

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/recovery/solicitar` | Enviar correo de recuperación con link |
| POST | `/api/recovery/nueva-password` | Guardar nueva contraseña usando el token del link |
