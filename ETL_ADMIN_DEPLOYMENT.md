# Guía de Deployment - ETL Admin (Analytics + API)

> ⚠️ **Deployment en Ubuntu sin sudo:** este documento prioriza **PostgreSQL y Redis
> nativos** instalados con Miniforge (conda-forge), que no requieren privilegios de
> administrador. Seguir primero
> [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md). Las secciones de Docker Compose,
> Systemd de sistema y Nginx quedan marcadas como alternativa solo si ya están disponibles.

## ¿Qué es ETL_Admin?

Es el **backend de analíticas del Panel de Administración** que:

1. **Extrae datos** de Firebase/Firestore (ETL idempotente)
2. **Carga** en PostgreSQL con modelo en estrella (data warehouse)
3. **Cachea** resultados en Redis (5-15 min TTL)
4. **Expone métricas** via API REST (FastAPI)
5. **Sirve Panel Admin** (React) con 13 reportes diferentes

---

## Stack Tecnológico

| Componente | Versión | Propósito |
|-----------|---------|----------|
| Python | 3.11+ | Runtime |
| FastAPI | (últimas) | API REST |
| PostgreSQL | 16-alpine | Almacenamiento persistente |
| Redis | 7-alpine | Caché (read-through) |
| psycopg | 3.2.1 | Driver PostgreSQL |
| firebase-admin | 6.5.0 | Lectura de Firestore |
| pydantic | (última) | Validación de datos |

---

## Requisitos Previos

- **Python 3.11+** (con pip) — normalmente ya viene instalado en Ubuntu, sin sudo
- **PostgreSQL 16+** — nativo vía **Miniforge/conda-forge** (sin sudo) o Docker si ya está disponible
- **Redis 7+** — nativo vía **Miniforge/conda-forge** (sin sudo) o Docker si ya está disponible
- Archivo `firebase-service-account.json` (credenciales Firebase)
- Acceso a Firestore con datos de usuarios, tareas, desafíos y grupos

---

## Arquitectura de Datos

```
Firestore (datos de app móvil)
        ↓
   ETL (upsert idempotente)
        ↓
PostgreSQL (6 tablas: 1 dimensión + 5 hechos)
        ↓
Redis Cache (admin:analytics:* con TTL 5-15 min)
        ↓
FastAPI Service (/api/admin/analytics/*)
        ↓
Panel Admin (React)
```

### Tablas PostgreSQL

| Tabla | Propósito | Clave Única |
|-------|-----------|-----------|
| `dim_users` | Perfil de usuarios | `user_id` |
| `fact_user_activity` | Actividad diaria por usuario | `(user_id, activity_date)` |
| `fact_app_usage` | Minutos por app/día/usuario | `(user_id, usage_date, package_name)` |
| `fact_challenges` | Desafíos por usuario | `(user_id, challenge_id)` |
| `fact_tasks` | Tareas por usuario | `(user_id, task_id)` |
| `fact_user_groups` | Membresías a grupos | `(user_id, group_id, joined_at)` |

---

## 1. Instalación Local (Sin Docker)

### 1.1 Instalar dependencias Python
```bash
cd Analitycs/service
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# Instalar paquetes
pip install -r requirements.txt
```

### 1.2 Configurar PostgreSQL

**Ubuntu sin sudo** (PostgreSQL nativo vía Miniforge — ver
[UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md), sección 4.3):
```bash
conda activate infra
pg_ctl -D ~/data/pgdata status || pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5432" start

# Crear base de datos (el rol analytics_user ya se creó en el setup de entorno)
createdb -h localhost -p 5432 -U analytics_user anti_procrastinacion

# Cargar esquema
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion -f ../tablaGeneralAdmin.sql
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion -f ../cache.sql
```

**Con privilegios de administrador** (PostgreSQL instalado por el sistema):
```bash
createdb -U postgres anti_procrastinacion
psql -U postgres -d anti_procrastinacion -f ../tablaGeneralAdmin.sql
psql -U postgres -d anti_procrastinacion -f ../cache.sql
```

### 1.3 Configurar Redis

**Ubuntu sin sudo** (Redis nativo vía Miniforge):
```bash
conda activate infra
mkdir -p ~/data/redis
redis-server --port 6379 --dir ~/data/redis --daemonize yes --pidfile ~/data/redis/redis.pid
redis-cli -p 6379 ping   # PONG
```

