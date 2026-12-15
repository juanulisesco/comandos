# Guía de Deployment - Módulo de Eventos

> ⚠️ **Deployment en Ubuntu sin sudo:** este documento prioriza la **instalación nativa**
> (JAR + RabbitMQ vía Miniforge), que no requiere privilegios de administrador. Seguir
> primero [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md). Las secciones de Docker
> quedan como alternativa **solo si ya están disponibles en la máquina** (Docker ya
> instalado y tu usuario en el grupo `docker`).

## Requisitos Previos

- Java Development Kit (JDK) 21 — instalar con **SDKMAN** si no hay sudo (`sdk install java 21.0.5-tem`)
- Maven 3.9 o superior — `sdk install maven`
- RabbitMQ instalado y ejecutándose — vía **Miniforge/conda-forge** si no hay sudo (ver guía de entorno)
- Cuenta de Firebase configurada con Firestore habilitado
- Archivo de credenciales de Firebase (service account JSON)
- Docker (opcional, **solo si ya está disponible sin sudo** en esta máquina)

---

## Configuración de Variables de Entorno

### 1. Crear archivo `.env`
Copiar desde `.env.example` y completar:

```bash
cp .env.example .env
```

### 2. Variables Obligatorias
```
FIREBASE_PROJECT_ID=tu-proyecto-firebase
FIREBASE_SERVICE_ACCOUNT_JSON=base64-del-json-de-credenciales
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USER=guest
RABBITMQ_PASS=guest
```

### 3. Variables Opcionales (Aviso de Racha en Riesgo)
```
STREAK_AT_RISK_ENABLED=false
STREAK_AT_RISK_HOUR=20
STREAK_AT_RISK_ZONE=America/Argentina/Buenos_Aires
STREAK_AT_RISK_INTERVAL_MS=900000
```

### 4. Generar credenciales Firebase (Base64)
```bash
# Descargar service account JSON desde Firebase Console
# Configuración del proyecto → Cuentas de servicio → Generar nueva clave privada

# Linux
base64 -w 0 service-account.json > firebase_encoded.txt

# macOS
base64 -i service-account.json > firebase_encoded.txt

# Windows (PowerShell)
[Convert]::ToBase64String([System.IO.File]::ReadAllBytes("service-account.json")) | Out-File firebase_encoded.txt

# Pegar el contenido en FIREBASE_SERVICE_ACCOUNT_JSON
```

---

## Compilación y Build

### 1. Limpiar proyecto
```bash
mvn clean
```

### 2. Compilar proyecto
```bash
mvn compile
```

### 3. Build JAR (sin tests)
```bash
mvn package -DskipTests
```

### 4. Build JAR (ejecutar tests)
```bash
mvn package
```

**Resultado:** `target/mtn-eventos-0.0.1-SNAPSHOT.jar`

---

## RabbitMQ sin sudo (requisito antes de ejecutar la app)

```bash
conda activate infra   # entorno creado en UBUNTU_SIN_SUDO_SETUP.md
export RABBITMQ_MNESIA_BASE=~/data/rabbitmq/mnesia
export RABBITMQ_LOG_BASE=~/data/rabbitmq/log
mkdir -p "$RABBITMQ_MNESIA_BASE" "$RABBITMQ_LOG_BASE"

rabbitmq-server -detached
rabbitmqctl status
```

---

## Ejecución Local (Sin Docker)

### 1. Cargar variables de entorno
```bash
# Linux/macOS
export FIREBASE_PROJECT_ID=tu-proyecto
export FIREBASE_SERVICE_ACCOUNT_JSON=$(cat firebase_encoded.txt)
export RABBITMQ_HOST=localhost
export RABBITMQ_PORT=5672
export RABBITMQ_USER=guest
export RABBITMQ_PASS=guest

# O usando archivo .env
set -a; source .env; set +a
```

```bash
# Windows (PowerShell)
$env:FIREBASE_PROJECT_ID="tu-proyecto"
$env:FIREBASE_SERVICE_ACCOUNT_JSON=[System.IO.File]::ReadAllText("firebase_encoded.txt")
$env:RABBITMQ_HOST="localhost"
$env:RABBITMQ_PORT="5672"
$env:RABBITMQ_USER="guest"
$env:RABBITMQ_PASS="guest"
```

### 2. Ejecutar aplicación (Desarrollo)
```bash
mvn spring-boot:run
```

### 3. Ejecutar JAR compilado
```bash
java -jar target/mtn-eventos-0.0.1-SNAPSHOT.jar
```

### 4. Mantenerlo corriendo sin sudo (systemd de usuario)
```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/modulo-eventos.service << EOF
[Unit]
Description=Modulo de Eventos
After=network.target

[Service]
Type=simple
WorkingDirectory=%h/Modulo-eventos
EnvironmentFile=%h/Modulo-eventos/.env
ExecStart=%h/.sdkman/candidates/java/21.0.5-tem/bin/java -jar target/mtn-eventos-0.0.1-SNAPSHOT.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now modulo-eventos
loginctl enable-linger "$USER"   # para que siga corriendo tras cerrar sesión
```

