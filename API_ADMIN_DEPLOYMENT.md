# Guía de Deployment - APIAdmin (Panel de Administración)

> ⚠️ **Deployment en Ubuntu sin sudo:** este documento prioriza **PostgreSQL y Redis
> nativos** instalados con Miniforge (conda-forge) — la misma instancia que usa
> `ETL_Admin`, ya que ambos comparten la base de datos. Seguir primero
> [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md). Las secciones de Docker Compose,
> Systemd de sistema, Nginx y certbot quedan marcadas como alternativa solo si ya están
> disponibles.

## ¿Qué es APIAdmin?

Es la **API REST (FastAPI)** del panel de administración que proporciona:

1. **Autenticación de administradores** - Login con JWT personalizado y expiración a medianoche
2. **Gestión de administradores** - CRUD con roles (SUPERADMIN, Admin)
3. **Acceso a analíticas** - 12 endpoints de reportes desde PostgreSQL con caché Redis
4. **Control interno** - Invalidación de caché desde ETL

---

## Stack Tecnológico

| Componente | Versión | Propósito |
|-----------|---------|----------|
| Python | 3.11+ | Runtime |
| FastAPI | 0.115.0 | API REST |
| PostgreSQL | 16-alpine | BD compartida con ETL |
| Redis | 7-alpine | Caché de analíticas |
| bcrypt | 4.2.0 | Hash de contraseñas |
| psycopg | 3.2.1 | Driver PostgreSQL |
| pydantic | (última) | Validación de datos |

---

## Requisitos Previos

- **Python 3.11+** (con pip) — normalmente ya viene instalado en Ubuntu, sin sudo
- **PostgreSQL 16+** — nativo vía **Miniforge/conda-forge** (sin sudo, compartida con ETL_Admin) o Docker si ya está disponible
- **Redis 7+** — nativo vía **Miniforge/conda-forge** (sin sudo, compartida con ETL_Admin) o Docker si ya está disponible
- Acceso a BD cargada por ETL_Admin

---

## Arquitectura

```
Admin Login
     ↓
Validación de credenciales (admin_users + bcrypt)
     ↓
Token HMAC (expira a medianoche)
     ↓
Endpoints de Analíticas (con token)
     ↓
PostgreSQL (consultas SQL)
     ↓
Redis Cache (admin:analytics:* con TTL)
     ↓
Respuesta JSON
     ↓
Panel Admin (React frontend)
```

---

## 1. Instalación Local (Sin Docker)

### 1.1 Instalar dependencias Python
```bash
cd APIAdmin/FastApi/service
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Instalar paquetes
pip install -r requirements.txt
```

### 1.1b PostgreSQL y Redis sin sudo (si todavía no los iniciaste para ETL_Admin)
```bash
conda activate infra   # entorno creado en UBUNTU_SIN_SUDO_SETUP.md

pg_ctl -D ~/data/pgdata status || \
  pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5432" start

redis-cli -p 6379 ping || \
  redis-server --port 6379 --dir ~/data/redis --daemonize yes --pidfile ~/data/redis/redis.pid
```

### 1.2 Configurar variables de entorno
```bash
cp .env.example .env
# Editar .env con credenciales reales
```

Contenido mínimo de `.env`:
```
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=anti_procrastinacion
POSTGRES_USER=analytics_user
POSTGRES_PASSWORD=tu-contraseña

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

ENVIRONMENT=development
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=Admin12345

DEFAULT_CLIENT_TIMEZONE=America/Argentina/Buenos_Aires
ETL_CACHE_INVALIDATION_SECRET=tu-secret-muy-seguro
```

### 1.3 Ejecutar API
```bash
uvicorn app.main:app --reload --port 8000
```

**Acceder:**
- 🌐 API: http://localhost:8000
- 📚 Documentación Swagger: http://localhost:8000/docs
- 🧪 Front temporal (dev/qa): http://localhost:8000/test

---

## 2. Instalación con Docker Compose (alternativa — solo si Docker ya está disponible sin sudo)

> Si no tenés Docker disponible sin sudo, usá la sección **1. Instalación Local (Sin
> Docker)** de arriba junto con `UBUNTU_SIN_SUDO_SETUP.md` — PostgreSQL y Redis nativos vía
> Miniforge cumplen la misma función.

