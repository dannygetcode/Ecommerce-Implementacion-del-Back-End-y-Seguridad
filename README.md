# GYD STORE ⚡, e-commerce con autenticación JWT

Tienda en línea con un **catálogo público** de categorías y productos y un **panel de administración** donde cada usuario registrado gestiona sus propias categorías y los productos de cada una. El proyecto se enfoca en la implementación del backend y su seguridad: registro con contraseñas cifradas, inicio de sesión con JWT y rutas protegidas.

![Node.js](https://img.shields.io/badge/Node.js-16-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%206-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-jsonwebtoken-000000?logo=jsonwebtokens&logoColor=white)
![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Dockerfile-2496ED?logo=docker&logoColor=white)

## Videos

| Video | Enlace |
|---|---|
| Vista rápida de la aplicación | [Ver en YouTube](https://youtu.be/SjGtoTjcoZc) |
| Explicación del proyecto (en español) | [Ver en YouTube](https://youtu.be/nTSDrO9N9bo) |

## Contenido

1. [Partes del sistema](#partes-del-sistema)
2. [Arquitectura general](#arquitectura-general)
3. [Qué se puede hacer](#qué-se-puede-hacer)
4. [Cómo correrlo](#cómo-correrlo)
5. [Documentación por parte](#documentación-por-parte)

## Partes del sistema

| Carpeta | Qué es | Detalle |
|---|---|---|
| [`backend/`](backend/) | API REST en Node.js con Express, Mongoose y JWT | [backend/README.md](backend/README.md) |
| [`frontend/`](frontend/) | Tienda y panel de administración en React con Tailwind CSS | [frontend/README.md](frontend/README.md) |

## Arquitectura general

El frontend corre en el puerto 3000 y la API en el 4000. La aplicación React guarda el JWT en `localStorage` y lo envía en el encabezado `x-auth-token` en cada llamada protegida. La API es la única que habla con MongoDB, a través de Mongoose. Cada parte trae su propio `Dockerfile`.

![Diagrama de despliegue](docs/diagramas/01-despliegue.svg)

## Qué se puede hacer

**Sin iniciar sesión:**
- Ver la tienda con todas las categorías y productos.
- Crear una cuenta con nombre, email y contraseña.

**Con sesión iniciada:**
- Ver, crear, editar y eliminar **sus propias** categorías (cada categoría guarda quién la creó).
- Ver los productos de una categoría y agregar productos nuevos con nombre, descripción, stock, precio e imagen.

## Cómo correrlo

Requisitos: Node.js 16 o superior y MongoDB corriendo en `localhost:27017`.

```bash
# 1. Backend (puerto 4000)
cd backend
npm install
npm run dev

# 2. Frontend (puerto 3000), en otra terminal
cd frontend
npm install
npm start
```

Abre `http://localhost:3000`, crea una cuenta en **Crear cuenta** e inicia sesión para entrar al panel.

## Documentación por parte

| Tema | Dónde |
|---|---|
| Capas del backend y rutas protegidas | [backend/README.md#arquitectura](backend/README.md#arquitectura) |
| Colecciones y relaciones | [backend/README.md#modelo-de-datos](backend/README.md#modelo-de-datos) |
| Login con JWT y control de dueño | [backend/README.md#seguridad](backend/README.md#seguridad) |
| Endpoints | [backend/README.md#api](backend/README.md#api) |
| Pantallas y navegación | [frontend/README.md#navegación](frontend/README.md#navegación) |
| Limitaciones conocidas | [backend](backend/README.md#limitaciones-conocidas) y [frontend](frontend/README.md#limitaciones-conocidas) |
