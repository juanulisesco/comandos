# Guía de Deployment - Launcher Android

> ⚠️ **Deployment en Ubuntu sin sudo:** seguir primero
> [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md) para tener JDK 21, Node/npm y el
> Android SDK instalados en `$HOME` sin privilegios de administrador. Las secciones de
> este documento que mencionan `sudo` o Android Studio solo aplican a Windows/macOS o a una
> máquina donde sí tengas privilegios.

## Requisitos Previos

- **JDK 21** (requerido para Gradle lint)
- **Android SDK** (API 34 - Android 14)
- **Android Studio** (versión reciente)
- **Gradle 8.x**
- Dispositivo Android 8.0+ (API 26) o emulador
- Cuenta de Firebase configurada
- Archivo `google-services.json` en la carpeta `app/`
- Node.js 18+ (para Firebase Firestore rules deployment)

---

## Instalación de JDK 21

### Windows
```powershell
# Descargar JDK 21 desde adoptium.net o oracle.com
# Instalar y configurar JAVA_HOME
$env:JAVA_HOME="C:\Program Files\jdk-21"

# Verificar instalación
java -version
javac -version
```

### macOS
```bash
# Con Homebrew
brew install openjdk@21
brew link openjdk@21

# Verificar instalación
java -version
```

### Linux (con sudo disponible)
```bash
# Ubuntu/Debian
sudo apt install openjdk-21-jdk

# Verificar instalación
java -version
```

### Linux SIN sudo (esta máquina de deployment)
```bash
# Ver UBUNTU_SIN_SUDO_SETUP.md, sección 2 (SDKMAN)
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 21.0.5-tem
sdk use java 21.0.5-tem

java -version   # debe mostrar 21.x
```

---

## Configuración de Firebase

