# Galaxy Subscriptions Dashboard

Un dashboard moderno de suscripciones con autenticación JWT, base de datos MongoDB y frontend React con tema galaxy.

## 🚀 Características

### Frontend (React + Vite)
- **Tema Galaxy** con efectos visuales únicos
- **Autenticación JWT** completa
- **Dashboard responsivo** con múltiples gráficos
- **Sistema de suscripciones** (Free/Basic/Pro)
- **Componentes reutilizables**
- **Tailwind CSS** para styling

### Backend (Node.js + Express)
- **API RESTful** completa
- **Autenticación JWT** con bcrypt
- **Base de datos MongoDB** con Mongoose
- **Validación de datos** con express-validator
- **Middleware de seguridad** (Helmet, CORS, Rate Limiting)
- **Sistema de roles** (user/admin)

## 📋 Requisitos

- Node.js 16+
- MongoDB (local o Atlas)
- npm o pnpm

## 🛠️ Instalación Completa

### 1. Clonar el Repositorio
```bash
git clone <tu-repositorio>
cd dashboard
```

### 2. Configurar Backend

```bash
# Entrar al directorio backend
cd backend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp env.example .env
```

Editar `backend/.env`:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/galaxy-subscriptions
JWT_SECRET=tu-super-secret-jwt-key-cambia-esto
FRONTEND_URL=http://localhost:5173
```

### 3. Configurar Base de Datos

**Opción A: MongoDB Local**
```bash
# Instalar MongoDB localmente
# Luego ejecutar:
mongod
```

**Opción B: MongoDB Atlas**
1. Crear cuenta en [MongoDB Atlas](https://mongodb.com/atlas)
2. Crear cluster gratuito
3. Obtener connection string
4. Reemplazar `MONGODB_URI` en `.env`

### 4. Inicializar Backend

```bash
# Crear usuario admin inicial
npm run create-admin

# Iniciar servidor de desarrollo
npm run dev
```

**Credenciales del Admin:**
- Email: `admin@galaxy-subscriptions.com`
- Password: `admin123456`
- Numeric ID: `123456789`

### 5. Configurar Frontend

```bash
# Volver al directorio raíz
cd ..

# Instalar dependencias del frontend
npm install

# Configurar variables de entorno
cp env.example .env
```

Editar `.env`:
```env
VITE_API_URL=http://localhost:5000/api
```

### 6. Iniciar Frontend

```bash
# Iniciar servidor de desarrollo
npm run dev
```

## 🚀 Uso

### Acceso a la Aplicación
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000/api
- **Health Check**: http://localhost:5000/api/health

### Flujo de Usuario
1. **Registrarse** con email, contraseña y numeric ID
2. **Iniciar sesión** con las credenciales
3. **Explorar dashboard** con gráficos interactivos
4. **Actualizar suscripción** según el plan deseado
5. **Acceder a funcionalidades** según el nivel de suscripción

### Niveles de Suscripción
- **Free**: Acceso básico, gráficos limitados
- **Basic ($9.99/mes)**: Todos los gráficos, dashboard completo
- **Pro ($19.99/mes)**: Funcionalidades avanzadas, exportación, API

## 📊 API Endpoints

### Autenticación
```
POST /api/auth/register - Registrar usuario
POST /api/auth/login - Iniciar sesión
GET /api/auth/me - Obtener perfil
POST /api/auth/logout - Cerrar sesión
```

### Usuarios
```
GET /api/users/profile - Obtener perfil
PUT /api/users/profile - Actualizar perfil
PUT /api/users/password - Cambiar contraseña
GET /api/users - Listar usuarios (admin)
PUT /api/users/:id - Actualizar usuario (admin)
DELETE /api/users/:id - Eliminar usuario (admin)
```

### Suscripciones
```
GET /api/subscriptions/plans - Obtener planes
POST /api/subscriptions/upgrade - Actualizar suscripción
GET /api/subscriptions/status - Estado de suscripción
POST /api/subscriptions/cancel - Cancelar suscripción
GET /api/subscriptions/stats - Estadísticas (admin)
```

## 🔧 Scripts Disponibles

### Backend
```bash
cd backend
npm run dev          # Desarrollo con nodemon
npm start            # Producción
npm run create-admin # Crear usuario admin
```

### Frontend
```bash
npm run dev          # Desarrollo
npm run build        # Build para producción
npm run preview      # Preview del build
npm run lint         # Linting
```

## 🚀 Despliegue

### Frontend (Vercel)
1. Conectar repositorio a Vercel
2. Configurar variables de entorno:
   - `VITE_API_URL`: URL del backend
3. Deploy automático

### Backend (Heroku/Railway)
1. Crear app en Heroku o Railway
2. Conectar MongoDB Atlas
3. Configurar variables de entorno
4. Deploy

### Variables de Entorno de Producción

**Frontend (.env)**
```env
VITE_API_URL=https://tu-backend.herokuapp.com/api
```

**Backend (.env)**
```env
PORT=5000
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/galaxy-subscriptions
JWT_SECRET=tu-super-secret-jwt-key-de-produccion
FRONTEND_URL=https://tu-frontend.vercel.app
NODE_ENV=production
```

## 🧪 Testing

### Backend
```bash
# Health check
curl http://localhost:5000/api/health

# Login
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@galaxy-subscriptions.com","password":"admin123456"}'
```

### Frontend
- Abrir http://localhost:5173
- Probar registro e inicio de sesión
- Verificar funcionalidades del dashboard

## 🔐 Seguridad

- **JWT Tokens** para autenticación
- **bcrypt** para hash de contraseñas
- **Helmet** para headers de seguridad
- **CORS** configurado
- **Rate Limiting** para prevenir spam
- **Validación** de todos los inputs

## 📁 Estructura del Proyecto

```
dashboard/
├── backend/                 # Backend Node.js + Express
│   ├── config/             # Configuración de DB
│   ├── middleware/          # Middleware de auth
│   ├── models/             # Modelos de MongoDB
│   ├── routes/             # Rutas de la API
│   ├── scripts/            # Scripts de utilidad
│   └── server.js           # Servidor principal
├── src/                    # Frontend React
│   ├── components/         # Componentes React
│   ├── context/            # Context API
│   ├── pages/              # Páginas
│   ├── services/           # Servicios de API
│   └── styles/             # Estilos CSS
└── README.md              # Este archivo
```

## 🤝 Contribución

1. Fork el proyecto
2. Crear rama feature (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

## 📄 Licencia

MIT License

## 🆘 Soporte

Si tienes problemas:
1. Verificar que MongoDB esté corriendo
2. Revisar variables de entorno
3. Verificar logs del servidor
4. Crear issue en el repositorio

## 🎯 Próximas Características

- [ ] Integración con Telegram Bot
- [ ] Sistema de pagos real (Stripe)
- [ ] Notificaciones push
- [ ] Exportación de datos
- [ ] Dashboard de analytics avanzado
- [ ] Multi-tenancy
- [ ] Tests automatizados
