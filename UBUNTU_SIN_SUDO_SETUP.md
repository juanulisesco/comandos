# Configuración del entorno Ubuntu SIN sudo

> Leer **primero**. Todas las demás guías de deployment (`*_DEPLOYMENT.md`) asumen que ya
> seguiste esta guía para tener Java, Node, PostgreSQL, Redis y RabbitMQ disponibles **sin
> privilegios de administrador**. Ningún comando de este documento ni de las guías de
> deployment requiere `sudo`, `apt install`, `systemctl` (sin `--user`) ni tocar `/etc`.

## 1. Por qué hace falta esta guía

En una Ubuntu normal, lo típico es `sudo apt install openjdk-21-jdk postgresql redis
rabbitmq-server docker.io nginx`. Sin `sudo` ninguno de esos comandos funciona. La
alternativa es instalar cada herramienta **dentro de tu carpeta de usuario** (`$HOME`),
con gestores de paquetes diseñados para eso:

| Necesidad | Herramienta sin sudo | Reemplaza a |
|---|---|---|
| Java (17 y 21), Maven, Gradle | **SDKMAN** | `apt install openjdk-*-jdk maven` |
| Node.js, npm, Firebase CLI | **nvm** | `apt install nodejs npm` |
| PostgreSQL, Redis, RabbitMQ (+ Erlang) | **Miniforge (conda-forge)** | `apt install postgresql redis-server rabbitmq-server` |
| Mantener servicios corriendo | **systemd --user** + `loginctl enable-linger` | `systemctl` (sin `--user`) |
| Compilar la app Android | **Android SDK cmdline-tools** (zip, sin instalador) | Android Studio / `apt install android-sdk` |
| Contenedores (Docker) | **Solo si ya existe** y tu usuario está en el grupo `docker` | `apt install docker.io` |
| Reverse proxy / HTTPS (Nginx, certbot) | **No disponible sin sudo** — ver sección 7 | `apt install nginx certbot` |

---

## 2. Java, Maven y Gradle con SDKMAN

SDKMAN se instala completo en `~/.sdkman`, no toca el sistema.

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Instalar ambas versiones de Java que usan los módulos del proyecto
sdk install java 17.0.13-tem      # Módulo de Notificaciones
sdk install java 21.0.5-tem       # Módulo de Eventos, Launcher

# Maven (lo requieren Notificaciones y Eventos)
sdk install maven
```

### Cambiar de versión de Java según el módulo
```bash
# Antes de compilar Modulo-notificaciones
sdk use java 17.0.13-tem
mvn -v     # confirmar que dice 17.x

# Antes de compilar Modulo-eventos o Launcher
sdk use java 21.0.5-tem
mvn -v     # confirmar que dice 21.x
```

`sdk use` solo afecta la sesión de terminal actual. Para fijar una versión por proyecto,
SDKMAN soporta un archivo `.sdkmanrc` (`sdk env init` dentro de la carpeta del proyecto).

---

## 3. Node.js, npm y Firebase CLI con nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source "$HOME/.nvm/nvm.sh"

nvm install --lts
nvm use --lts
node -v
npm -v
```

Con Node instalado vía `nvm`, el prefix global de `npm` queda dentro de `~/.nvm/...`, así
que `npm install -g` **ya funciona sin sudo**:

```bash
npm install -g firebase-tools
firebase --version
```

Si preferís no instalarlo globalmente, `npx firebase-tools <comando>` funciona igual sin
instalar nada (usa un caché temporal en `~/.npm`).

---

## 4. PostgreSQL, Redis y RabbitMQ con Miniforge (conda-forge)

### 4.1 Instalar Miniforge (una sola vez)
```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p "$HOME/miniforge3"
"$HOME/miniforge3/bin/conda" init bash
source ~/.bashrc
```

### 4.2 Crear el entorno con los tres servicios
```bash
conda create -n infra -c conda-forge postgresql=16 redis rabbitmq-server -y
conda activate infra
```