### 1. Obtener archivo de configuración
1. Ir a [Firebase Console](https://console.firebase.google.com)
2. Seleccionar tu proyecto
3. Ir a **Configuración del Proyecto → Apps → Android**
4. Descargar `google-services.json`
5. Colocar en `Launcher/launcher-demo/app/google-services.json`

### 2. Habilitar Firestore en Firebase
- Crear base de datos Firestore en modo **Spark** (gratuito)
- Seleccionar región cercana (ej: southamerica-east1 para Argentina)

### 3. Configurar reglas de Firestore
Desde Firebase Console → Firestore → Reglas:

```bash
# Desde la carpeta launcher-demo/
npx firebase-tools login
npx firebase-tools deploy --only firestore:rules --project tu-proyecto-id
```

---

## Compilación Local

### 1. Verificar entorno
```bash
cd Launcher/launcher-demo/

# Verificar JDK
./gradlew --version

# Limpiar cache de Gradle
./gradlew clean
```

### 2. Compilar aplicación (Debug)
```bash
./gradlew :app:assembleDebug
```

**Resultado:** `app/build/outputs/apk/debug/app-debug.apk`

### 3. Compilar y ejecutar tests unitarios
```bash
./gradlew :app:testDebugUnitTest
```

### 4. Compilar aplicación (Release)
```bash
./gradlew :app:assembleRelease
```

**Resultado:** `app/build/outputs/apk/release/app-release.apk`

### 5. Análisis estático (Lint)
```bash
./gradlew :app:lintDebug
```

---

## Instalación en Dispositivo/Emulador

### 1. Verificar dispositivos conectados
```bash
adb devices
```

### 2. Instalar APK Debug
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### 3. Instalar APK Release
```bash
adb install app/build/outputs/apk/release/app-release.apk
```

### 4. Instalar con reemplazo (actualizar)
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 5. Ejecutar desde Android Studio
```bash
./gradlew :app:installDebug
```

Luego ejecutar desde Android Studio: **Run → Run 'app'**

---

## Testing

### 1. Unit Tests
```bash
./gradlew :app:testDebugUnitTest
```

### 2. Instrumentación Tests (en dispositivo/emulador)
```bash
# Compilar
./gradlew :app:assembleDebugAndroidTest

# Ejecutar
adb shell am instrument -w com.procastinacion.launcher.test/androidx.test.runner.AndroidJUnitRunner
```

Mejor opción con Gradle:
```bash
./gradlew :app:connectedAndroidTest
```

### 3. Test específico
```bash
./gradlew :app:connectedAndroidTest -Dtest=NombreDelTest
```

### 4. Generar reporte de tests
```bash
./gradlew testDebugUnitTest --html
```

---

## Configuración de Emulador Android

> En la máquina Ubuntu sin sudo, el emulador requiere aceleración KVM
> (`/dev/kvm`, grupo `kvm`), que normalmente solo puede habilitar un administrador. Si no
> es posible, saltar esta sección y probar directamente en un **dispositivo físico** con
> `adb install` (ver "Instalación en Dispositivo/Emulador" más abajo).

### 1. Crear emulador (desde Android Studio)
- **Tools → Device Manager → Create Virtual Device**
- Seleccionar dispositivo Pixel
- Seleccionar API 34 (Android 14)
- Crear

### 2. Iniciar emulador desde línea de comandos
```bash
emulator -avd Pixel_4a_API_34
```

### 3. Permitir acceso a emuladores locales (Firebase)
Para pruebas con emuladores de Firebase Auth y Firestore:

Crear `local.properties`:
```properties
firebase.emulator.auth.enabled=true
firebase.emulator.firestore.enabled=true
```

---

## Build y Deployment

### 1. Build completo (Debug + Tests)
```bash
./gradlew clean :app:testDebugUnitTest :app:assembleDebug
```

### 2. Build completo (Release)
```bash
./gradlew clean :app:lintRelease :app:assembleRelease
```

### 3. Build AAB para Google Play
```bash
./gradlew :app:bundleRelease
```

**Resultado:** `app/build/outputs/bundle/release/app-release.aab`

### 4. Generar APK desde AAB (local)
```bash
# Descargar bundletool
wget https://developer.android.com/studio/command-line/bundletool-latest.jar

# Generar APK
java -jar bundletool-latest.jar build-apks \
  --bundle=app/build/outputs/bundle/release/app-release.aab \
  --output=app.apks \
  --mode=universal
```

---

## Publicación en Google Play Store

### 1. Crear firma de release (keystore)
```bash
keytool -genkey -v -keystore release.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias release-key
```

### 2. Configurar firma en `gradle.properties`
```properties
storeFile=../release.keystore
storePassword=tu-contraseña
keyAlias=release-key
keyPassword=tu-contraseña
```

O en `app/build.gradle`:
```gradle
android {
    signingConfigs {
        release {
            storeFile file("../release.keystore")
            storePassword "tu-contraseña"
            keyAlias "release-key"
            keyPassword "tu-contraseña"
        }
    }
    
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

### 3. Compilar y firmar
```bash
./gradlew :app:bundleRelease
```

### 4. Publicar en Google Play Console
1. Ir a [Google Play Console](https://play.google.com/console)
2. Crear nueva app
3. Ir a **Suelta → Producción**
4. Cargar archivo `app/build/outputs/bundle/release/app-release.aab`
5. Completar detalles y enviar para revisión

---

## Troubleshooting

### 1. Error: "Could not find JDK 21"
```bash
# Verificar instalación de JDK 21
java -version

# Configurar JAVA_HOME
export JAVA_HOME=/path/to/jdk-21  # Linux/macOS
# O en Windows: Configure en System Properties

# Verificar que gradle-daemon-jvm.properties apunta a JDK 21
cat gradle/gradle-daemon-jvm.properties
```

### 2. Error: "Could not download gradle"
```bash
# Limpiar cache de Gradle
./gradlew clean

# O eliminar completamente
rm -rf ~/.gradle/wrapper/dists
./gradlew clean
```

### 3. Error: "google-services.json not found"
```bash
# Verificar ubicación correcta
ls app/google-services.json

# Si no existe, descargar desde Firebase Console
# y colocarlo en app/google-services.json
```

### 4. Emulador lento
```bash
# Usar GPU acceleration
emulator -avd Pixel_4a_API_34 -gpu on

# O reducir resolución
emulator -avd Pixel_4a_API_34 -scale 0.5
```

### 5. Puerto 5037 (ADB) en uso
```bash
# Windows
netstat -ano | findstr :5037
taskkill /PID <PID> /F

# Linux/macOS
lsof -ti:5037 | xargs kill -9

# O reiniciar ADB
adb kill-server
adb start-server
```

### 6. Lint warnings en build
```bash
# Ejecutar lint detallado
./gradlew :app:lintDebug --stacktrace

# Ignorar warnings en build
./gradlew :app:assembleDebug -Plint=false
```

### 7. Firebase Auth Error
```bash
# Verificar que google-services.json esté correctamente colocado
# y que el proyecto Firebase tenga habilitado:
# - Authentication
# - Firestore Database
# - Cloud Messaging (FCM)
```

### 8. Limpiar completamente
```bash
./gradlew clean
rm -rf .gradle/
rm -rf app/build/
rm -rf build/

# Reconstruir
./gradlew :app:assembleDebug
```

---

## Deployment de Firestore Rules

### 1. Verificar conexión a Firebase
```bash
npx firebase-tools login
npx firebase-tools projects:list
```

### 2. Validar reglas localmente
```bash
cd launcher-demo/
npx firebase-tools emulators:start
```

### 3. Desplegar solo reglas (Spark - sin Cloud Functions)
```bash
npx firebase-tools deploy --only firestore:rules --project tu-proyecto-id
```

### 4. Ver estado del deployment
```bash
npx firebase-tools projects:describe tu-proyecto-id
```

---

## Checklist Previo a Producción

- [ ] JDK 21 instalado y verificado
- [ ] `google-services.json` descargado y en `app/`
- [ ] Firestore habilitado en Firebase (plan Spark)
- [ ] Reglas de Firestore desplegadas: `npx firebase-tools deploy --only firestore:rules`
- [ ] `./gradlew :app:testDebugUnitTest` ejecutado exitosamente
- [ ] `./gradlew :app:lintRelease` sin errores críticos
- [ ] `./gradlew :app:assembleRelease` compilado exitosamente
- [ ] APK/AAB probado en dispositivo real
- [ ] Keystore de firma creado y configurado
- [ ] Versión actualizada en `app/build.gradle`
- [ ] Versión mínima: API 26 (Android 8.0)
- [ ] Versión objetivo: API 34 (Android 14)

---

## Versionado

Para cambiar versión en `app/build.gradle`:
```gradle
defaultConfig {
    versionCode 2        // Incrementar para cada release
    versionName "1.1"    // Formato semántico
}
```

---

## Dependencias Principales

| Librería | Versión | Propósito |
|----------|---------|----------|
| Android compileSdk | 34 | API nivel máximo |
| Android minSdk | 26 | Android 8.0+ |
| Firebase BOM | 34.19.0 | Auth, Firestore, FCM |
| Room | 2.6.1 | Base de datos local |
| LiveData | 2.7.0 | Reactividad |
| WorkManager | 2.9.1 | Tareas periódicas |
| Material Design | 1.12.0 | Componentes UI |

---

## Notas Importantes

✅ **Plan Spark (Gratuito)** - Firestore sin Cloud Functions
✅ **Sin servidor backend** - Todo con reglas de Firestore
✅ **Agenda local** - Room database en dispositivo
✅ **Scoring multigrupo** - Transacciones Firestore
✅ **Racha diaria** - Cálculo local desde datos Firebase
✅ **FCM** - Avisos de ranking y cambios
✅ **Launcher bloqueador** - Control de apps
✅ **JDK 21 requerido** - Para Android lint moderno

---

## Arquitectura

```
┌─────────────────────────────────────┐
│   Launcher Android (App)             │
│  - Agenda local (Room)               │
│  - Scoring multigrupo                │
│  - Racha diaria                      │
│  - Bloqueo de apps                   │
└─────────────────────────────────────┘
            ↓
┌─────────────────────────────────────┐
│   Firebase (Plan Spark)              │
│  - Authentication                    │
│  - Firestore (database)              │
│  - Cloud Messaging (FCM)             │
│  - App Check (seguridad)             │
└─────────────────────────────────────┘
            ↓
┌─────────────────────────────────────┐
│   Modulo-eventos + Notificaciones    │
│  - Detectan cambios en Firestore     │
│  - Envían notificaciones via FCM     │
└─────────────────────────────────────┘
```

---

## Recursos Útiles

| Recurso | URL |
|---------|-----|
| Android Docs | https://developer.android.com |
| Firebase Console | https://console.firebase.google.com |
| Google Play Console | https://play.google.com/console |
| Android Studio | https://developer.android.com/studio |
| Adoptium JDK 21 | https://adoptium.net/temurin/releases/?version=21 |

