# Guía de Deployment - Módulo de Notificaciones

> ⚠️ **Deployment en Ubuntu sin sudo:** este documento prioriza la **instalación nativa**
> (JAR + RabbitMQ vía Miniforge), que no requiere privilegios de administrador. Seguir
> primero [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md). Las secciones de Docker y
> Kubernetes quedan como alternativa **solo si ya existen en la máquina** (Docker
> ya instalado y tu usuario en el grupo `docker`, o un clúster Kubernetes externo).

## Requisitos Previos

- Java Development Kit (JDK) 17 — instalar con **SDKMAN** si no hay sudo (`sdk install java 17.0.13-tem`)
- Maven 3.9 o superior — `sdk install maven`
- RabbitMQ instalado y ejecutándose — vía **Miniforge/conda-forge** si no hay sudo (ver guía de entorno)
- Cuenta de Firebase configurada
- Archivo de credenciales de Firebase (service account JSON)
- Docker (opcional, **solo si ya está disponible sin sudo** en esta máquina)

---

## Configuración de Variables de Entorno

### 1. Crear archivo `.env`
Copiar desde `.env.example` y completar:

```bash
cp .env.example .env
```

### 2. Contenido de `.env`
```
FIREBASE_PROJECT_ID=tu-proyecto-firebase
FIREBASE_SERVICE_ACCOUNT_JSON=base64-del-json-de-credenciales
RABBITMQ_HOST=localhost
RABBITMQ_PORT=5672
RABBITMQ_USER=guest
RABBITMQ_PASS=guest
```

### 3. Generar credenciales Firebase (Base64)
```bash
# Descargar service account JSON desde Firebase Console
# Luego convertir a Base64:
cat ruta/a/serviceAccountKey.json | base64

# Pegar el resultado en FIREBASE_SERVICE_ACCOUNT_JSON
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

**Resultado:** `target/notificaciones-0.0.1-SNAPSHOT.jar`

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

## Ejecución Local

### 1. Iniciar aplicación (Desarrollo)
```bash
mvn spring-boot:run
```

### 2. Ejecutar JAR compilado
```bash
java -jar target/notificaciones-0.0.1-SNAPSHOT.jar
```

### 3. Ejecutar con variables de entorno específicas
```bash
java -jar target/notificaciones-0.0.1-SNAPSHOT.jar \
  --FIREBASE_PROJECT_ID=mi-proyecto \
  --RABBITMQ_HOST=localhost \
  --RABBITMQ_PORT=5672
```

### 4. Mantenerlo corriendo sin sudo (systemd de usuario)
```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/modulo-notificaciones.service << EOF
[Unit]
Description=Modulo de Notificaciones
After=network.target

[Service]
Type=simple
WorkingDirectory=%h/Modulo-notificaciones
EnvironmentFile=%h/Modulo-notificaciones/.env
ExecStart=%h/.sdkman/candidates/java/17.0.13-tem/bin/java -jar target/notificaciones-0.0.1-SNAPSHOT.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now modulo-notificaciones
loginctl enable-linger "$USER"   # para que siga corriendo tras cerrar sesión
```

---

## Testing

### 1. Ejecutar todos los tests
```bash
mvn test
```

### 2. Ejecutar con reporte de cobertura
```bash
mvn clean test jacoco:report
```

### 3. Ejecutar test específico
```bash
mvn test -Dtest=NombreDelTestClass
```

---

## Deployment con Docker (alternativa — solo si Docker ya está disponible sin sudo)

> Esta sección requiere que Docker ya esté instalado en la máquina y que tu usuario
> pertenezca al grupo `docker` (o que exista Docker rootless configurado por un
> administrador). Si no es el caso, usar la sección **"Ejecución Local"** de arriba, que no
> necesita privilegios.

### 1. Compilar imagen Docker
```bash
docker build -t modulo-notificaciones:latest .
```

### 2. Ejecutar contenedor
```bash
docker run -d \
  --name notificaciones \
  -e FIREBASE_PROJECT_ID=tu-proyecto \
  -e FIREBASE_SERVICE_ACCOUNT_JSON=base64-credenciales \
  -e RABBITMQ_HOST=rabbitmq \
  -e RABBITMQ_PORT=5672 \
  -e RABBITMQ_USER=guest \
  -e RABBITMQ_PASS=guest \
  -p 8080:8080 \
  modulo-notificaciones:latest
```

### 3. Ver logs del contenedor
```bash
docker logs -f notificaciones
```

### 4. Detener contenedor
```bash
docker stop notificaciones
```

### 5. Eliminar contenedor
```bash
docker rm notificaciones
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

  notificaciones:
    build: .
    ports:
      - "8080:8080"
    environment:
      FIREBASE_PROJECT_ID: ${FIREBASE_PROJECT_ID}
      FIREBASE_SERVICE_ACCOUNT_JSON: ${FIREBASE_SERVICE_ACCOUNT_JSON}
      RABBITMQ_HOST: rabbitmq
      RABBITMQ_PORT: 5672
      RABBITMQ_USER: guest
      RABBITMQ_PASS: guest
      SPRING_PROFILES_ACTIVE: prod
    depends_on:
      rabbitmq:
        condition: service_healthy
    restart: unless-stopped
