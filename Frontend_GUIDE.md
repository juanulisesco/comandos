# Guía de Deployment - Frontend (Android/Kotlin)

## Requisitos Previos

- Java Development Kit (JDK) 17 o superior
- Android SDK (API 36)
- Android Studio (opcional pero recomendado)
- Gradle 8.x
- Cuenta de Firebase configurada (opcional, según necesidad)
- Archivo `google-services.json` en la raíz del proyecto (si se usa Firebase)

---

## Comandos de Build

### 1. Build Debug (Desarrollo)
```bash
./gradlew assembleDebug
```
**Resultado:** `app/build/outputs/apk/debug/app-debug.apk`

### 2. Build Release (Producción)
```bash
./gradlew assembleRelease
```
**Resultado:** `app/build/outputs/apk/release/app-release.apk`

### 3. Build Bundle (Para Google Play Store)
```bash
./gradlew bundleRelease
```
**Resultado:** `app/build/outputs/bundle/release/app-release.aab`

---

## Comandos de Testing

### 1. Ejecutar Unit Tests
```bash
./gradlew test
```

### 2. Ejecutar Android Tests
```bash
./gradlew connectedAndroidTest
```

### 3. Ejecutar Lint
```bash
./gradlew lint
```

---

## Instalación en Dispositivo/Emulador

### 1. Instalar APK Debug
```bash
./gradlew installDebug
```

### 2. Instalar y Ejecutar APK Debug
```bash
./gradlew runDebug
```

### 3. Instalar APK Release manualmente
```bash
adb install app/build/outputs/apk/release/app-release.apk
```

---

## Configuración Firebase (Opcional)

### 1. Verificar que google-services.json exista
```bash
# Desde la raíz del proyecto
ls google-services.json
```

### 2. Si no existe, descargar desde Firebase Console:
1. Ir a [Firebase Console](https://console.firebase.google.com)
2. Seleccionar tu proyecto
3. Ir a Configuración del Proyecto → Descargar `google-services.json`
4. Colocar el archivo en la raíz del proyecto

---

## Limpiar y Reconstruir

### 1. Limpiar Build
```bash
./gradlew clean
```

### 2. Limpiar + Build Debug
```bash
./gradlew clean assembleDebug
```

### 3. Limpiar + Build Release
```bash
./gradlew clean assembleRelease
```

---

## Deployment a Google Play Store

### 1. Generar APK/Bundle Firmado (Release)
```bash
./gradlew bundleRelease
```

### 2. Ubicación del Bundle generado
```
app/build/outputs/bundle/release/app-release.aab
```

### 3. Subir a Google Play Console:
1. Ir a [Google Play Console](https://play.google.com/console)
2. Seleccionar tu app
3. Ir a Suelta → Producción
4. Cargar el archivo `app-release.aab`
5. Completar detalles de lanzamiento y enviar para revisión

---

## Troubleshooting

### Limpiar Caché de Gradle
```bash
./gradlew clean --no-build-cache
```

### Reconstruir Índices de Gradle
```bash
./gradlew --refresh-dependencies
```

### Ver Dependencias
```bash
./gradlew dependencies
```

### Compilación detallada (Debug)
```bash
./gradlew assembleDebug --stacktrace --debug
```

---

## Versionado

Para cambiar la versión, editar en `app/build.gradle.kts`:
```kotlin
versionCode = X          // Incrementar para cada release
versionName = "X.Y.Z"    // Formato semántico
```

---

## Checklist Previo a Producción

- [ ] Ejecutar `./gradlew lint` y revisar advertencias
- [ ] Ejecutar tests: `./gradlew test`
- [ ] Generar build release: `./gradlew assembleRelease`
- [ ] Verificar firebase-services.json está en la raíz
- [ ] Revisar versión en `app/build.gradle.kts`
- [ ] Probar APK en dispositivo real
- [ ] Generar bundle para Play Store: `./gradlew bundleRelease`
- [ ] Firmar y subir a Google Play Console

---

## Notas Importantes

- **MinSDK:** API 29 (Android 10)
- **TargetSDK:** API 36 (Android 15)
- **Java Version:** 17
- **Kotlin Version:** 2.2.21
- El proyecto usa **Jetpack Compose** para UI
- Firebase es opcional (se detecta automáticamente si google-services.json existe)
