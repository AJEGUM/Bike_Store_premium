# BikeStore

Tienda de bicicletas: API REST en Node.js + Express + MySQL y frontend en HTML, CSS y JS.

## Cómo correrlo

1. **Base de datos** (MySQL Workbench o consola), en este orden:
   - `backend/database/01_estructura.sql` crea la base `bikestore` vacía (⚠ si ya existe, la borra).
   - `backend/database/02_datos.sql` carga los datos iniciales y de prueba.
2. **Configura** `backend/.env` con tu usuario y contraseña de MySQL (`DB_USER`, `DB_PASSWORD`).
3. **Instalar dependencias**: en la terminal de VS Code escribe `Instalar`
   (en otra consola: `.\Instalar` desde la carpeta del proyecto).
4. **Arrancar**: escribe `Iniciar`. Arranca el backend con nodemon y abre la tienda
   en el navegador (`Ctrl + C` para detenerlo).
   - Tienda: **http://localhost:3000/**
   - Panel admin: **http://localhost:3000/admin/**

> No abras los HTML con doble clic: el navegador bloquea el JavaScript con `file://`.
> Siempre entra por `http://localhost:3000`.

| Usuario | Contraseña | Rol |
|---|---|---|
| admin@bikestore.com | Admin123* | admin |
| cliente@bikestore.com | Cliente123* | cliente |

## Cómo funciona una compra

1. El cliente ve el catálogo y agrega productos al **carrito**, que se guarda en el
   navegador (`localStorage`): no hace falta iniciar sesión para llenarlo.
   No deja agregar más unidades de las que hay en stock.
2. Para **pagar** debe iniciar sesión (o registrarse) como cliente.
3. El servidor vuelve a validar todo en una transacción: que los productos sigan
   visibles, que haya stock y usa el **precio de la base de datos** (no el del navegador).
   Guarda el pedido como *Pagado*, el detalle, el pago simulado y descuenta el stock.
4. El administrador ve la venta en el **Tablero** y en **Informes** (con los productos comprados).

## Estructura

```
backend/
├── server.js              arranca el servidor y prueba la conexión a MySQL
├── .env                   configuración (puerto, MySQL, JWT)
├── database/              01_estructura.sql, 02_datos.sql
└── src/
    ├── app.js             Express: middlewares globales y rutas principales
    ├── config/db.js       pool de conexiones MySQL
    ├── routes/            endpoints y qué validación/permiso usa cada uno
    ├── controllers/       reciben la petición y responden
    ├── services/          lógica de negocio y consultas SQL
    ├── middlewares/       auth (JWT + roles), validaciones, errores
    └── utils/httpError.js error con código HTTP

frontend/
├── index.html             tienda: catálogo (HU 01)
├── carrito.html           carrito y pago (HU 02 y 05)
├── login.html             iniciar sesión del cliente (HU 04)
├── registro.html          crear cuenta de cliente (HU 03)
├── admin/                 páginas del panel (login, tablero, productos, ...)
├── css/                   base.css (compartido), tienda.css y admin.css
├── js/
│   ├── api.js, auth.js, utils.js   compartidos (peticiones, sesión, utilidades)
│   ├── carrito.js         carrito guardado en localStorage
│   ├── tienda/            un archivo por página de la tienda + header.js
│   └── admin/             un archivo por página del panel + layout.js
└── assets/img/            logo y foto de portada
```

## API

| Método | Ruta | Para qué | Quién | HU |
|---|---|---|---|---|
| GET | `/api/catalogo/productos` (filtros `?q=&categoria=`) | Productos visibles | Todos | 01 |
| GET | `/api/catalogo/categorias` | Categorías con productos | Todos | 01 |
| POST | `/api/auth/registro` | Crear cuenta de cliente | Todos | 03 |
| POST | `/api/auth/login` | Iniciar sesión | Todos | 04 |
| GET | `/api/pedidos/metodos-pago` | Métodos de pago | Cliente | 05 |
| POST | `/api/pedidos` | Comprar (pago simulado) | Cliente | 05 |
| GET, POST, PUT, DELETE | `/api/categorias` | Categorías | Admin | 06 |
| GET, POST, PUT, DELETE | `/api/productos` (filtros `?q=&categoria=`) | Productos | Admin | 06 |
| GET, POST, PUT | `/api/usuarios` (filtro `?q=`) · GET `/api/usuarios/roles` | Usuarios y roles | Admin | 07 |
| GET | `/api/dashboard` | Tablero | Admin | 08 |
| GET | `/api/reportes/ventas` (filtros `?desde=&hasta=`) | Informe de ventas | Admin | 09 |

Fotos de los productos de prueba y de la portada: [Unsplash](https://unsplash.com) (uso libre).