### 2.1 Iniciar servicios (PostgreSQL + Redis)
```bash
cd APIAdmin/FastApi
cp .env.example .env

# Verificar que APIAdmin/FastApi/.env tenga los valores correctos
docker-compose up -d
```

Verifica:
```bash
docker-compose ps
```

Debe mostrar:
- ✅ analytics_postgres: Up
- ✅ analytics_redis: Up

### 2.2 Crear esquema de BD
```bash
# Nativo (sin sudo, vía Miniforge):
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion < postgre.sql
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion < indexes.sql

# Con Docker (alternativa, si no está creado automáticamente):
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  < postgre.sql
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  < indexes.sql
```

### 2.3 Cargar datos de prueba (opcional)
```bash
# Nativo (sin sudo)
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion \
  -c "INSERT INTO admin_users (username, password_hash, role) VALUES ('admin', '\$2b\$12\$...', 'SUPERADMIN')"

# Con Docker (alternativa)
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  -c "INSERT INTO admin_users (username, password_hash, role) VALUES ('admin', '\$2b\$12\$...', 'SUPERADMIN')"
```

### 2.4 Instalar y ejecutar API
```bash
cd APIAdmin/FastApi/service
python -m venv .venv
source .venv/bin/activate  # o .venv\Scripts\activate en Windows

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

---

## 3. Autenticación

### 3.1 Estructura del Token

- **Tipo**: HMAC (no JWT)
- **Expiración**: Medianoche en zona horaria del usuario
- **Header**: `Authorization: Bearer <token>`
- **Formato respuesta**: `{access_token, token_type, expires_at}`

### 3.2 Endpoint de Login
```bash
# POST /api/admin/auth/login
curl -X POST http://localhost:8000/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "Admin12345",
    "timezone": "America/Argentina/Buenos_Aires"
  }'

# Respuesta
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGc...",
  "token_type": "bearer",
  "expires_at": "2026-12-15T00:00:00"
}
```

### 3.3 Validación de Credenciales
Busca en este orden:
1. **admin_users** (base de datos)
2. **ADMIN_USERNAME / ADMIN_PASSWORD_HASH** (archivo `.env`)

### 3.4 Zonas horarias permitidas
Debe ser **IANA válida**:
- ✅ Válidas: `America/Argentina/Buenos_Aires`, `Europe/Madrid`, `Asia/Tokyo`
- ❌ Inválidas: `America/Buenos_Aires` (legacy), `UTC` sin país

### 3.5 Test login (solo Swagger)
```bash
# En Swagger (/docs), usar el botón "Authorize" para probar
# O POST a /api/admin/auth/test-login
curl -X POST http://localhost:8000/api/admin/auth/test-login
```

---

## 4. Endpoints de Analíticas

**Todos requieren token en header:**
```
Authorization: Bearer <tu_token>
```

### 4.1 Usuarios
```bash
# Total registrados
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/users/total

# Activos por período
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/admin/analytics/users/active?period=day&period_key=2026-12-14"

# Períodos válidos: day, week, month, total
```

### 4.2 Tiempo de pantalla
```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/admin/analytics/screen-time/age-range?min_age=18&max_age=25"
```

### 4.3 Aplicaciones
```bash
# Top 5 apps
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/apps/top5
```

### 4.4 Desafíos
```bash
# Resumen
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/challenges/summary
```

### 4.5 Tareas
```bash
# Resumen
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/tasks/summary

# Por estado (completed, pending, all)
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/admin/analytics/tasks/by-status?status=completed"
```

### 4.6 Dispositivos
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/devices
```

### 4.7 Período de registros
```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/admin/analytics/registration-period?period=last_month"

# Períodos: last_week, last_month, last_3_months, last_year, all
```

### 4.8 Demográficos
```bash
# Edad promedio
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/age/average

# Distribución por género
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/gender

# Por país
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8000/api/admin/analytics/country?country=Argentina"

# Global
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/analytics/country
```

---

## 5. Endpoints de Administradores

**Todos requieren token + rol SUPERADMIN (excepto /me)**

### 5.1 Ver mi perfil
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/admins/me
```

### 5.2 Cambiar mi email
```bash
curl -X PATCH -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"email": "nuevo@email.com"}' \
  http://localhost:8000/api/admin/admins/me
