# Frontend de GYD STORE

Interfaz web de la tienda, hecha con React y Tailwind CSS. Muestra el catálogo público y un panel donde cada usuario administra sus categorías y productos. Consume la API del [backend](../backend/) de este mismo repositorio.

![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Create React App](https://img.shields.io/badge/Create%20React%20App-5-09D3AC?logo=createreactapp&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-6-528DD7?logo=fontawesome&logoColor=white)

## Contenido

1. [Pantallas](#pantallas)
2. [Navegación](#navegación)
3. [Conexión con el backend](#conexión-con-el-backend)
4. [Cómo ejecutarlo](#cómo-ejecutarlo)
5. [Estructura](#estructura)
6. [Limitaciones conocidas](#limitaciones-conocidas)

## Pantallas

| Pantalla | Ruta | Qué hace |
|---|---|---|
| `Home` | `/` | Tienda pública: categorías y productos de todos los usuarios |
| `Login` | `/login` | Inicio de sesión. Guarda el token y entra a `/admin` |
| `CrearCuenta` | `/crear-cuenta` | Registro con confirmación de contraseña |
| `Admin` | `/admin` | Lista de las categorías del usuario, con opciones para ver productos, editar y eliminar |
| `CrearCategoria` | `/crear-categorias` | Formulario de nueva categoría (nombre e imagen) |
| `ActualizarCategoria` | `/actualizar-categoria/:idCategoria` | Edita una categoría |
| `HomeProductos` | `/home-productos/:idCategoria` | Productos de una categoría |
| `CrearProductos` | `/crear-producto/:idProductos` | Nuevo producto en la categoría |
| `ActualizarProductos` | `/actualizar-productos/:idProductos` | Edición de producto (ver limitaciones) |

Las alertas y confirmaciones usan SweetAlert. El panel comparte `Header` (con el botón de cerrar sesión) y `Sidebar` (enlaces a crear categoría y al listado).

## Navegación

Desde la tienda se llega al login y desde ahí al panel. En el panel, cada categoría lleva a editarla o a ver sus productos, y desde los productos se crea uno nuevo. **Cerrar sesión** borra el token y vuelve a la tienda.

`Admin` y `HomeProductos` mandan a `/login` si no hay token. Las demás pantallas del panel no lo revisan, pero sin token la API rechaza sus peticiones.

![Mapa de navegación](docs/diagramas/01-navegacion.svg)

## Conexión con el backend

La URL de la API está en un solo lugar, `src/conexiones/back.js` (`http://localhost:4000`). `src/conexiones/crud.js` es un cliente pequeño con `GET`, `POST`, `PUT` y `DELETE` que agrega siempre el token guardado en el encabezado `x-auth-token` y devuelve la respuesta en JSON.

```js
import crud from "../conexiones/crud";
const response = await crud.POST(`/api/categoria`, { nombre, imagen });
```

## Cómo ejecutarlo

Requisitos: Node.js 16 o superior y el backend corriendo en el puerto 4000.

```bash
npm install
npm start        # http://localhost:3000
```

| Comando | Qué hace |
|---|---|
| `npm start` | Servidor de desarrollo con recarga en caliente |
| `npm run build` | Versión de producción en `build/` |
| `npm test` | Pruebas con Jest y Testing Library |

Con Docker:

```bash
docker build -t gyd-frontend .
docker run -p 3000:3000 gyd-frontend
```

## Estructura

```
src/
├── App.js                 Rutas de la aplicación
├── conexiones/
│   ├── back.js            URL base de la API
│   └── crud.js            Cliente HTTP con x-auth-token
└── componentes/
    ├── Home, Login, CrearCuenta
    ├── Admin, Header, Sidebar
    ├── CrearCategoria, ActualizarCategoria
    └── productos/         HomeProductos, CrearProductos, ActualizarProductos, ViewProductos
```

## Limitaciones conocidas

- **Editar productos no funciona.** No hay ningún enlace que lleve a `ActualizarProductos`, y su `PUT` en el backend no está implementado.
- **Sin guardia en todas las rutas.** Solo `Admin` y `HomeProductos` revisan si hay sesión.
- **El token vive en `localStorage`**, accesible desde JavaScript.
- **Eliminar categoría no espera la respuesta.** `crud.DELETE` se llama sin `await`, así que el mensaje de éxito sale antes de saber si funcionó.
- **Create React App ya no se mantiene.** Para continuar el proyecto conviene migrar a Vite.
