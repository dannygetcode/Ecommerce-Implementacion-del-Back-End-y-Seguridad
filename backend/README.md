# Backend de GYD STORE

API REST de la tienda, hecha con Node.js, Express y MongoDB. Gestiona usuarios, categorías y productos, y protege la administración con JWT. Es la API que consume el [frontend](../frontend/) de este mismo repositorio.

![Node.js](https://img.shields.io/badge/Node.js-16-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%206-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-jsonwebtoken%208-000000?logo=jsonwebtokens&logoColor=white)
![bcrypt](https://img.shields.io/badge/bcryptjs-hash-4A4A4A)

## Contenido

1. [Arquitectura](#arquitectura)
2. [Modelo de datos](#modelo-de-datos)
3. [Seguridad](#seguridad)
4. [API](#api)
5. [Cómo ejecutarlo](#cómo-ejecutarlo)
6. [Estructura](#estructura)
7. [Limitaciones conocidas](#limitaciones-conocidas)

## Arquitectura

El código está organizado por capas. `index.js` conecta la base, habilita CORS y JSON, y monta un router por recurso. Cada router decide qué rutas pasan por `authMiddleware` antes de llegar a su controlador, y los controladores usan los modelos de Mongoose para leer y escribir en MongoDB.

Cuatro rutas no piden token: crear cuenta, iniciar sesión y las dos lecturas del catálogo público. Todas las demás exigen el encabezado `x-auth-token`.

![Diagrama de componentes del backend](docs/diagramas/01-componentes.svg)

## Modelo de datos

La base `ecommerceDB` tiene tres colecciones. Una categoría guarda el `_id` del usuario que la creó (`creador`) y un producto guarda el `_id` de su categoría (`categoriaId`). Son referencias de Mongoose: MongoDB no las hace cumplir, así que borrar una categoría deja sus productos huérfanos.

![Modelo de datos](docs/diagramas/02-modelo-datos.svg)

| Colección | Campos |
|---|---|
| `usuarios` | `nombre`, `email` (único), `password` (hash bcrypt), `registro` |
| `categorias` | `nombre`, `imagen` (URL), `creador` → `usuarios`, `creado` |
| `productos` | `nombre`, `descripcion`, `stock`, `precio`, `imagen` (todos obligatorios), `categoriaId` → `categorias`, `creado` |

## Seguridad

1. **Registro.** `POST /api/usuarios` comprueba que el email no exista y guarda la contraseña cifrada con `bcryptjs` (8 rondas de sal).
2. **Inicio de sesión.** `POST /api/auth` busca el usuario por email y compara la contraseña con `bcryptjs.compare`. Si coincide, firma un JWT con el `id` del usuario, la clave `SECRETA` de `variables.env` y una vigencia de **30 días**.
3. **Rutas protegidas.** `authMiddleware` lee el token de `x-auth-token`, lo verifica con `jwt.verify` y deja el id en `req.usuario`. Sin token o con un token inválido responde `400`.
4. **Control de dueño.** Al listar categorías, la API devuelve solo las del usuario autenticado. Al editar una, compara `categoria.creador` con `req.usuario.id` y rechaza el cambio si no es el dueño.

![Secuencia de login y edición protegida](docs/diagramas/03-secuencia-seguridad.svg)

## API

Base: `http://localhost:4000`. 🔒 = necesita `x-auth-token`.

### Usuarios y autenticación

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| `POST` | `/api/usuarios` | `{ nombre, email, password }` | Usuario creado, o `400` si el email ya existe |
| `POST` | `/api/auth` | `{ email, password }` | `{ token }`, `400` si el usuario no existe o `404` si el password es incorrecto |
| `GET` 🔒 | `/api/auth` | | Datos del usuario autenticado |

### Categorías

| Método | Ruta | Qué hace |
|---|---|---|
| `GET` | `/api/categoria/home` | Todas las categorías (catálogo público) |
| `GET` 🔒 | `/api/categoria` | Categorías creadas por el usuario autenticado |
| `GET` 🔒 | `/api/categoria/:id` | Una categoría |
| `POST` 🔒 | `/api/categoria` | Crea una categoría `{ nombre, imagen }` con el usuario como creador |
| `PUT` 🔒 | `/api/categoria/:id` | Actualiza nombre o imagen, solo si el usuario es el creador |
| `DELETE` 🔒 | `/api/categoria/:id` | Elimina una categoría |

### Productos

| Método | Ruta | Qué hace |
|---|---|---|
| `GET` | `/api/producto/home` | Todos los productos (catálogo público) |
| `GET` 🔒 | `/api/producto/:id` | Productos de la categoría `:id` |
| `POST` 🔒 | `/api/producto` | Crea un producto `{ nombre, descripcion, stock, precio, imagen, categoriaId }` |
| `PUT` 🔒 | `/api/producto/:id` | Sin implementar: solo responde un mensaje |
| `DELETE` 🔒 | `/api/producto/:id` | Sin implementar: solo responde un mensaje |

### Ejemplo con curl

```bash
# Crear cuenta
curl -X POST http://localhost:4000/api/usuarios -H "Content-Type: application/json" \
  -d '{"nombre":"Ana","email":"ana@correo.com","password":"cambiar123"}'

# Iniciar sesión y copiar el token
curl -X POST http://localhost:4000/api/auth -H "Content-Type: application/json" \
  -d '{"email":"ana@correo.com","password":"cambiar123"}'

# Crear una categoría
curl -X POST http://localhost:4000/api/categoria -H "Content-Type: application/json" \
  -H "x-auth-token: <token>" -d '{"nombre":"Lana","imagen":"https://..."}'
```

## Cómo ejecutarlo

Requisitos: Node.js 16 o superior y MongoDB en `localhost:27017`.

```bash
npm install
npm run dev      # nodemon index.js, en el puerto 4000
```

La clave para firmar los JWT se lee de `variables.env` (`SECRETA=...`). La conexión a MongoDB está en `config/db.js`.

Con Docker:

```bash
docker build -t gyd-backend .
docker run -p 4000:4000 gyd-backend
```

Dentro del contenedor, `localhost:27017` apunta al propio contenedor y no a tu equipo. Para usar Docker hay que cambiar la URL de `config/db.js` por la del servidor de MongoDB (por ejemplo `host.docker.internal`).

## Estructura

```
backend/
├── index.js            Arranque: conexión, CORS, JSON y routers
├── config/db.js        Conexión a MongoDB con Mongoose
├── middleware/         authMiddleware (valida x-auth-token)
├── routers/            usuarioRouters, authRouters, categoriaRouters, productoRouters
├── controllers/        Lógica de cada recurso
├── models/             Usuario, Categoria, Producto
├── variables.env       Clave SECRETA del JWT
└── Dockerfile          Imagen node:16, expone 4000
```

## Limitaciones conocidas

Es un proyecto académico. Antes de usarlo en producción habría que corregir esto:

- **Cualquier usuario puede borrar cualquier categoría.** `DELETE /api/categoria/:id` no comprueba el creador, a diferencia del `PUT`. Lo mismo pasa al leer una categoría por id y al crear productos en una categoría ajena.
- **El secreto del JWT está en el repositorio** (`variables.env`) y es una palabra corta. Debería ser una clave larga y aleatoria que no se suba a Git.
- **Se devuelve el hash de la contraseña.** Las respuestas de `POST /api/usuarios` y `GET /api/auth` incluyen el campo `password` con el hash.
- **Editar y borrar productos no está implementado.** Esos dos endpoints solo responden un mensaje.
- **Errores sin respuesta.** Varios controladores solo hacen `console.log` del error y la petición queda colgada. Los errores de autenticación responden `400` en lugar de `401`.
- **Fechas por defecto mal calculadas.** `Usuario.registro` y `Categoria.creado` usan `Date.now()` (con paréntesis), que se evalúa una sola vez al arrancar el servidor: todos los documentos quedan con esa misma fecha.
- **`save()` sin `await`.** Al crear o editar categorías y productos, la respuesta sale antes de que termine la escritura, así que un error de validación no llega al cliente.
- **CORS abierto** a cualquier origen.