**Con privilegios normales:**
```bash
# Linux/macOS
redis-server

# Windows (con WSL recomendado)
wsl redis-server
```

### 1.4 Configurar variables de entorno
```bash
cp ../.env.example .env
# Editar .env con credenciales reales
```

Contenido de `.env`:
```
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=anti_procrastinacion
POSTGRES_USER=analytics_user
POSTGRES_PASSWORD=tu-contraseña

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0

CACHE_TTL_DEFAULT=600
CACHE_TTL_REALTIME=300
CACHE_TTL_SLOW=900

FIREBASE_CREDENTIALS_PATH=./firebase-service-account.json
```

---

## 2. Instalación con Docker Compose (alternativa — solo si Docker ya está disponible sin sudo)

> Si no tenés Docker disponible sin sudo, usá la sección **1. Instalación Local (Sin
> Docker)** de arriba — PostgreSQL y Redis nativos vía Miniforge cumplen la misma función.

### 2.1 Configurar archivo `.env`
```bash
cd Analitycs
cp .env.example .env

# Editar .env si es necesario
```

### 2.2 Iniciar servicios
```bash
docker-compose up -d
```

Verifica:
```bash
docker-compose ps
```

Debe mostrar:
- ✅ analytics_postgres: Up
- ✅ analytics_redis: Up

### 2.3 Verificar conexión a PostgreSQL
```bash
# Acceder a PostgreSQL
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion

# Dentro de psql:
\dt           # Ver todas las tablas
\q            # Salir
```

### 2.4 Verificar Redis
```bash
docker exec -it analytics_redis redis-cli ping
# Resultado: PONG
```

---

## 3. Ejecutar el ETL

El ETL carga datos de Firestore a PostgreSQL.

### 3.1 Preparar credenciales Firebase
```bash
# Descargar desde Firebase Console:
# Configuración → Cuentas de servicio → Generar nueva clave privada

# Colocar en:
Analitycs/service/firebase-service-account.json
```

### 3.2 Ejecutar ETL manualmente
```bash
cd Analitycs/service

# Activar entorno
source .venv/bin/activate  # Linux/macOS
# O .venv\Scripts\activate en Windows

# Ejecutar
python -m app.etl.etl_firestore_to_postgres
```

**Resultado esperado:**
```
✓ Firebase connection OK
✓ Extracting users...
✓ Loading dim_users... (N registros)
✓ Loading fact_user_activity... (N registros)
✓ Loading fact_app_usage... (N registros)
✓ Loading fact_tasks... (N registros)
✓ Invalidating Redis cache...
✓ ETL completed successfully!
```

### 3.3 Validar diagnóstico Firebase
```bash
python check_firebase_connection.py
```

---

## 4. Ejecutar API Analytics

### 4.1 Desarrollo (con auto-reload)
```bash
cd Analitycs/service

# Activar entorno
source .venv/bin/activate

# Ejecutar servidor
uvicorn app.main:app --reload --port 8000
```

**Acceder:**
- 🌐 API: http://localhost:8000
- 📚 Documentación Swagger: http://localhost:8000/docs
- 🏥 Health Check: http://localhost:8000/health

### 4.2 Producción (sin auto-reload)
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

---

## 5. Endpoints de Analytics API

### Usuarios
```bash
# Total de usuarios registrados
curl http://localhost:8000/api/admin/analytics/users/total

# Usuarios activos por período
curl "http://localhost:8000/api/admin/analytics/users/active?period=day&period_key=2026-12-14"
curl "http://localhost:8000/api/admin/analytics/users/active?period=week&period_key=2026-W50"
curl "http://localhost:8000/api/admin/analytics/users/active?period=month&period_key=2026-12"
curl "http://localhost:8000/api/admin/analytics/users/active?period=total"
```

### Tiempo de pantalla
```bash
# Promedio por rango de edad
curl "http://localhost:8000/api/admin/analytics/screen-time/age-range?min_age=18&max_age=25"
```

### Aplicaciones
```bash
# Top 5 apps por tiempo promedio
curl http://localhost:8000/api/admin/analytics/apps/top5
```

### Desafíos
```bash
# Resumen: total, promedio, % completados
curl http://localhost:8000/api/admin/analytics/challenges/summary
```

