# TaskFlow — Gestor de Tareas

API REST con autenticación JWT, MongoDB Atlas y frontend integrado.

## Stack
- Node.js + Express
- MongoDB Atlas (Mongoose)
- JWT (jsonwebtoken)
- bcryptjs
- Frontend vanilla HTML/CSS/JS

## Estructura
```
api-tareas/
├── index.js               # Entry point
├── src/
│   ├── app.js             # Express config y middlewares
│   ├── config.js          # Variables de configuración
│   ├── controllers/       # Lógica de negocio
│   ├── middlewares/       # Autenticación JWT
│   ├── models/            # Esquemas Mongoose
│   ├── routes/            # Rutas de la API
│   └── validations/       # Validaciones de entrada
└── frontend/              # Interfaz web
```

## Instalación local

```bash
# 1. Clonar e instalar dependencias
npm install

# 2. Crear archivo .env (copiar desde .env.example)
cp .env.example .env
# Editar .env con tus credenciales reales

# 3. Iniciar servidor
npm start
```

## Variables de entorno

| Variable       | Descripción                          |
|----------------|--------------------------------------|
| `PORT`         | Puerto del servidor (default: 3000)  |
| `MONGODB_URI`  | URI de conexión a MongoDB Atlas      |
| `JWT_SECRET`   | Clave secreta para firmar tokens JWT |

## Despliegue en Render

1. Sube el proyecto a GitHub (sin `node_modules/` ni `.env`)
2. En Render → **New Web Service** → conectar el repo
3. Configurar:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. En **Environment** → agregar las 3 variables de entorno
5. Deploy ✅

## Endpoints

### Auth
| Método | Ruta            | Descripción          | Auth |
|--------|-----------------|----------------------|------|
| POST   | /auth/registro  | Crear cuenta         | No   |
| POST   | /auth/login     | Iniciar sesión       | No   |
| GET    | /auth/perfil    | Ver perfil           | Sí   |

### Tareas
| Método | Ruta          | Descripción            | Auth |
|--------|---------------|------------------------|------|
| GET    | /tareas       | Listar tareas          | Sí   |
| GET    | /tareas/:id   | Obtener tarea por ID   | Sí   |
| POST   | /tareas       | Crear tarea            | Sí   |
| PUT    | /tareas/:id   | Actualizar tarea       | Sí   |
| DELETE | /tareas/:id   | Eliminar tarea         | Sí   |

**Filtros en GET /tareas:** `?estado=pendiente` o `?fecha=2026-05-20`