```

### 2. Iniciar stack completo
```bash
docker-compose up -d
```

### 3. Ver logs
```bash
docker-compose logs -f notificaciones
```

### 4. Detener stack
```bash
docker-compose down
```

---

## Deployment en Kubernetes (Opcional — clúster externo, no requiere sudo en esta máquina)

### 1. Crear imagen y subirla a registry
```bash
docker build -t tu-registry/modulo-notificaciones:1.0.0 .
docker push tu-registry/modulo-notificaciones:1.0.0
```

### 2. Crear ConfigMap para Firebase
```bash
kubectl create configmap firebase-config \
  --from-literal=FIREBASE_PROJECT_ID=tu-proyecto
```

### 3. Crear Secret para credenciales Firebase
```bash
kubectl create secret generic firebase-secret \
  --from-literal=FIREBASE_SERVICE_ACCOUNT_JSON=base64-credenciales
```

### 4. Aplicar manifiestos
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

---

## Maven Comandos Útiles

### 1. Ver dependencias
```bash
mvn dependency:tree
```

### 2. Validar dependencias desactualizadas
```bash
mvn versions:display-dependency-updates
```

### 3. Limpiar cache local
```bash
rm -rf ~/.m2/repository/com/antiprocrastinacion
mvn clean install -U
```

### 4. Build con logs detallados
```bash
mvn clean package -X
```

---

## Troubleshooting

### 1. Error de conexión a RabbitMQ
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
```

### 2. Error de credenciales Firebase
```bash
# Verificar que FIREBASE_SERVICE_ACCOUNT_JSON esté bien codificado
echo $FIREBASE_SERVICE_ACCOUNT_JSON | base64 -d | jq .

# Descargar nuevas credenciales desde Firebase Console
```

### 3. Puerto 8080 ya en uso
```bash
# Cambiar puerto en ejecución
java -jar target/notificaciones-0.0.1-SNAPSHOT.jar --server.port=8081

# O liberar puerto (Linux/Mac)
lsof -ti:8080 | xargs kill -9
```

### 4. Fallan los tests
```bash
# Ejecutar tests ignorando fallos (ver error)
mvn clean test -Dmaven.test.failure.ignore=true

# Generar reporte de test
mvn clean test surefire-report:report
```

### 5. Limpiar completamente
```bash
mvn clean
rm -rf target/

# Si usaste Docker (opcional)
docker rmi modulo-notificaciones:latest
```

---

## Checklist Previo a Producción

- [ ] `mvn clean test` ejecutado exitosamente
- [ ] Variables de entorno correctamente configuradas
- [ ] Firebase service account JSON válido y codificado en Base64
- [ ] RabbitMQ (nativo vía Miniforge, o Docker si está disponible) accesible y ejecutándose
- [ ] JAR generado: `mvn package`
- [ ] Unidad `systemd --user` creada y habilitada (`systemctl --user status modulo-notificaciones`)
- [ ] `loginctl enable-linger "$USER"` ejecutado para que sobreviva al cierre de sesión
- [ ] Logs revisados y sin errores
- [ ] Puerto 8080 accesible desde cliente
- [ ] Prueba de envío de notificaciones completada

---

## Versión y Cambios

**Versión actual:** 0.0.1-SNAPSHOT

Para cambiar versión:
```bash
mvn versions:set -DnewVersion=1.0.0
mvn versions:commit
```

---

## Dependencias Principales

- **Spring Boot:** 3.2.5
- **Java:** 17
- **RabbitMQ/Spring AMQP:** Consumer de mensajes
- **Firebase Admin SDK:** 9.2.0 (FCM + Firestore)
- **Lombok:** Anotaciones
- **Jackson:** Serialización JSON

---

## URLs y Puertos

| Componente | URL/Puerto | Propósito |
|-----------|-----------|----------|
| Aplicación | http://localhost:8080 | Servicio de notificaciones |
| RabbitMQ | http://localhost:15672 | Management UI (guest:guest) |
| RabbitMQ AMQP | localhost:5672 | Conexión de mensajes |

---

## Notas Importantes

- La aplicación es **headless** (sin interfaz web)
- Funciona como **consumer de RabbitMQ**
- Envía notificaciones via **Firebase Cloud Messaging (FCM)**
- Se conecta a **Firestore** para leer datos
- En esta máquina (Ubuntu sin sudo): ejecutar **nativo** (JAR + RabbitMQ vía Miniforge +
  `systemd --user`); Docker Compose/Kubernetes son solo alternativas si ya están disponibles