### Tareas
```bash
# Resumen: promedio, % completadas
curl http://localhost:8000/api/admin/analytics/tasks/summary

# Por estado
curl "http://localhost:8000/api/admin/analytics/tasks/by-status?status=completed"
curl "http://localhost:8000/api/admin/analytics/tasks/by-status?status=pending"
curl "http://localhost:8000/api/admin/analytics/tasks/by-status?status=all"
```

### Dispositivos
```bash
# Conteo por tipo de dispositivo
curl http://localhost:8000/api/admin/analytics/devices
```

### Registros
```bash
# Usuarios registrados en período
curl "http://localhost:8000/api/admin/analytics/registration-period?period=last_week"
curl "http://localhost:8000/api/admin/analytics/registration-period?period=last_month"
curl "http://localhost:8000/api/admin/analytics/registration-period?period=all"
```

### Demográficos
```bash
# Edad promedio
curl http://localhost:8000/api/admin/analytics/age/average

# Porcentaje por género
curl http://localhost:8000/api/admin/analytics/gender

# Porcentaje por país (global)
curl http://localhost:8000/api/admin/analytics/country

# Porcentaje para país específico
curl "http://localhost:8000/api/admin/analytics/country?country=Argentina"
```

---

## 6. Testing

### 6.1 Unit Tests
```bash
cd Analitycs/service

# Ejecutar todos los tests
pytest

# Con cobertura
pytest --cov=app --cov-report=html
```

### 6.2 Test de transformers (ETL)
```bash
pytest tests/test_transformers.py -v
```

---

## 7. Programar ETL con Cron (Linux/macOS)

### 7.1 Crear script de ejecución
```bash
# Crear archivo run_etl.sh
cat > Analitycs/service/run_etl.sh << 'EOF'
#!/bin/bash
cd /ruta/a/ETL_Admin/Analitycs/service
source .venv/bin/activate
python -m app.etl.etl_firestore_to_postgres >> logs/etl.log 2>&1
EOF

chmod +x Analitycs/service/run_etl.sh
```

### 7.2 Programar con cron
```bash
# Editar crontab (no requiere sudo, es tu propio crontab de usuario)
crontab -e

# Agregar línea: ejecutar cada 12 horas (a las 0:00 y 12:00)
0 */12 * * * /ruta/a/ETL_Admin/Analitycs/service/run_etl.sh
```

Si `cron` no está disponible para tu usuario en esta máquina, usar un timer de
`systemd --user` como alternativa (no requiere sudo):
```bash
cat > ~/.config/systemd/user/etl-admin.timer << 'EOF'
[Unit]
Description=Ejecutar ETL Admin cada 12 horas

[Timer]
OnBootSec=5min
OnUnitActiveSec=12h

[Install]
WantedBy=timers.target
EOF

cat > ~/.config/systemd/user/etl-admin.service << EOF
[Unit]
Description=ETL Admin (Firestore -> PostgreSQL)

[Service]
Type=oneshot
WorkingDirectory=%h/ETL_Admin/Analitycs/service
ExecStart=%h/ETL_Admin/Analitycs/service/.venv/bin/python -m app.etl.etl_firestore_to_postgres
EOF

systemctl --user daemon-reload
systemctl --user enable --now etl-admin.timer
loginctl enable-linger "$USER"
```

### 7.3 Verificar logs
```bash
tail -f Analitycs/service/logs/etl.log
```

---

## 8. Monitoreo y Logs

### 8.1 Logs del servicio
```bash
# En desarrollo (stdout)
# Verás todos los logs en la terminal

# En producción (archivo)
tail -f Analitycs/service/logs/app.log
```

### 8.2 Verificar cache Redis
```bash
# Nativo (sin sudo, vía Miniforge)
redis-cli -p 6379

# O con Docker (alternativa, si está disponible)
docker exec -it analytics_redis redis-cli

# Ver todas las claves
> KEYS admin:analytics:*

# Ver valor de una clave
> GET admin:analytics:users:total

# Ver tiempo de expiración
> TTL admin:analytics:users:total

# Salir
> EXIT
```

### 8.3 Consultas PostgreSQL
```bash
# Nativo (sin sudo, vía Miniforge)
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion

# O con Docker (alternativa, si está disponible)
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion

# Ver filas
> SELECT COUNT(*) FROM dim_users;
> SELECT COUNT(*) FROM fact_tasks;

# Ver usuarios activos
> SELECT COUNT(DISTINCT user_id) FROM fact_user_activity WHERE activity_date = '2026-12-14';

> \q
```