---

## Testing

### 1. Ejecutar todos los tests
```bash
mvn test
```

### 2. Ejecutar test específico
```bash
mvn test -Dtest=NombreDelTestClass
```

### 3. Ejecutar sin usar red (offline)
```bash
mvn test -o
```

---

## Deployment con Docker (alternativa — solo si Docker ya está disponible sin sudo)

### 1. Compilar imagen Docker
```bash
docker build -t mtn-eventos:latest .
```

### 2. Ejecutar contenedor
```bash
docker run -d \
  --name eventos \
  -e FIREBASE_PROJECT_ID=tu-proyecto \
  -e FIREBASE_SERVICE_ACCOUNT_JSON=$(cat firebase_encoded.txt) \
  -e RABBITMQ_HOST=rabbitmq \
  -e RABBITMQ_PORT=5672 \
  -e RABBITMQ_USER=guest \
  -e RABBITMQ_PASS=guest \
  -e STREAK_AT_RISK_ENABLED=false \
  mtn-eventos:latest
```

### 3. Ejecutar con archivo .env
```bash
docker run -d \
  --name eventos \
  --env-file .env \
  -e RABBITMQ_HOST=rabbitmq \
  mtn-eventos:latest
```

### 4. Ver logs
```bash
docker logs -f eventos
```

### 5. Detener contenedor
```bash
docker stop eventos
```

### 6. Eliminar contenedor
```bash
docker rm eventos
```

---

## Deployment con Docker Compose (alternativa — solo si Docker ya está disponible sin sudo)

### 1. Crear `docker-compose.yml`
```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3.13-management
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - eventos-network

  eventos:
    build: .
    environment:
      FIREBASE_PROJECT_ID: ${FIREBASE_PROJECT_ID}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${FIREBASE_SERVICE_ACCOUNT_JSON}
      RABBITMQ_HOST: rabbitmq
      RABBITMQ_PORT: 5672
      RABBITMQ_USER: guest
      RABBITMQ_PASS: guest
      STREAK_AT_RISK_ENABLED: ${STREAK_AT_RISK_ENABLED:-false}
      STREAK_AT_RISK_HOUR: ${STREAK_AT_RISK_HOUR:-20}
      STREAK_AT_RISK_ZONE: ${STREAK_AT_RISK_ZONE:-America/Argentina/Buenos_Aires}
      STREAK_AT_RISK_INTERVAL_MS: ${STREAK_AT_RISK_INTERVAL_MS:-900000}
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - eventos-network
    # Sin puertos expuestos (servicio headless)

networks:
  eventos-network:
    driver: bridge
```

### 2. Iniciar stack
```bash
docker-compose up -d
```

### 3. Ver logs
```bash
docker-compose logs -f eventos
```

### 4. Detener stack
```bash
docker-compose down
```

### 5. Limpiar volúmenes y datos
```bash
docker-compose down -v
```

---

## Deployment Integrado (Eventos + Notificaciones) — alternativa Docker, solo si está disponible sin sudo

### 1. Crear `docker-compose-full.yml`
```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3.13-management
    ports:
      - "5672:5672"
      - "15672:15672"
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 30s
      timeout: 10s
      retries: 5
    networks:
      - eventos-network

  eventos:
    build: ./Modulo-eventos
    environment:
      FIREBASE_PROJECT_ID: ${FIREBASE_PROJECT_ID}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${FIREBASE_SERVICE_ACCOUNT_JSON}
      RABBITMQ_HOST: rabbitmq
      RABBITMQ_PORT: 5672
      RABBITMQ_USER: guest
      RABBITMQ_PASS: guest
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - eventos-network

  notificaciones:
    build: ./Modulo-notificaciones
    environment:
      FIREBASE_PROJECT_ID: ${FIREBASE_PROJECT_ID}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${FIREBASE_SERVICE_ACCOUNT_JSON}
      RABBITMQ_HOST: rabbitmq
      RABBITMQ_PORT: 5672
      RABBITMQ_USER: guest
      RABBITMQ_PASS: guest
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - eventos-network

networks:
  eventos-network:
    driver: bridge
```

### 2. Iniciar stack completo
```bash
docker-compose -f docker-compose-full.yml up -d
```

---

## Maven Comandos Útiles

### 1. Ver árbol de dependencias
```bash
mvn dependency:tree
```

### 2. Validar dependencias desactualizadas
```bash
mvn versions:display-dependency-updates
```

### 3. Limpiar cache local de Maven
```bash
rm -rf ~/.m2/repository/com/mtn
mvn clean install -U
```

### 4. Build con logs detallados
```bash
mvn clean package -X
```

### 5. Instalar dependencias sin build
```bash
mvn dependency:resolve
```

