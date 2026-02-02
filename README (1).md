# NetHelp - PWA de Seguridad Familiar 🛡️

## 📋 Descripción
NetHelp es una Progressive Web App (PWA) que permite a familias compartir su ubicación GPS en tiempo real a través de Google Maps. Múltiples usuarios pueden conectarse simultáneamente y ver la ubicación de todos los miembros en un mapa interactivo.

## 🚀 Características Principales

✅ **Ubicación en Tiempo Real** - Tracking GPS continuo con `navigator.geolocation.watchPosition`
✅ **Firebase Realtime Database** - Sincronización instantánea entre todos los usuarios
✅ **Google Maps** - Visualización con tema oscuro y marcadores personalizados
✅ **Modo Offline** - Guarda la última ubicación en localStorage
✅ **Auto-desconexión** - Los marcadores desaparecen automáticamente al cerrar la pestaña
✅ **Diseño Oscuro Minimalista** - UI moderna y profesional
✅ **Responsive** - Funciona en móviles, tablets y desktop

## 📁 Estructura de Archivos

```
NetHelp/
├── index.html          # Estructura HTML principal
├── style.css           # Estilos oscuros y modernos
├── script.js           # Lógica de la aplicación
├── manifest.json       # Configuración PWA
└── README.md          # Este archivo
```

## 🔧 Configuración - PASO A PASO

### 1️⃣ Obtener API Key de Google Maps

1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un nuevo proyecto o selecciona uno existente
3. Habilita la API "Maps JavaScript API"
4. Ve a "Credenciales" → "Crear credenciales" → "Clave de API"
5. Copia tu API Key

**📍 DÓNDE COLOCARLA:**
Abre `index.html`, línea ~66:
```html
<!-- ANTES -->
<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_MAPS_API_KEY&libraries=places" defer></script>

<!-- DESPUÉS (ejemplo) -->
<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBxxxxxxxxxxxxxxxxxxxxxxxx&libraries=places" defer></script>
```

### 2️⃣ Configurar Firebase

