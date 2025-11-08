# Boutique - Sistema de Ventas para Tienda de Ropa Femenina

Sistema completo de gestión para una boutique de ropa femenina con:
- **Backend**: Django REST Framework con PostgreSQL
- **Web Admin**: Next.js 16 + Material UI v7 (para administradores)
- **Mobile**: Flutter (para clientes)

## 🚀 Inicio Rápido

### Requisitos Previos
- Python 3.11+
- PostgreSQL 12+
- Node.js 18+
- Flutter 3.0+

### Backend (Django)

1. **Crear la base de datos PostgreSQL**:
```sql
CREATE DATABASE licenciado;
```

2. **Navegar a la carpeta backend**:
```powershell
cd backend
```

3. **Activar el entorno virtual**:
```powershell
.\venv\Scripts\Activate.ps1
```

4. **Configurar variables de entorno** (`.env`):
```env
DB_NAME=licenciado
DB_USER=postgres
DB_PASSWORD=tu_contraseña
DB_HOST=localhost
DB_PORT=5432
DEBUG=True
```

5. **Ejecutar migraciones**:
```powershell
python manage.py makemigrations
python manage.py migrate
```

6. **Crear superusuario administrador**:
```powershell
python manage.py createsuperuser
# Username: admin
# Email: admin@boutique.com
# Password: (tu contraseña)
# Luego en el shell de Django, cambiar el rol a 'admin':
python manage.py shell
```
```python
from users.models import User
user = User.objects.get(username='admin')
user.role = 'admin'
user.save()
exit()
```

7. **Iniciar servidor de desarrollo**:
```powershell
python manage.py runserver
```

Backend corriendo en: `http://localhost:8000`

### Web Admin (Next.js + MUI v7)

1. **Navegar a la carpeta web**:
```powershell
cd web
```

2. **Instalar dependencias** (si no lo has hecho):
```powershell
npm install
```

3. **Iniciar servidor de desarrollo**:
```powershell
npm run dev
```

Web admin corriendo en: `http://localhost:3000`

4. **Iniciar sesión**:
- URL: `http://localhost:3000/login`
- Usuario: `admin` (el que creaste en el paso 6 del backend)
- Contraseña: (la que configuraste)

## 📁 Estructura del Proyecto

```
boutique/
├── backend/          # Django REST API
│   ├── config/       # Configuración del proyecto
│   ├── users/        # App de autenticación y usuarios
│   ├── venv/         # Entorno virtual Python
│   └── manage.py
├── web/              # Next.js Admin Panel
│   ├── src/
│   │   ├── app/      # App Router pages
│   │   ├── components/  # Componentes React
│   │   ├── contexts/    # Context providers
│   │   └── lib/         # Utilidades (API client)
│   └── package.json
└── mobile/           # Flutter App (clientes)
    └── lib/
```

## 🔐 Sistema de Autenticación

### Roles de Usuario
- **admin**: Acceso completo al panel web de administración
- **user**: Acceso a la app móvil como cliente

### Endpoints de API

#### Autenticación
- `POST /api/auth/login/` - Iniciar sesión
- `POST /api/auth/register/` - Registrar nuevo usuario
- `POST /api/auth/logout/` - Cerrar sesión
- `POST /api/auth/token/refresh/` - Renovar token
- `POST /api/auth/token/verify/` - Verificar token
- `GET /api/auth/me/` - Obtener usuario actual

## 🎨 Tecnologías Utilizadas

### Backend
- Django 5.2
- Django REST Framework 3.16
- Simple JWT (autenticación)
- PostgreSQL
- CORS Headers

### Web Admin
- Next.js 16 (App Router)
- Material UI v7
- TypeScript
- Axios
- Context API

### Mobile
- Flutter
- Dart

## 🛠️ Desarrollo

### Backend
```powershell
# Crear nueva app
python manage.py startapp nombre_app

# Hacer migraciones
python manage.py makemigrations
python manage.py migrate

# Acceder al shell
python manage.py shell

# Crear datos de prueba
python manage.py loaddata fixtures/data.json
```

### Web
```powershell
# Instalar nueva dependencia
npm install nombre-paquete

# Build para producción
npm run build

# Iniciar en producción
npm start
```

## 📝 Variables de Entorno

### Backend (`.env`)
```env
DB_NAME=licenciado
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432
SECRET_KEY=tu-secret-key-aqui
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

### Web (`.env.local`)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

## 🚦 Estado del Proyecto

- [x] Configuración inicial del proyecto
- [x] Backend con Django REST Framework
- [x] Sistema de autenticación JWT
- [x] Modelo de usuario personalizado con roles
- [x] Panel de login con MUI v7
- [x] Dashboard básico para administradores
- [x] Middleware de protección de rutas
- [ ] CRUD de productos
- [ ] Sistema de ventas
- [ ] Gestión de inventario
- [ ] Reportes y estadísticas
- [ ] App móvil para clientes

## 📄 Licencia

Proyecto privado - Todos los derechos reservados

## 👥 Contacto

Para más información, contacta al equipo de desarrollo.