```

### 5.3 Cambiar mi contraseña
```bash
curl -X PATCH -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "current_password": "vieja",
    "new_password": "nueva"
  }' \
  http://localhost:8000/api/admin/admins/me/password
```

### 5.4 SUPERADMIN: Crear admin
```bash
curl -X POST -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "nuevo_admin",
    "password": "Segura123!",
    "email": "admin@example.com"
  }' \
  http://localhost:8000/api/admin/admins
```

### 5.5 SUPERADMIN: Listar admins
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/admins
```

### 5.6 SUPERADMIN: Ver un admin
```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/admins/username
```

### 5.7 SUPERADMIN: Editar admin
```bash
curl -X PATCH -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"email": "nuevo@email.com", "is_active": true}' \
  http://localhost:8000/api/admin/admins/username
```

### 5.8 SUPERADMIN: Eliminar admin
```bash
curl -X DELETE -H "Authorization: Bearer <token>" \
  http://localhost:8000/api/admin/admins/username
```

---

## 6. Endpoints Internos

### 6.1 Invalidar caché de Analytics
```bash
# Header X-Internal-Secret requerido
curl -X POST -H "X-Internal-Secret: tu-secret-muy-seguro" \
  http://localhost:8000/internal/cache/invalidate-reports

# Respuesta: {"message": "Cache invalidated"}
```

**Nota:** El ETL llama a este endpoint automáticamente al terminar.

### 6.2 Health Check
```bash
curl http://localhost:8000/health

# Respuesta: {"status": "ok"}
```

---

## 7. Testing

### 7.1 Ejecutar tests unitarios
```bash
cd APIAdmin/FastApi/service

source .venv/bin/activate
pytest
```

### 7.2 Ejecutar tests con cobertura
```bash
pytest --cov=app --cov-report=html
```

### 7.3 Test específico
```bash
pytest tests/test_auth.py::test_login_valid_admin -v
```

### 7.4 Tests de integración
```bash
pytest tests/integration/ -v
```

---

## 8. Troubleshooting

### 1. Error: "Connection refused" a PostgreSQL
```bash
# Nativo (sin sudo)
pg_ctl -D ~/data/pgdata status
pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5432" start

# Con Docker (alternativa, si está disponible)
docker-compose ps
docker-compose up -d
docker-compose logs postgres
```

### 2. Error: "Invalid timezone"
```bash
# Usar zonas IANA válidas:
# América: America/Argentina/Buenos_Aires, America/Mexico_City, America/Los_Angeles
# Europa: Europe/Madrid, Europe/London, Europe/Berlin
# Asia: Asia/Tokyo, Asia/Shanghai, Asia/Bangkok

# NO usar: America/Buenos_Aires, UTC
```

### 3. Error: "401 Unauthorized"
```bash
# Verificar token:
# - ¿Incluye Authorization header?
# - ¿Token no expiró (medianoche)?
# - ¿Formato correcto? "Bearer <token>"

# Generar nuevo token:
curl -X POST http://localhost:8000/api/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "Admin12345",
    "timezone": "America/Argentina/Buenos_Aires"
  }'
```

### 4. Error: "403 Forbidden"
```bash
# No tienes permiso (rol insuficiente)
# Solo SUPERADMIN puede:
# - Listar admins
# - Crear/editar/eliminar otros admins
# - Ver otros admins

# Admin normal solo puede:
# - Ver su propio perfil (/me)
# - Cambiar su email
# - Cambiar su contraseña
```

### 5. Puerto 5432 / 6379 ya en uso
```bash
# Nativo: arrancar en otro puerto
pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5433" start
redis-server --port 6380 --dir ~/data/redis --daemonize yes

# Actualizar .env
POSTGRES_PORT=5433
REDIS_PORT=6380

# Con Docker (alternativa)
docker-compose down
docker-compose up -d
```

### 6. BD vacía después de iniciar
```bash
# Nativo (sin sudo): cargar esquema manualmente
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion < postgre.sql
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion < indexes.sql

# Con Docker (alternativa)
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  < postgre.sql
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  < indexes.sql
```

### 7. CORS blocked (desde frontend)
```bash
# Verificar CORS en app/main.py
# En dev/qa: allow_origins = ["*"]
# En prod: allow_origins = ["https://tudominio.com"]

# Header: Access-Control-Allow-Origin
```