---

## 9. Troubleshooting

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

### 2. Error: "Authentication failed" PostgreSQL
```bash
# Verificar credenciales en .env
cat .env | grep POSTGRES

# Nativo: reiniciar con credenciales correctas
pg_ctl -D ~/data/pgdata restart
psql -h localhost -p 5432 -U postgres -c "ALTER USER analytics_user WITH PASSWORD 'nueva-clave';"

# Con Docker (alternativa, si está disponible)
docker-compose down
docker-compose up -d
```

### 3. Error: Firebase credentials file not found
```bash
# Verificar ubicación
ls -la Analitycs/service/firebase-service-account.json

# Si no existe, descargar desde Firebase Console
# Configuración → Cuentas de servicio → Generar nueva clave
```

### 4. Error: "No such table: dim_users"
```bash
# El esquema no se cargó. Cargar manualmente (nativo, sin sudo):
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion \
  < Analitycs/tablaGeneralAdmin.sql
psql -h localhost -p 5432 -U analytics_user -d anti_procrastinacion \
  < Analitycs/cache.sql

# Con Docker (alternativa, si está disponible)
docker exec -it analytics_postgres psql -U analytics_user -d anti_procrastinacion \
  < Analitycs/tablaGeneralAdmin.sql
```

### 5. Puerto 5432 ya en uso
```bash
# Nativo: arrancar PostgreSQL en otro puerto
pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5433" start

# Actualizar .env
POSTGRES_PORT=5433

# Con Docker (alternativa)
docker-compose down
docker-compose up -d
```

### 6. Redis connection refused
```bash
# Nativo: verificar Redis
redis-cli -p 6379 ping

# Si falla, reiniciar
redis-cli -p 6379 shutdown 2>/dev/null
redis-server --port 6379 --dir ~/data/redis --daemonize yes

# Con Docker (alternativa)
docker exec -it analytics_redis redis-cli ping
docker-compose restart redis
```

### 7. API responde 500
```bash
# Ver logs detallados
docker-compose logs -f

# O en desarrollo:
# Los errores aparecen en la terminal donde ejecutas uvicorn
```

### 8. ETL tarda demasiado
```bash
# Verifica cantidad de datos en Firestore
# El ETL es idempotente: OK ejecutarlo múltiples veces

# Para debug:
python -m app.etl.etl_firestore_to_postgres --debug
```

---

## 10. Deployment en Producción

### 10.1 Sin sudo (Ubuntu, systemd de usuario — ruta recomendada en esta máquina)
```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/analytics-api.service << EOF
[Unit]
Description=Analytics API Service (ETL Admin)
After=network.target

[Service]
Type=simple
WorkingDirectory=%h/ETL_Admin/Analitycs/service
Environment="PATH=%h/ETL_Admin/Analitycs/service/.venv/bin"
ExecStart=%h/ETL_Admin/Analitycs/service/.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now analytics-api
systemctl --user status analytics-api
loginctl enable-linger "$USER"   # para que siga corriendo tras cerrar sesión
```

### 10.2 Con Docker Compose (alternativa — solo si Docker ya está disponible sin sudo)
```bash
# Configurar variables de producción
cp .env.example .env
# Editar .env con valores seguros

# Iniciar servicios
docker-compose -f docker-compose.yml up -d

# Verificar
docker-compose logs -f
```

### 10.3 Con Systemd de sistema (requiere sudo — solo si lo tenés disponible)
```bash
sudo tee /etc/systemd/system/analytics-api.service > /dev/null << EOF
[Unit]
Description=Analytics API Service
After=network.target

[Service]
Type=simple
WorkingDirectory=/ruta/a/ETL_Admin/Analitycs/service
Environment="PATH=/ruta/a/ETL_Admin/Analitycs/service/.venv/bin"
ExecStart=/ruta/a/ETL_Admin/Analitycs/service/.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable analytics-api
sudo systemctl start analytics-api
sudo systemctl status analytics-api
```

### 10.4 Reverse proxy / HTTPS con Nginx (requiere sudo — no disponible en esta máquina)