> `rabbitmq-server` en conda-forge trae **Erlang** como dependencia automáticamente; no
> hace falta instalarlo aparte.

### 4.3 PostgreSQL — inicializar y arrancar
```bash
mkdir -p ~/data/pgdata
initdb -D ~/data/pgdata -U postgres --auth=scram-sha-256 --pwfile=<(echo "postgres")

pg_ctl -D ~/data/pgdata -l ~/data/pgdata/server.log -o "-p 5432" start

# Crear rol y base para los módulos Analytics/Admin
createuser -h localhost -p 5432 -U postgres analytics_user
createdb   -h localhost -p 5432 -U postgres -O analytics_user anti_procrastinacion
psql -h localhost -p 5432 -U postgres -c "ALTER USER analytics_user WITH PASSWORD 'changeme';"
```

Parar PostgreSQL:
```bash
pg_ctl -D ~/data/pgdata stop
```

### 4.4 Redis — arrancar
```bash
mkdir -p ~/data/redis
redis-server --port 6379 --dir ~/data/redis --daemonize yes --pidfile ~/data/redis/redis.pid

redis-cli -p 6379 ping   # PONG
```

Parar Redis:
```bash
redis-cli -p 6379 shutdown
```

### 4.5 RabbitMQ — arrancar
RabbitMQ necesita que sus directorios de datos/log apunten a tu `$HOME` (por defecto
intenta usar `/var/lib/rabbitmq`, que requiere root):

```bash
export RABBITMQ_MNESIA_BASE=~/data/rabbitmq/mnesia
export RABBITMQ_LOG_BASE=~/data/rabbitmq/log
mkdir -p "$RABBITMQ_MNESIA_BASE" "$RABBITMQ_LOG_BASE"

rabbitmq-server -detached
rabbitmq-plugins enable rabbitmq_management   # UI en http://localhost:15672 (guest/guest)

rabbitmqctl status
```

Parar RabbitMQ:
```bash
rabbitmqctl stop
```

> Guardá las tres variables (`RABBITMQ_MNESIA_BASE`, `RABBITMQ_LOG_BASE`) en tu `~/.bashrc`
> para no tener que exportarlas en cada sesión.

---

## 5. Mantener los servicios corriendo sin sudo (systemd de usuario)

`systemctl` normal requiere privilegios para unidades del sistema (`/etc/systemd/system/`).
La alternativa sin sudo es **systemd de usuario** (`~/.config/systemd/user/`), que **sí**
podés administrar vos mismo con `systemctl --user`.

### 5.1 Habilitar que tus servicios de usuario sobrevivan al cierre de sesión
```bash
loginctl enable-linger "$USER"
```
Este comando **no necesita sudo** para tu propio usuario (política por defecto de
systemd/polkit). Sin este paso, los servicios `--user` se detienen ~10 segundos después de
cerrar tu última sesión SSH.

### 5.2 Ejemplo de unidad de usuario (PostgreSQL)
```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/postgres-infra.service << 'EOF'
[Unit]
Description=PostgreSQL (entorno infra, usuario)

[Service]
Type=forking
Environment=PATH=%h/miniforge3/envs/infra/bin:/usr/bin:/bin
ExecStart=%h/miniforge3/envs/infra/bin/pg_ctl -D %h/data/pgdata -l %h/data/pgdata/server.log -o "-p 5432" start
ExecStop=%h/miniforge3/envs/infra/bin/pg_ctl -D %h/data/pgdata stop
Restart=on-failure

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now postgres-infra
systemctl --user status postgres-infra
```

Repetí el mismo patrón para Redis, RabbitMQ, y luego para cada JAR/`uvicorn` de tus
módulos (reemplazando `ExecStart` por el comando correspondiente de cada guía). Cada doc
de deployment trae ya el bloque de unidad `--user` listo para copiar.