### 8. API responde 500
```bash
# Ver logs en terminal donde ejecutas uvicorn (nativo),
# o del servicio systemd --user:
journalctl --user -u apiadmin -f

# O revisar Docker logs (alternativa):
docker-compose logs -f

# Verificar BD está disponible:
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion \
  -c "SELECT COUNT(*) FROM admin_users;"
```

---

## 9. Deployment en Producción

### 9.1 Sin sudo (Ubuntu, systemd de usuario — ruta recomendada en esta máquina)
```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/apiadmin.service << EOF
[Unit]
Description=API Admin Service
After=network.target

[Service]
Type=simple
WorkingDirectory=%h/APIAdmin/FastApi/service
Environment="PATH=%h/APIAdmin/FastApi/service/.venv/bin"
Environment="PYTHONUNBUFFERED=1"
ExecStart=%h/APIAdmin/FastApi/service/.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now apiadmin
systemctl --user status apiadmin
loginctl enable-linger "$USER"   # para que siga corriendo tras cerrar sesión
```

### 9.2 Con Docker Compose (alternativa — solo si Docker ya está disponible sin sudo)
```bash
# Configurar variables de producción
cp .env.example .env

# Editar .env:
# - ENVIRONMENT=production
# - Credenciales seguras
# - ETL_CACHE_INVALIDATION_SECRET seguro
# - CORS origin específico

# Iniciar
docker-compose -f docker-compose.yml up -d

# Verificar
docker-compose logs -f
```

### 9.3 Con Systemd de sistema (requiere sudo — solo si lo tenés disponible)
```bash
sudo tee /etc/systemd/system/apiadmin.service > /dev/null << EOF
[Unit]
Description=API Admin Service
After=network.target postgres.service redis.service

[Service]
Type=simple
User=api
WorkingDirectory=/ruta/a/APIAdmin/FastApi/service
Environment="PATH=/ruta/a/APIAdmin/FastApi/service/.venv/bin"
Environment="PYTHONUNBUFFERED=1"
ExecStart=/ruta/a/APIAdmin/FastApi/service/.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable apiadmin
sudo systemctl start apiadmin
sudo systemctl status apiadmin
```

### 9.4 Reverse proxy / HTTPS con Nginx y certbot (requiere sudo — no disponible en esta máquina)

> Configurar Nginx como reverse proxy en el puerto 80/443 y generar certificados con
> certbot requiere `sudo` (escritura en `/etc/nginx`, `/etc/letsencrypt`, bind a puertos
> privilegiados). **Sin sudo**, la API queda expuesta directamente en el puerto 8000; para
> acceder con HTTPS/dominio público hay dos caminos:
>
> 1. Pedirle a quien administra la máquina que configure el reverse proxy (bloque de
>    ejemplo abajo) apuntando a `localhost:8000`.
> 2. Acceder vía túnel SSH mientras tanto: `ssh -L 8000:localhost:8000 usuario@maquina` y
>    usar `http://localhost:8000` desde tu propia máquina, o desde el frontend configurando
>    `API_BASE_URL=http://localhost:8000` sobre el túnel.

```nginx
upstream apiadmin {
    server localhost:8000;
}

server {
    listen 80;
    server_name api-admin.midominio.com;
    
    client_max_body_size 10M;

    location / {
        proxy_pass http://apiadmin;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Authorization $http_authorization;
        proxy_pass_header Authorization;
    }

    location /docs {
        proxy_pass http://apiadmin;
    }
}
```