> Configurar Nginx como reverse proxy en el puerto 80/443 y generar certificados con
> certbot requiere `sudo` (escritura en `/etc/nginx`, `/etc/letsencrypt`, bind a puertos
> privilegiados). **Sin sudo**, la API queda expuesta directamente en el puerto 8000; para
> acceder con HTTPS/dominio público hay dos caminos:
>
> 1. Pedirle a quien administra la máquina que configure el reverse proxy (bloque de
>    ejemplo abajo) apuntando a `localhost:8000`.
> 2. Acceder vía túnel SSH mientras tanto: `ssh -L 8000:localhost:8000 usuario@maquina` y
>    usar `http://localhost:8000` desde tu propia máquina.

```nginx
upstream analytics_api {
    server localhost:8000;
}

server {
    listen 80;
    server_name analytics.midominio.com;

    location /api/admin/analytics/ {
        proxy_pass http://analytics_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /docs {
        proxy_pass http://analytics_api;
    }
}
```

---

## 11. Checklist Previo a Producción

- [ ] Python 3.11+ disponible (`python3 --version`)
- [ ] PostgreSQL y Redis nativos corriendo (Miniforge) o Docker si está disponible
- [ ] `.env` configurado con credenciales reales
- [ ] `firebase-service-account.json` descargado y en lugar correcto
- [ ] Conexión a PostgreSQL verificada
- [ ] Conexión a Redis verificada
- [ ] `pytest` pasados todos
- [ ] ETL ejecutado manualmente exitosamente
- [ ] API responde en `/health`
- [ ] Endpoints de analytics responden correctamente
- [ ] Unidad `systemd --user` creada y habilitada (`systemctl --user status analytics-api`)
- [ ] `loginctl enable-linger "$USER"` ejecutado para que sobreviva al cierre de sesión
- [ ] Logs revisados sin errores
- [ ] ETL programado cada 12 horas (cron de usuario o `systemd --user` timer)
- [ ] Reverse proxy (Nginx) coordinado con el administrador, si se necesita HTTPS/dominio

---

## 12. Versionado y Cambios

Para cambiar versión:
```bash
cd Analitycs/service

# Editar __version__ en app/main.py
# Luego hacer commit
git tag v1.0.0
git push origin v1.0.0
```

---

## 13. Métricas Disponibles (13 total)

1. ✅ Total de usuarios registrados
2. ✅ Usuarios activos (por día/semana/mes)
3. ✅ Tiempo de pantalla promedio (por rango de edad)
4. ✅ Top 5 apps (por tiempo promedio)
5. ✅ Total de desafíos
6. ✅ Desafíos completados (%)
7. ✅ Tareas promedio por usuario
8. ✅ Tareas completadas (%)
9. ✅ Conteo de tareas (completadas/pendientes)
10. ✅ Usuarios por dispositivo
11. ✅ Usuarios por período de registro
12. ✅ Edad promedio
13. ✅ Distribución por género y país

---

## 14. Notas de Seguridad

✅ **Protecciones implementadas:**
- ✅ Consultas SQL parametrizadas (previene SQL injection)
- ✅ Validación Pydantic en DTOs
- ✅ Conexiones pooled (psycopg)
- ✅ Redis sin autenticación por defecto (usar firewall)

❌ **Pendientes:**
- ❌ Autenticación de API (bearer token / JWT)
- ❌ Rate limiting
- ❌ Logs de auditoría
- ❌ Encriptación TLS en tránsito

---

## 15. Recursos Útiles

| Recurso | URL |
|---------|-----|
| FastAPI Docs | https://fastapi.tiangolo.com |
| PostgreSQL Docs | https://www.postgresql.org/docs |
| Redis Docs | https://redis.io/documentation |
| Firebase Admin Python | https://firebase.google.com/docs/database/admin/start |
| Pydantic | https://docs.pydantic.dev |

---

## 16. Próximos Pasos

1. ✅ Desplegar servicios: `docker-compose up -d`
2. ✅ Configurar Firebase credentials
3. ✅ Ejecutar ETL: `python -m app.etl.etl_firestore_to_postgres`
4. ✅ Iniciar API: `uvicorn app.main:app --reload`
5. ✅ Verificar en Swagger: http://localhost:8000/docs
6. ✅ Integrar con Panel Admin (React)
7. ✅ Programar ETL con cron (cada 12 horas)
8. ✅ Configurar autenticación (fase 2)
9. ✅ Monitoreo y alertas (fase 3)

