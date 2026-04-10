# Dosw_SportLife

Proyecto desarrollado por la empresa **DOSW** como MVP de SportLife, una tienda virtual de productos deportivos. Cubre el flujo completo: registro, catálogo, carrito y pago.

---

## Tabla de Contenidos

1. [Matriz de Trazabilidad](#1-matriz-de-trazabilidad)
2. [Definición de Funcionalidades REST](#2-definición-de-funcionalidades-rest)
3. [Diagrama de Componentes General](#3-diagrama-de-componentes-general)
4. [Diagrama de Componentes Específico](#4-diagrama-de-componentes-específico)
5. [Diagrama de Clases y Patrones](#5-diagrama-de-clases-y-patrones)
6. [Diagramas de Base de Datos](#6-diagramas-de-base-de-datos)
7. [Seguridad](#7-seguridad)
8. [Roles y Permisos](#8-roles-y-permisos)
9. [TLS/SSL en API REST](#9-tlsssl-en-api-rest)
10. [CORS en API REST](#10-cors-en-api-rest)
11. [Diseño de Pantallas (Figma)](#11-diseño-de-pantallas-figma)

---

## 1. Matriz de Trazabilidad

| ID | Funcionalidad | Prioridad | Bloquea a | Depende de | Módulo |
|----|--------------|-----------|-----------|------------|--------|
| F-01 | Registro de usuario | Alta | F-02, F-03 | - | Usuarios |
| F-02 | Login / Autenticación | Alta | F-03, F-04, F-05, F-06, F-07 | F-01 | Usuarios |
| F-03 | Listar productos | Alta | F-04 | F-02 | Productos |
| F-04 | Ver detalle de producto | Media | F-05 | F-03 | Productos |
| F-05 | Agregar producto al carrito | Alta | F-06, F-07 | F-02, F-04 | Carrito |
| F-06 | Ver resumen del carrito | Media | F-07 | F-05 | Carrito |
| F-07 | Procesar pago / Checkout | Alta | - | F-05, F-06 | Pagos |
| F-08 | Crear producto (admin) | Media | F-03 | F-02 | Productos |
| F-09 | Actualizar producto (admin) | Baja | - | F-08 | Productos |
| F-10 | Eliminar/Desactivar producto (admin) | Baja | - | F-08 | Productos |

**Leyenda de prioridad:** Alta = bloquea el flujo principal · Media = necesaria para experiencia completa · Baja = operaciones de mantenimiento

---

## 2. Definición de Funcionalidades REST

---

### F-01 — Registro de Usuario

| Campo | Valor |
|-------|-----|
| **Verbo HTTP** | `POST` |
| **Endpoint** | `/api/v1/auth/register` |
| **Idempotente** | No |
| **Razón técnica** | Cada llamada crea un nuevo recurso en base de datos. Múltiples requests con el mismo email deben retornar error, no el mismo resultado. |

**Request Body:**
```json
{
  "name": "string (obligatorio, min 2 chars)",
  "email": "string (obligatorio, formato email)",
  "password": "string (obligatorio, min 8 chars)"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "name": "Juan Pérez",
  "email": "juan@email.com",
  "createdAt": "2025-04-10T12:00:00Z"
}
```

**Validaciones input:** nombre no vacío, email con formato válido, contraseña mínimo 8 caracteres con al menos 1 número.  
**Validaciones negocio:** el email no debe estar registrado previamente.

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | 201 Created | Usuario registrado exitosamente |
| Email ya existe | 409 Conflict | El correo ya está registrado |
| Datos inválidos | 400 Bad Request| Campo [campo] inválido |
| Error servidor | 500 Internal Server Error | Error interno del servidor |

---

### F-02 — Login / Autenticación

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `POST` |
| **Endpoint** | `/api/v1/auth/login` |
| **Idempotente** |  No |
| **Razón técnica** | Genera un token nuevo en cada llamada, aunque las credenciales sean las mismas. |

**Request Body:**
```json
{
  "email": "string (obligatorio)",
  "password": "string (obligatorio)"
}
```

**Response 200:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "userId": "uuid",
  "expiresIn": 86400
}
```

**Validaciones input:** email y password no vacíos, email con formato válido.  
**Validaciones negocio:** las credenciales deben coincidir con un usuario registrado y activo.

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `200 OK` | — |
| Credenciales incorrectas | `401 Unauthorized` | Credenciales inválidas |
| Datos inválidos | `400 Bad Request` | El campo email es obligatorio |

---

### F-03 — Listar Productos

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `GET` |
| **Endpoint** | `/api/v1/products?category={cat}&name={name}&page={page}&size={size}` |
| **Idempotente** |  Sí |
| **Razón técnica** | GET nunca modifica estado del servidor. Múltiples llamadas iguales retornan el mismo resultado. |

**Query Params (opcionales):** `category` (String), `name` (String), `page` (int, default 0), `size` (int, default 10)  
**Headers:** `Authorization: Bearer {token}`

**Response 200:**
```json
{
  "content": [
    {
      "id": "uuid",
      "name": "Camiseta Running Pro",
      "category": "running",
      "price": 89900,
      "stock": 15,
      "status": "ACTIVE",
      "images": ["url1", "url2"]
    }
  ],
  "totalElements": 50,
  "totalPages": 5,
  "currentPage": 0
}
```

**Validaciones negocio:** solo devolver productos con status `ACTIVE`.

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `200 OK` | — |
| Sin autenticación | `401 Unauthorized` | Token requerido |
| Error servidor | `500 Internal Server Error` | Error al consultar productos |

---

### F-04 — Ver Detalle de Producto

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `GET` |
| **Endpoint** | `/api/v1/products/{id}` |
| **Idempotente** |  Sí |
| **Razón técnica** | Solo lectura, no altera estado del servidor. |

**Path Param:** `id` (UUID, obligatorio)

**Response 200:**
```json
{
  "id": "uuid",
  "name": "Camiseta Running Pro",
  "description": "Camiseta técnica transpirable",
  "category": "running",
  "price": 89900,
  "stock": 15,
  "status": "ACTIVE",
  "images": ["url1", "url2"]
}
```

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `200 OK` | — |
| Producto no encontrado | `404 Not Found` | Producto no encontrado |
| Producto inactivo | `404 Not Found` | Producto no disponible |

---

### F-05 — Agregar Producto al Carrito

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `POST` |
| **Endpoint** | `/api/v1/cart/items` |
| **Idempotente** |  No |
| **Razón técnica** | Cada llamada puede acumular cantidades o crear nuevas entradas en el carrito. |

**Request Body:**
```json
{
  "productId": "uuid (obligatorio)",
  "quantity": "integer (obligatorio, min 1)"
}
```

**Response 200:**
```json
{
  "cartId": "uuid",
  "items": [
    {
      "productId": "uuid",
      "productName": "Camiseta Running Pro",
      "quantity": 2,
      "unitPrice": 89900,
      "subtotal": 179800
    }
  ],
  "total": 179800
}
```

**Validaciones negocio:** verificar que el stock disponible sea mayor o igual a la cantidad solicitada. El producto debe estar activo.

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `200 OK` | Producto agregado al carrito |
| Sin stock | `422 Unprocessable Entity` | Stock insuficiente para el producto |
| Producto inactivo | `404 Not Found` | Producto no disponible |

---

### F-06 — Ver Resumen del Carrito

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `GET` |
| **Endpoint** | `/api/v1/cart` |
| **Idempotente** |  Sí |
| **Razón técnica** | Solo lectura del estado actual del carrito. |

**Response 200:**
```json
{
  "cartId": "uuid",
  "userId": "uuid",
  "items": [
    {
      "productId": "uuid",
      "productName": "Camiseta Running Pro",
      "quantity": 2,
      "unitPrice": 89900,
      "subtotal": 179800
    }
  ],
  "totalItems": 2,
  "total": 179800
}
```

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `200 OK` | — |
| Carrito vacío | `200 OK` | `{ "items": [], "total": 0 }` |
| Sin autenticación | `401 Unauthorized` | Token requerido |

---

### F-07 — Procesar Pago / Checkout

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `POST` |
| **Endpoint** | `/api/v1/orders/checkout` |
| **Idempotente** |  No |
| **Razón técnica** | Genera una orden, cobra al usuario, actualiza stock. No se puede repetir con el mismo efecto. |

**Request Body:**
```json
{
  "paymentMethod": "string (obligatorio: CARD, PSE, CASH)",
  "paymentDetails": {
    "cardNumber": "string (opcional según método)",
    "cardHolder": "string",
    "expiryDate": "string",
    "cvv": "string"
  }
}
```

**Response 200 — Pago aprobado:**
```json
{
  "orderId": "uuid",
  "transactionId": "TXN-2025-ABC123",
  "status": "PAID",
  "total": 179800,
  "items": [],
  "createdAt": "2025-04-10T14:30:00Z",
  "message": "Pago realizado exitosamente"
}
```

**Response 200 — Pago rechazado:**
```json
{
  "orderId": "uuid",
  "status": "REJECTED",
  "message": "El pago fue rechazado. Por favor intente con otro método.",
  "retryAllowed": true
}
```

**Validaciones negocio:** carrito no vacío, re-validar stock al momento del pago, método de pago válido.

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path (aprobado) | `200 OK` | Pago realizado exitosamente |
| Pago rechazado | `200 OK` | El pago fue rechazado |
| Carrito vacío | `422 Unprocessable Entity` | El carrito está vacío |
| Stock insuficiente al pagar | `409 Conflict` | Stock insuficiente para [producto] |

---

### F-08 — Crear Producto (Admin)

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `POST` |
| **Endpoint** | `/api/v1/products` |
| **Idempotente** |  No |
| **Razón técnica** | Crea un nuevo recurso cada vez. |

**Request Body:**
```json
{
  "name": "string (obligatorio)",
  "description": "string (obligatorio)",
  "category": "string (obligatorio: running, gym, cycling)",
  "price": "number (obligatorio, > 0)",
  "stock": "integer (obligatorio, >= 0)",
  "images": ["string (opcional)"],
  "status": "string (opcional, default: ACTIVE)"
}
```

| Escenario | Código | Mensaje |
|-----------|--------|---------|
| Happy Path | `201 Created` | Producto creado |
| Sin permisos | `403 Forbidden` | Acceso denegado |
| Datos inválidos | `400 Bad Request` | Campo [campo] inválido |

---

### F-09 — Actualizar Producto (Admin)

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `PUT` |
| **Endpoint** | `/api/v1/products/{id}` |
| **Idempotente** |  Sí |
| **Razón técnica** | PUT reemplaza el recurso completo. Múltiples llamadas con el mismo body producen el mismo estado. |

---

### F-10 — Desactivar Producto (Admin)

| Campo | Valor |
|-------|------|
| **Verbo HTTP** | `PATCH` |
| **Endpoint** | `/api/v1/products/{id}/status` |
| **Idempotente** |  Sí |
| **Razón técnica** | Cambiar el estado a INACTIVE múltiples veces produce el mismo resultado final. |

---

## 3. Diagrama de Componentes General

![ComponentesGeneral.png](images/ComponentesGeneral.png)


El sistema tiene tres capas principales:

- **Frontend / Cliente:** Aplicación web que consume la API REST.
- **Backend — SportLife API:** Aplicación Spring Boot que expone los servicios REST. Contiene los módulos de Usuarios, Productos, Carrito y Pagos.
- **Capa de Persistencia:** PostgreSQL para datos relacionales (usuarios, órdenes) y MongoDB para el catálogo de productos y carrito.

---

## 4. Diagrama de Componentes Específico

![ComponentesEspecifico.png](images/ComponentesEspecifico.png)

Cada módulo del backend sigue la arquitectura MVC:

Los módulos se comunican internamente: Carrito usa ProductService para validar stock; Pago usa CartService y OrderService.

---

## 5. Diagrama de Clases y Patrones

### Patrones implementados

| Patrón | Dónde se aplica | Por qué es necesario |
|--------|----------------|----------------------|
| **Builder** | `Order`, `Cart` | Objetos con muchos campos opcionales. Evita constructores telescópicos. |
| **Strategy** | `PaymentStrategy` | Permite intercambiar algoritmos de pago (CARD, PSE, CASH) sin modificar el código cliente. Abierto/Cerrado. |

---

## 6. Diagramas de Base de Datos

### 6a. Modelo Relacional (PostgreSQL)

![ER-Relacional.png](images/ER-Relacional.png)

**Tablas principales:**

- `users (id, name, email, password_hash, role, created_at, active)`
- `orders (id, user_id FK, status, total, transaction_id, created_at)`
- `order_items (id, order_id FK, product_id, product_name, quantity, unit_price, subtotal)`



### 6b. Modelo No Relacional (MongoDB)

![ER-NoRelacional.png](images/ER-NoRelacional.png)

**Colecciones:**

**products:**
```json
{
  "_id": "ObjectId",
  "name": "string",
  "description": "string",
  "category": "string",
  "price": "number",
  "stock": "number",
  "images": ["string"],
  "status": "ACTIVE | INACTIVE",
  "createdAt": "Date"
}
```

**carts:**
```json
{
  "_id": "ObjectId",
  "userId": "string",
  "items": [
    {
      "productId": "string",
      "productName": "string",
      "quantity": "number",
      "unitPrice": "number",
      "subtotal": "number"
    }
  ],
  "total": "number",
  "updatedAt": "Date"
}
```

**¿Por qué esta distribución?** PostgreSQL para usuarios y órdenes porque necesitan relaciones fuertes, integridad referencial y transacciones ACID. MongoDB para productos y carrito porque son documentos flexibles, el catálogo puede tener atributos variables por categoría y el carrito es de escritura/lectura intensiva.

---

## 7. Seguridad

Se recomienda implementar **JWT (JSON Web Tokens)** con Spring Security.

**Flujo:**
1. El usuario hace login y recibe un token JWT firmado con clave secreta.
2. Cada request protegido incluye el token en el header: `Authorization: Bearer <token>`.
3. Un filtro (`JwtAuthFilter`) valida el token antes de llegar al controller.

**Ventajas:**
- **Sin estado (stateless):** el servidor no guarda sesiones, lo que facilita el escalado horizontal.
- **Expiración configurable:** tokens con tiempo de vida corto reducen el riesgo ante robo.
- **Información embebida:** el token puede cargar el rol del usuario sin consultar la DB en cada request.
- **Estándar abierto:** compatible con cualquier cliente (web, móvil, microservicios).

También se recomienda:
- **BCrypt** para hashear contraseñas.
- **Rate limiting** para prevenir ataques de fuerza bruta en `/auth/login`.
- **Validación de inputs** con Bean Validation (`@Valid`, `@NotBlank`, etc.) para prevenir inyecciones.

---

## 8. Roles y Permisos

| Rol | Descripción | Funcionalidades permitidas |
|-----|------------|---------------------------|
| **ADMIN** | Gestiona el catálogo | Crear producto (F-08), Actualizar producto (F-09), Desactivar producto (F-10), Listar productos (F-03), Ver producto (F-04) |
| **USER** | Cliente de la tienda | Registro (F-01), Login (F-02), Listar productos (F-03), Ver producto (F-04), Agregar al carrito (F-05), Ver carrito (F-06), Checkout (F-07) |

Los roles se almacenan en la tabla `users` y se incluyen en el payload del JWT para su verificación en cada endpoint con `@PreAuthorize("hasRole('ADMIN')")`.

---

## 9. TLS/SSL en API REST

**¿Cómo se implementa en Spring Boot?**

1. Se genera o adquiere un certificado SSL (autofirmado para dev, de una CA como Let's Encrypt para producción).
2. Se convierte a formato `PKCS12` o `JKS` y se coloca en `src/main/resources`.
3. En `application.yaml` se configura:

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: ${SSL_KEYSTORE_PASSWORD}
    key-store-type: PKCS12
    key-alias: sportlife
```

4. Opcionalmente se redirige el tráfico HTTP al puerto HTTPS.

**Ventajas:**
- **Cifrado en tránsito:** los datos entre cliente y servidor viajan cifrados, protegiendo credenciales y datos de pago.
- **Autenticación del servidor:** el cliente puede verificar que está hablando con el servidor legítimo y no un impostor (MITM).
- **Requisito para pagos:** PCI-DSS exige HTTPS para cualquier sistema que procese información de tarjetas.
- **Confianza del usuario:** los navegadores muestran el candado y advierten sobre sitios HTTP.

---

## 10. CORS en API REST

CORS (Cross-Origin Resource Sharing) es un mecanismo de seguridad que los navegadores aplican para bloquear requests HTTP entre distintos orígenes (dominio, protocolo o puerto diferentes).

**¿Por qué es importante configurarlo?**

Sin CORS configurado, el frontend (ej: `http://localhost:3000`) no podrá comunicarse con el backend (`http://localhost:8080`) aunque estén en la misma máquina. En producción, si el frontend está en `app.sportlife.com` y el backend en `api.sportlife.com`, el navegador bloqueará los requests.

**Configuración en Spring Boot:**

```java
@Configuration
public class CorsConfig {
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                    .allowedOrigins("https://app.sportlife.com")
                    .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                    .allowedHeaders("*")
                    .allowCredentials(true);
            }
        };
    }
}
```

**Beneficios de una configuración correcta:**
- Permite que el frontend autorizado consuma la API sin errores de navegador.
- Bloquea requests desde dominios no autorizados, reduciendo el riesgo de ataques CSRF.
- Se puede configurar por ambiente: más permisivo en desarrollo, restrictivo en producción.

---

## 11. Diseño de Pantallas (Figma)

Las pantallas diseñadas cubren el flujo completo de compra:

1. **Home / Catálogo** — listado de productos con filtros por categoría y búsqueda.
2. **Detalle de Producto** — imagen, descripción, precio, stock y botón "Agregar al carrito".
3. **Carrito** — lista de productos seleccionados, cantidades editables, subtotales y total.
4. **Checkout / Pago** — formulario de método de pago.
5. **Confirmación** — resumen de orden aprobada con número de transacción.
6. **Pago Rechazado** — mensaje de error con opción de reintentar.

---

## Pipeline CI/CD

El pipeline con GitHub Actions se ejecuta:
- En cada merge de feature/* -> develop
- En cada merge de develop -> main

**Etapas:** build -> test -> sonar analysis -> deploy

---

## Despliegue

La aplicación está desplegada en Azure:

Documentación Swagger disponible en: `{URL}/swagger-ui.html`

---

*Tiempo estimado parte teórica: 3 horas*


