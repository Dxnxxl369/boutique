# Comandos de Inicio Rápido - Boutique System

## Primera vez - Configuración inicial del Backend

### 1. Crear la base de datos
```sql
CREATE DATABASE licenciado;
```

### 2. Configurar el archivo .env
En `backend/.env`:
```env
DB_NAME=licenciado
DB_USER=postgres
DB_PASSWORD=TU_CONTRASEÑA_AQUI
DB_HOST=localhost
DB_PORT=5432
DEBUG=True
SECRET_KEY=django-insecure-u%2u-f^w*(d+e&im2w5dw!jd+7gk1sbipjs0re1$%g82kdge_^
ALLOWED_HOSTS=localhost,127.0.0.1
```

### 3. Ejecutar migraciones y crear admin
```powershell
cd backend
.\venv\Scripts\Activate.ps1
python manage.py makemigrations
python manage.py migrate
python manage.py create_admin --username admin --password admin123
```

### 4. Iniciar el servidor backend
```powershell
python manage.py runserver
```

## Iniciar Frontend Web

```powershell
cd web
npm run dev
```

Luego abrir: http://localhost:3000/login
- Usuario: `admin`
- Contraseña: `admin123`

## Estructura de URLs

### Backend API
- Base URL: `http://localhost:8000`
- Admin Django: `http://localhost:8000/admin/`
- API Auth: `http://localhost:8000/api/auth/`
  - Login: `POST /api/auth/login/`
  - Register: `POST /api/auth/register/`
  - Logout: `POST /api/auth/logout/`
  - Me: `GET /api/auth/me/`
  - Refresh: `POST /api/auth/token/refresh/`
  - Verify: `POST /api/auth/token/verify/`

### Frontend Web
- Base URL: `http://localhost:3000`
- Login: `http://localhost:3000/login`
- Dashboard: `http://localhost:3000/dashboard`

## Comandos útiles

### Backend
```powershell
# Crear nueva app
python manage.py startapp nombre_app

# Hacer migraciones
python manage.py makemigrations
python manage.py migrate

# Crear admin rápido
python manage.py create_admin

# Crear admin personalizado
python manage.py create_admin --username miusuario --password mipass --email mi@email.com

# Shell interactivo
python manage.py shell

# Colectar archivos estáticos
python manage.py collectstatic
```

### Frontend
```powershell
# Instalar dependencias
npm install

# Desarrollo
npm run dev

# Build producción
npm run build

# Iniciar producción
npm start

# Linter
npm run lint
```

## Roles de Usuario

- **admin**: Acceso al panel web de administración
- **user**: Acceso a la app móvil (clientes)

## Stack Tecnológico

### Backend
- Django 5.2.8
- Django REST Framework 3.16
- PostgreSQL
- JWT Authentication
- CORS Headers

### Frontend
- Next.js 16
- Material UI v7
- TypeScript
- Axios
- React Context API

## Próximos pasos

1. ✅ Sistema de autenticación completo
2. ⏭️ CRUD de productos
3. ⏭️ Sistema de categorías
4. ⏭️ Gestión de inventario
5. ⏭️ Módulo de ventas
6. ⏭️ Reportes y estadísticas
7. ⏭️ App móvil Flutter