HTTPS (Let's Encrypt), también requiere sudo:
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot certonly --standalone -d api-admin.midominio.com
sudo certbot --nginx -d api-admin.midominio.com
```

---

## 10. Gestión de Contraseñas

### 10.1 Generar hash bcrypt para ADMIN_PASSWORD_HASH
```python
import bcrypt

password = "MiContraseñaSegura123"
salt = bcrypt.gensalt(rounds=12)
hash = bcrypt.hashpw(password.encode(), salt).decode()
print(hash)
# Salida: $2b$12$...

# Copiar en .env:
# ADMIN_PASSWORD_HASH=$2b$12$...
```

### 10.2 Cambiar contraseña desde CLI
```bash
# Nativo (sin sudo):
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion

# Con Docker (alternativa):
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion

# Actualizar hash:
UPDATE admin_users 
SET password_hash = '$2b$12$...' 
WHERE username = 'admin';

\q
```

---

## 11. Checklist Previo a Producción

- [ ] Python 3.11+ disponible (`python3 --version`)
- [ ] PostgreSQL y Redis nativos corriendo (Miniforge) o Docker si está disponible
- [ ] `.env` configurado con credenciales reales
- [ ] `pytest` pasados todos
- [ ] API responde en `/health`
- [ ] Login funciona con token válido
- [ ] Endpoints de analíticas responden correctamente
- [ ] Permisos de SUPERADMIN vs Admin validados
- [ ] CORS configurado para frontend
- [ ] Unidad `systemd --user` creada y habilitada (`systemctl --user status apiadmin`)
- [ ] `loginctl enable-linger "$USER"` ejecutado para que sobreviva al cierre de sesión
- [ ] Logs revisados sin errores
- [ ] Reverse proxy (Nginx) y HTTPS coordinados con el administrador si se necesita dominio público
- [ ] Backups de BD programados

---

## 12. Versionado

```bash
# Cambiar versión en app/main.py
# Luego hacer commit
git tag v1.0.0
git push origin v1.0.0
```

---

## 13. Métricas de Analíticas (12 endpoints)

1. ✅ Total de usuarios
2. ✅ Usuarios activos (por período)
3. ✅ Tiempo de pantalla (por edad)
4. ✅ Top 5 apps
5. ✅ Resumen de desafíos
6. ✅ Resumen de tareas
7. ✅ Tareas por estado
8. ✅ Usuarios por dispositivo
9. ✅ Período de registros
10. ✅ Edad promedio
11. ✅ Distribución por género
12. ✅ Distribución por país

---

## 14. Notas de Seguridad

✅ **Protecciones implementadas:**
- ✅ Contraseñas hasheadas con bcrypt (12 rounds)
- ✅ Tokens firmados con HMAC
- ✅ Expiración a medianoche (sesiones cortas)
- ✅ Consultas SQL parametrizadas
- ✅ Validación Pydantic
- ✅ Conexiones pooled (psycopg)

❌ **Pendientes:**
- ❌ Rate limiting en login
- ❌ Logs de auditoría
- ❌ 2FA (autenticación doble factor)
- ❌ IP whitelisting

---

## 15. Variables de Entorno Completas

```
# PostgreSQL
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=anti_procrastinacion
POSTGRES_USER=analytics_user
POSTGRES_PASSWORD=tu-contraseña

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

# Cache TTLs (segundos)
CACHE_TTL_DEFAULT=600
CACHE_TTL_REALTIME=300
CACHE_TTL_SLOW=900

# Admin por defecto
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=$2b$12$...

# Configuración
ENVIRONMENT=development
DEFAULT_CLIENT_TIMEZONE=America/Argentina/Buenos_Aires
ETL_CACHE_INVALIDATION_SECRET=tu-secret-muy-seguro
```

---

## 16. Próximos Pasos

1. ✅ Desplegar PostgreSQL/Redis nativos (Miniforge) o `docker-compose up -d` si hay Docker
2. ✅ Configurar `.env`
3. ✅ Instalar dependencias: `pip install -r requirements.txt`
4. ✅ Iniciar API: `uvicorn app.main:app --reload`
5. ✅ Probar endpoints en Swagger: http://localhost:8000/docs
6. ✅ Integrar con Panel Admin (React frontend)
7. ✅ Configurar CORS para frontend
8. ✅ Implementar autenticación JWT mejorada (fase 2)
9. ✅ Agregar rate limiting (fase 2)
10. ✅ Implementar 2FA (fase 3)

---

## 17. Recursos Útiles

| Recurso | URL |
|---------|-----|
| FastAPI Docs | https://fastapi.tiangolo.com |
| PostgreSQL Docs | https://www.postgresql.org/docs |
| Redis Docs | https://redis.io/documentation |
| bcrypt | https://github.com/pyca/bcrypt |
| Pydantic | https://docs.pydantic.dev |
| IANA Timezones | https://en.wikipedia.org/wiki/List_of_tz_database_time_zones |