---

## Troubleshooting

### 1. Error: "Falta la variable de entorno FIREBASE_PROJECT_ID"
```bash
# Verificar que todas las variables estén configuradas
echo $FIREBASE_PROJECT_ID
echo $RABBITMQ_HOST

# Recargar desde .env
set -a; source .env; set +a
```

### 2. Error de conexión a RabbitMQ
```bash
# Sin sudo (RabbitMQ nativo vía Miniforge)
conda activate infra
rabbitmqctl status

# Si no está corriendo, iniciarlo
export RABBITMQ_MNESIA_BASE=~/data/rabbitmq/mnesia
export RABBITMQ_LOG_BASE=~/data/rabbitmq/log
rabbitmq-server -detached

# Si usás Docker (alternativa, solo si ya está disponible)
docker ps | grep rabbitmq
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management

# Verificar conexión
telnet localhost 5672
```

### 3. Error de credenciales Firebase
```bash
# Verificar que el JSON esté bien codificado
echo $FIREBASE_SERVICE_ACCOUNT_JSON | base64 -d | jq .

# Generar nuevas credenciales en Firebase Console
# Configuración → Cuentas de servicio → Generar nueva clave
```

### 4. Error "WebApplicationType.NONE" (sin puertos HTTP)
```bash
# Esto es NORMAL - el servicio no expone puertos HTTP
# Para verificar que está corriendo, revisar logs:
journalctl --user -u modulo-eventos -f      # si corre como systemd --user
docker logs eventos                          # si corre en Docker

# O si ejecutas localmente en primer plano:
# Verás mensajes sobre Firestore listeners y RabbitMQ
```

### 5. Puerto 5672 (RabbitMQ) ya en uso
```bash
# Cambiar puerto en variables de entorno
export RABBITMQ_PORT=5673

# O liberar puerto (Linux)
lsof -ti:5672 | xargs kill -9
```

### 6. Fallan los tests
```bash
# Ejecutar ignorando fallos para ver el error
mvn clean test -Dmaven.test.failure.ignore=true

# Generar reporte
mvn clean test surefire-report:report
```

### 7. Limpiar completamente
```bash
mvn clean
rm -rf target/

# Si usaste Docker (opcional)
docker rmi mtn-eventos:latest
docker system prune -a
```

---

## Checklist Previo a Producción

- [ ] `mvn clean test` ejecutado exitosamente
- [ ] Todas las variables de entorno obligatorias configuradas
- [ ] Firebase service account JSON válido (descargado recientemente)
- [ ] RabbitMQ (nativo vía Miniforge, o Docker si está disponible) accesible y ejecutándose
- [ ] JAR generado: `mvn clean package`
- [ ] Unidad `systemd --user` creada y habilitada (`systemctl --user status modulo-eventos`)
- [ ] `loginctl enable-linger "$USER"` ejecutado para que sobreviva al cierre de sesión
- [ ] Logs revisados sin errores
- [ ] Listeners de Firestore activados correctamente
- [ ] Eventos publicándose en RabbitMQ exitosamente

---

## Flujo Arquitectónico

```
Firestore (Cambios)
        ↓
[Módulo de Eventos]
    SnapshotListeners
        ↓
    RabbitMQ Queues:
    - ranking_changed
    - challenge_ended
    - challenge_started
    - streak_broken
    - member_joined
    - streak_milestone
    - streak_at_risk (opcional)
        ↓
[Módulo de Notificaciones]
        ↓
Firebase Cloud Messaging (FCM)
```

---

## Versionado

Para cambiar versión del proyecto:
```bash
mvn versions:set -DnewVersion=1.0.0
mvn versions:commit
```

---

## Dependencias Principales

| Librería | Versión | Propósito |
|----------|---------|----------|
| Spring Boot | 3.3.13 | Framework base |
| Java | 21 | Runtime |
| Firebase Admin SDK | 9.10.0 | Firestore + FCM |
| Spring AMQP | (incluido) | RabbitMQ |
| Lombok | (últimas) | Anotaciones |
| Jackson | (incluido) | JSON |

---

## Notas Importantes

✅ Servicio **headless** (sin puertos HTTP)
✅ Escucha cambios en **Firestore** en tiempo real
✅ Publica eventos en **RabbitMQ**
✅ **Sin Actuator** (no hay health checks HTTP)
✅ Falla rápido con mensaje claro si falta configuración
✅ Basado en **Java 21** (último LTS)
✅ En esta máquina (Ubuntu sin sudo): ejecutar **nativo** (JAR + RabbitMQ vía Miniforge +
  `systemd --user`); Docker/Alpine multi-stage son solo alternativas si ya están disponibles

---

## URLs Útiles

| Componente | URL/Puerto |
|-----------|-----------|
| RabbitMQ Management | http://localhost:15672 |
| RabbitMQ AMQP | localhost:5672 |
| Firebase Console | https://console.firebase.google.com |