### 5.3 Comandos equivalentes sin sudo
| Con sudo (no disponible) | Sin sudo (usar esto) |
|---|---|
| `sudo systemctl enable --now x` | `systemctl --user enable --now x` |
| `sudo systemctl status x` | `systemctl --user status x` |
| `sudo systemctl restart x` | `systemctl --user restart x` |
| `sudo journalctl -u x` | `journalctl --user -u x` |

---

## 6. Android SDK sin instalador (para Frontend y Launcher)

```bash
mkdir -p ~/android-sdk/cmdline-tools
cd ~/android-sdk/cmdline-tools
wget https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip
unzip commandlinetools-linux-*.zip
mv cmdline-tools latest

export ANDROID_HOME=~/android-sdk
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools

yes | sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-34" "platforms;android-36" "build-tools;34.0.0"
```

Con esto tenés `adb` y los `platforms`/`build-tools` que piden `Frontend` (API 36) y
`Launcher` (API 34), suficiente para correr `./gradlew assembleDebug` / `assembleRelease`
sin instalar Android Studio.

**Limitación conocida:** el **emulador** Android necesita aceleración KVM
(`/dev/kvm`), que normalmente exige que tu usuario esté en el grupo `kvm` — eso sí requiere
que un administrador lo configure una vez. Sin esto, probá los APK en un **dispositivo
físico** conectado por USB con `adb install`, en vez de un emulador.

---

## 7. Lo que NO se puede hacer sin sudo (y qué hacer en su lugar)

| Necesidad | Por qué requiere sudo | Alternativa sin sudo |
|---|---|---|
| `docker build` / `docker run` (Docker clásico) | El daemon `dockerd` corre como root salvo rootless mode, y el modo rootless también suele necesitar el paquete `uidmap` instalado por un admin | Usar las versiones **nativas** (sin contenedor) de cada guía: JAR + `java -jar`, `uvicorn`, PostgreSQL/Redis/RabbitMQ vía Miniforge |
| Exponer HTTPS en el puerto 443 con Nginx + certbot | Bind a puertos <1024 y escritura en `/etc/nginx`, `/etc/letsencrypt` requieren root | Exponer el servicio en un puerto alto (ej. 8000, 8080) tal cual; para HTTPS con dominio público, pedirle a quien administra la máquina que configure un reverse proxy apuntando a ese puerto, o acceder vía túnel SSH (`ssh -L 8000:localhost:8000 usuario@maquina`) |
| `sudo apt install <paquete del sistema>` | Gestor de paquetes del SO | SDKMAN / nvm / Miniforge (cubre Java, Node, PostgreSQL, Redis, RabbitMQ) |
| Emulador Android con aceleración KVM | Pertenencia al grupo `kvm` | Probar en dispositivo físico vía `adb` |

Si en algún punto una guía específica (`MODULO_EVENTOS_DEPLOYMENT.md`,
`API_ADMIN_DEPLOYMENT.md`, etc.) menciona Docker Compose o Nginx, tomalo como la opción
**"si ya existe en esta máquina"** — la ruta principal a seguir sin sudo es siempre la
sección "Instalación nativa" de cada documento.

---

## 8. Checklist de entorno (hacer una sola vez)

- [ ] SDKMAN instalado, Java 17 y 21 disponibles (`sdk list java | grep installed`)
- [ ] Maven instalado vía SDKMAN
- [ ] nvm instalado, Node LTS activo (`node -v`)
- [ ] Firebase CLI disponible (`npm install -g firebase-tools` o `npx firebase-tools`)
- [ ] Miniforge instalado, entorno `infra` creado con `postgresql`, `redis`,
      `rabbitmq-server`
- [ ] PostgreSQL inicializado (`initdb`) y arrancando con `pg_ctl`
- [ ] Redis arrancando con `redis-server --daemonize yes`
- [ ] RabbitMQ arrancando con `rabbitmq-server -detached` + plugin management habilitado
- [ ] `loginctl enable-linger "$USER"` ejecutado
- [ ] Unidades `systemd --user` creadas para los servicios que deben quedar siempre arriba
- [ ] Android SDK cmdline-tools extraído (solo si vas a compilar Frontend/Launcher)
