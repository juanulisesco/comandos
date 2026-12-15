# Guía de Deployment - Firebase Rules (Firestore)

> ⚠️ **Deployment en Ubuntu sin sudo:** instalar Node/npm con **nvm** (ver
> [UBUNTU_SIN_SUDO_SETUP.md](./UBUNTU_SIN_SUDO_SETUP.md), sección 3) antes de los pasos de
> abajo. Con `nvm`, `npm install -g firebase-tools` funciona sin sudo porque el prefix
> global de npm queda dentro de `~/.nvm`, no en `/usr`.

## ¿Qué son estas reglas?

Estas reglas de Firestore protegen tu base de datos en el **plan Spark** (gratuito). Sin ellas:

- ❌ Cualquiera puede leer/escribir datos sin restricciones
- ❌ No hay validación de transacciones de puntaje
- ❌ No se protege la identidad de usuarios
- ❌ No se validan plazos y vencimientos
- ❌ No se previenen puntos duplicados

---

## Requisitos Previos

- Node.js 18+ (incluye npm)
- Proyecto Firebase creado con Firestore habilitado
- Proyecto en **plan Spark** (sin Cloud Functions)
- Acceso administrativo a Firebase Console
- Autenticación configurada en Firebase

---

## 1. Instalar Firebase CLI

### Windows / macOS (con privilegios normales)
```bash
npm install -g firebase-tools
```

### Linux SIN sudo (esta máquina de deployment)
```bash
# Requiere Node instalado vía nvm (ver UBUNTU_SIN_SUDO_SETUP.md)
source "$HOME/.nvm/nvm.sh"
npm install -g firebase-tools   # sin sudo: el prefix global apunta a ~/.nvm

# Alternativa sin instalar nada:
npx firebase-tools --version
```

### Verificar instalación
```bash
firebase --version
```

---

## 2. Configurar Proyecto Firebase

### 1. Editar `.firebaserc`
Reemplazar `TU-PROJECT-ID` con tu ID real:

```json
{
    "projects": {
        "default": "tu-proyecto-firebase-id"
    }
}
```