1. Ve a [Firebase Console](https://console.firebase.google.com/)
2. Crea un nuevo proyecto
3. Agrega una aplicación web (icono `</>`)
4. Copia las credenciales que aparecen
5. Ve a "Realtime Database" → "Crear base de datos"
6. Selecciona una región y comienza en **modo de prueba** (o configura reglas de seguridad)

**Reglas de seguridad recomendadas para Firebase Realtime Database:**
```json
{
  "rules": {
    "users": {
      "$userId": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

**📍 DÓNDE COLOCAR LAS CREDENCIALES:**
Abre `script.js`, líneas 6-14:
```javascript
// ANTES
const firebaseConfig = {
    apiKey: "YOUR_FIREBASE_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};

// DESPUÉS (ejemplo con tus valores reales)
const firebaseConfig = {
    apiKey: "AIzaSyC5xxxxxxxxxxxxxxxxxxxxxxxxxx",
    authDomain: "nethelp-12345.firebaseapp.com",
    databaseURL: "https://nethelp-12345-default-rtdb.firebaseio.com",
    projectId: "nethelp-12345",
    storageBucket: "nethelp-12345.appspot.com",
    messagingSenderId: "123456789012",
    appId: "1:123456789012:web:abcdef1234567890"
};
```

### 3️⃣ Crear Iconos para PWA (Opcional)

Necesitas dos iconos:
- `icon-192.png` (192x192 píxeles)
- `icon-512.png` (512x512 píxeles)

Colócalos en la misma carpeta que `index.html`.

Puedes crear iconos simples con cualquier herramienta de diseño o usar generadores online como:
- [Favicon.io](https://favicon.io/)
- [RealFaviconGenerator](https://realfavicongenerator.net/)

### 4️⃣ Probar Localmente

1. **Opción A - Python Server:**
```bash
# Python 3
python -m http.server 8000
```

2. **Opción B - Node.js:**
```bash
npx serve
```

3. **Opción C - VS Code:**
Instala la extensión "Live Server" y haz clic derecho → "Open with Live Server"

4. Abre tu navegador en `http://localhost:8000`

### 5️⃣ Dar Permisos de Ubicación

Cuando abras la app, tu navegador pedirá permiso para acceder a tu ubicación. **Debes aceptar** para que funcione.

## 🎯 Cómo Usar la App

1. **Conectarse:**
   - Abre la URL de NetHelp
   - Ingresa tu nombre
   - Haz clic en "Conectar y Compartir Ubicación"
   - Acepta los permisos de ubicación

2. **Compartir con otros:**
   - Comparte la URL con tu familia
   - Cada persona ingresa su nombre
   - Todos verán los marcadores de los demás en tiempo real

3. **Desconectarse:**
   - Haz clic en "Desconectar"
   - Tu marcador desaparecerá automáticamente del mapa de los demás

## 💡 Características Técnicas

### Modo Offline
Si pierdes conexión:
- La app guarda tu última ubicación en `localStorage`
- Cuando vuelvas online, se sincroniza automáticamente
- Verás un banner amarillo que dice "Sin conexión - Modo offline"

### Auto-limpieza
Cuando un usuario:
- Cierra la pestaña
- Cierra el navegador
- Se desconecta

Su marcador desaparece automáticamente del mapa gracias a `.onDisconnect()` de Firebase.

### Precisión GPS
La app usa `enableHighAccuracy: true` para obtener la ubicación más precisa posible (puede consumir más batería).

## 🌐 Despliegue en Producción

### Opción 1: Firebase Hosting (Recomendado)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

### Opción 2: Netlify
1. Arrastra toda la carpeta a [netlify.com/drop](https://app.netlify.com/drop)
2. ¡Listo!

### Opción 3: GitHub Pages
1. Sube los archivos a un repositorio de GitHub
2. Ve a Settings → Pages
3. Selecciona la rama y carpeta
4. Guarda

## 🔒 Seguridad

**IMPORTANTE:** Las credenciales de Firebase y Google Maps están expuestas en el frontend (esto es normal para apps web públicas).

Para proteger tu app en producción:

1. **Google Maps:**
   - Ve a Google Cloud Console
   - Restringe tu API Key por dominio
   - Ejemplo: `*.tu-dominio.com/*`

2. **Firebase:**
   - Configura reglas de seguridad en Realtime Database
   - Limita el acceso por autenticación si es necesario
   - Considera implementar Firebase Authentication

## 🐛 Solución de Problemas

### El mapa no carga
✓ Verifica que hayas reemplazado `YOUR_GOOGLE_MAPS_API_KEY` en `index.html`
✓ Asegúrate de que la API "Maps JavaScript API" esté habilitada en Google Cloud

### No se sincroniza la ubicación
✓ Verifica las credenciales de Firebase en `script.js`
✓ Revisa que Realtime Database esté creada y tenga las reglas correctas
✓ Abre la consola del navegador (F12) para ver errores

### No pide permisos de ubicación
✓ Usa HTTPS o localhost (los navegadores solo permiten geolocalización en contextos seguros)
✓ Verifica que no hayas bloqueado los permisos previamente

### "Error de CORS"
✓ Debes servir los archivos desde un servidor (no abrir index.html directamente)
✓ Usa Python server, Live Server, o cualquier servidor HTTP

## 📱 PWA - Instalar en Móvil

1. Abre la app en tu navegador móvil
2. Chrome/Edge: Menú → "Agregar a pantalla de inicio"
3. Safari (iOS): Compartir → "Agregar a pantalla de inicio"
4. ¡La app funcionará como una aplicación nativa!

## 🎨 Personalización

### Cambiar Colores
Edita las variables CSS en `style.css`:
```css
:root {
    --primary-bg: #0f0f1e;        /* Fondo principal */
    --secondary-bg: #1a1a2e;      /* Fondo secundario */
    --success: #00d4aa;           /* Color de acento */
    /* ... */
}
```

### Cambiar Icono de Marcador
En `script.js`, función `createMarker()`, modifica:
```javascript
icon: {
    path: google.maps.SymbolPath.CIRCLE,  // Cambia a FORWARD_CLOSED_ARROW, etc.
    scale: 12,
    fillColor: markerColor,
    // ...
}
```

## 📞 Soporte

Si tienes problemas:
1. Revisa la consola del navegador (F12)
2. Verifica que todas las credenciales estén correctas
3. Asegúrate de estar usando HTTPS o localhost

## 📄 Licencia

Este proyecto es de código abierto para uso personal y educativo.

---

**Desarrollado por un Senior Fullstack Developer** 🚀
**NetHelp v1.0 - 2024**