**Encontrar tu Project ID:**
1. Ir a [Firebase Console](https://console.firebase.google.com)
2. Seleccionar tu proyecto
3. Ir a **Configuración del Proyecto**
4. El ID está en la pestaña **General**

### 2. Instalar dependencias locales
```bash
cd FirebaseRules
npm install
```

---

## 3. Autenticación Firebase

### 1. Login en Firebase CLI
```bash
firebase login
```

Esto abrirá tu navegador para autenticarte. Debes tener:
- ✅ Cuenta de Google activa
- ✅ Acceso administrativo al proyecto Firebase

### 2. Verificar acceso
```bash
firebase projects:list
```

Debe mostrar tu proyecto en la lista.

---

## 4. Validación Local (Emuladores)

### 1. Instalar emuladores
```bash
firebase emulators:start
```

Esto inicia:
- **Firestore Emulator** (puerto 8080)
- **Auth Emulator** (puerto 9099)
- **Pub/Sub Emulator** (puerto 8085)

### 2. Validar reglas localmente
```bash
# En otra terminal, desde la carpeta FirebaseRules
firebase emulators:exec 'npm test'
```

---

## 5. Deployment a Producción

### ⚠️ IMPORTANTE: Verificar antes de desplegar

✅ Checklist previo al deployment:
- [ ] Proyecto ID correcto en `.firebaserc`
- [ ] Firestore habilitado en Firebase Console
- [ ] Plan **Spark** (sin Cloud Functions) seleccionado
- [ ] Autenticación correctamente configurada
- [ ] Reglas validadas localmente sin errores

### 1. Desplegar SOLO reglas de Firestore
```bash
firebase deploy --only firestore:rules
```

**Resultado esperado:**
```
✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/tu-proyecto/overview
Firestore Rules: https://console.firebase.google.com/project/tu-proyecto/firestore/rules
```

### 2. Verificar deployment
```bash
firebase projects:describe tu-proyecto-id
```

---

## 6. Validar Deployment

### 1. Verificar en Firebase Console
1. Ir a [Firebase Console](https://console.firebase.google.com)
2. Seleccionar tu proyecto
3. Ir a **Firestore Database → Rules**
4. Las nuevas reglas deben aparecer

### 2. Verificar con CLI
```bash
firebase firestore:rules:get
```

Debe mostrar el contenido de las reglas.

---

## ¿Qué protegen estas reglas?

| Colección | Protección | Validación |
|-----------|-----------|-----------|
| **users/** | Solo el dueño puede leerlo | Email verificado, permisos |
| **groups/** | Solo usuarios autenticados | Miembros, códigos únicos |
| **commitments/** | Solo del dueño | Plazos, UUID único, duración |
| **scoring/** | Solo del dueño | Puntos, transacciones, totales |
| **operations/** | Deduplicación de operaciones | ID único, tipo validado |
| **groupLeaderboard/** | Validación de puntos | Incrementos de 10 en 10 |

---

## Estructura de las Reglas

Las reglas validan:

### 1. **Autenticación**
```javascript
// Solo usuarios reales (no anónimos)
function sesionReal() {
  return request.auth != null
  && request.auth.token.firebase.sign_in_provider != 'anonymous';
}
```

### 2. **Pertenencia a grupos**
```javascript
// Solo miembros del grupo pueden escribir puntos
function participante(gid) {
  return existe(grupo) && usuario in grupo.participants;
}
```

### 3. **Validación de puntos**
```javascript
// Solo +10 puntos por tarea completada
// Validación de plazo mínimo (5 minutos)
// Prevención de duplicados por UUID
```

### 4. **Transacciones Firestore**
```javascript
// La app escribe múltiples documentos en 1 transacción
// Las reglas validan coherencia de todos los cambios
```

---

## Despliegue Integrado con otros módulos

### Orden de despliegue recomendado:

1. ✅ **FirebaseRules** (Ahora)
   ```bash
   firebase deploy --only firestore:rules
   ```

2. ✅ **Launcher Android** (Después)
   - Necesita las reglas activas
   - Escribe en Firestore con reglas validadas

3. ✅ **Modulo-eventos** (Después)
   - Escucha cambios en Firestore
   - Publica eventos en RabbitMQ

4. ✅ **Modulo-notificaciones** (Después)
   - Recibe eventos de RabbitMQ
   - Envía notificaciones FCM

---

## Troubleshooting

### 1. Error: "Firebase CLI not found"
```bash
# Instalar globalmente
npm install -g firebase-tools

# Verificar instalación
firebase --version
```

### 2. Error: "Project not found"
```bash
# Verificar Project ID en .firebaserc
firebase projects:list

# Usar Project ID correcto
firebase deploy --only firestore:rules --project tu-proyecto-id
```

### 3. Error: "Permission denied"
```bash
# Volver a autenticar
firebase logout
firebase login

# Verificar permisos: debe ser propietario del proyecto
```

### 4. Error: "Syntax error in rules"
```bash
# Validar sintaxis localmente
firebase emulators:start

# Ver errores detallados en logs
```

### 5. Error: "Cannot deploy functions to Spark plan"
```bash
# NO incluir --only functions
# SOLO hacer:
firebase deploy --only firestore:rules

# NO hacer:
firebase deploy --only functions,firestore:rules  ← INCORRECTO
```

### 6. Las reglas se rechazan pero no muestra error claro
```bash
# Ver logs detallados
firebase deploy --only firestore:rules -v

# -v activa modo verbose con más detalles
```

### 7. Puerto 8080 en uso (emulador)
```bash
# Cambiar puerto
firebase emulators:start --only firestore --project=test --port=8081
```

---

## Desplegar Actualizaciones

Cuando actualices las reglas:

```bash
# 1. Validar localmente
firebase emulators:start

# 2. En otra terminal
firebase emulators:exec 'npm test'

# 3. Si pasa, desplegar
firebase deploy --only firestore:rules

# 4. Verificar
firebase projects:describe tu-proyecto-id
```

---

## Deshacer Cambios

### Volver a versión anterior
```bash
# Las reglas están en control de versiones (git)
# Volver al commit anterior:
git revert HEAD

# Desplegar versión anterior:
firebase deploy --only firestore:rules
```

---

## Reglas Importantes para Desarrollo

### 1. Sesión real (no anónima)
```javascript
sesionReal() → Usuario con cuenta de email/Google
```

### 2. Pertenencia verificada
```javascript
participante(gid) → Usuario está en grupo.participants
```

### 3. Puntos solo completados
```javascript
compromisoAcreditable() → Tarea en estado 'cumplido' con 10 puntos
```

### 4. Plazos validados
```javascript
dueEfectivo >= request.time + 5 minutos
dueEfectivo <= request.time + 730 días
```

### 5. UUID único por compromiso
```javascript
id == uid + '_' + uuid  → Previene duplicados
```

---

## Checklist de Deployment

- [ ] Node.js 18+ instalado
- [ ] Firebase CLI instalado (`firebase --version`)
- [ ] `.firebaserc` configurado con Project ID correcto
- [ ] `npm install` ejecutado
- [ ] `firebase login` completado
- [ ] `firebase projects:list` muestra tu proyecto
- [ ] `firebase emulators:start` sin errores
- [ ] `firebase deploy --only firestore:rules` exitoso
- [ ] Verificar en Firebase Console que las reglas están activas
- [ ] Launcher Android listo para escribir en Firestore
- [ ] Modulo-eventos conectado a Firestore

---

## Configuración Mínima (.firebaserc)

```json
{
    "projects": {
        "default": "tu-proyecto-firebase-id"
    }
}
```

**Encontrar tu Project ID:**
- Firebase Console → Configuración del Proyecto → General
- O usar: `firebase projects:list`

---

## Configuración Mínima (firebase.json)

```json
{
    "firestore": {
        "rules": "firestore.rules"
    }
}
```

---

## Próximos Pasos

1. ✅ Desplegar estas reglas
2. ✅ Compilar y ejecutar **Launcher Android**
3. ✅ Desplegar **Modulo-eventos** (escucha Firestore)
4. ✅ Desplegar **Modulo-notificaciones** (envía FCM)
5. ✅ Crear usuarios de prueba en Firebase Auth

---

## Recursos Útiles

| Recurso | URL |
|---------|-----|
| Firebase Console | https://console.firebase.google.com |
| Docs de Firestore Rules | https://firebase.google.com/docs/firestore/security/start |
| Firebase CLI Docs | https://firebase.google.com/docs/cli |
| Emuladores Suite | https://firebase.google.com/docs/emulator-suite |

---

## Notas de Seguridad

✅ Las reglas protegen:
- ✅ Identidad de usuarios
- ✅ Pertenencia a grupos
- ✅ Vencimientos de tareas
- ✅ Deduplicación de puntos
- ✅ Consistencia de totales

❌ Las reglas NO pueden proteger:
- ❌ Verificar si la tarea se realizó realmente (necesita servidor)
- ❌ Limitar intentos de búsqueda de códigos (Spark sin Cloud Functions)
- ❌ Detectar clientes modificados
- ❌ Penalizaciones por fraude (historial)

**Para máxima seguridad en producción:** migrar a plan Blaze con Cloud Functions y backend confiable.

---

## Support

Si hay errores en el deployment:

```bash
# 1. Usar modo verbose
firebase deploy --only firestore:rules -v

# 2. Verificar sintaxis
firebase emulators:start

# 3. Revisar logs en Firebase Console
# → Firestore → Rules → Testing
```

