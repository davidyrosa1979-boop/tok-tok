# Tok Tok Live (+18) 🎵🔥

**Tok Tok Live** es una plataforma de videollamadas, streaming interactivo y salas en vivo estilo **LIVE ROOM** diseñada para hasta **16 personas simultáneas** (1 Anfitrión Principal + hasta 15 Invitados con cámara y micrófono en simultáneo) y espectadores ilimitados, con panel de control para el anfitrión, mensajería privada, economía de regalos y seguridad criptográfica.

---

## 🚀 Ficha Técnica y Versión

- **Versión Actual**: `v1.4.0` (Build 45)
- **Tecnologías**: HTML5, Vanilla CSS3 (diseño responsivo dark mode estilo Tok Tok), JavaScript moderno (ES6+), Node.js, WebSockets (`ws`), Server-Sent Events (SSE).
- **Compatibilidad**: Navegadores Web (Chrome, Edge, Safari, Firefox), PWA en iOS y Android APK nativo.

---

## 🔒 Arquitectura de Seguridad (v1.4.0)

La versión **v1.4.0** implementa un blindaje integral:
1. **Contraseñas Cifradas con `scrypt`**: Derivación criptográfica con sales aleatorias independientes de 16 bytes.
2. **Tokens de Sesión Criptográficos**: Tokens de 32 bytes emitidos tras la autenticación y validados en peticiones HTTP (`Authorization: Bearer <token>`), conexiones WebSocket y canales SSE.
3. **Bloqueo Estricto de Archivos Sensibles**: Acceso HTTP 403 impenetrable hacia `.env`, `users_db.json`, `dms_db.json`, `android.keystore`, `package.json`, `server.js` y `cloudflared.exe`.
4. **Escrituras Atómicas en Base de Datos**: Evita la corrupción de datos ante reinicios imprevistos mediante escrituras atómicas en disco (`fs.renameSync`).
5. **Mitigación Anti-Sabotaje y Rate Limiting**: Protección frente a fuerza bruta en autenticación y peticiones no autorizadas.

---

## 🎥 Escenario de 16 Asientos y Moderación

- **Capacidad Total**: 1 Anfitrión (Asiento 0) + 15 Asientos de invitados en vivo (1 al 15).
- **Modos de Visualización**:
  - **Cuadrícula (Grid 16)**: Los 16 participantes ordenados de forma fluida y adaptable.
  - **Destacado (Speaker)**: El orador principal en tamaño grande y los demás en tira inferior.
- **Herramientas de Control del Anfitrión**:
  - **🔇 Silenciar a Todos (Mute-All)**: Desactiva remotamente el micrófono de todos los invitados en el escenario con un solo clic.
  - **🔀 Intercambio de Asientos**: Reorganización instantánea de las posiciones de los invitados.
  - **🚪 Expulsar del Escenario**: Devuelve a un invitado al público como espectador.
  - **🚫 Bloqueo Comunitario (Ban)**: Expulsión permanente de la sala por conducta inapropiada o lenguaje soez.

---

## 👑 Jerarquía de Cuentas Oficiales

| Usuario | Correo | Rango | Monedas | Privilegios |
| :--- | :--- | :--- | :--- | :--- |
| **DYR (David)** | `davidyrosa1979@gmail.com` | 👑 **Creador Oficial** | **∞ Infinitas** | Control supremo de la sala, moderación prioritaria, mover asientos y silenciar a todos. |
| **Rosa** | `rosaydavid1979@gmail.com` | 💎 **VIP Suprema** | **∞ Infinitas** | Insignia VIP dorada, acceso prioritario y regalos de alto nivel. |
| **Usuarios Registrados** | Correo validado (+18) | 👤 **Participante** | 500 iniciales | Participación en chat, solicitud de entrada a los 15 asientos y mensajes privados. |

---

## 🏠 Sistema Multi-Sala Independiente

Cualquier usuario puede navegar entre salas activas o **Crear su Propia Sala en Vivo**:
- Cada sala cuenta con su propio anfitrión, su propio chat y su propio escenario para 15 amigos.
- Los directos de salas independientes no interfieren con la Sala Oficial de DYR.

---

## 📲 Acceso y Descarga Móvil

- **Enlace público seguro (HTTPS Cloudflare)**:
  👉 **[https://legitimate-proteins-pci-loaded.trycloudflare.com](https://legitimate-proteins-pci-loaded.trycloudflare.com)**
- **Servidor local**:
  👉 **[http://localhost:3000](http://localhost:3000)**
- **Descarga directa Android**: Archivo `toktok.apk` (v1.4.0) accesible desde el modal de descarga de la aplicación.
- **Instalación en iPhone (iOS)**: Abrir el enlace en **Safari**, pulsar el botón **Compartir** y elegir **"Añadir a pantalla de inicio"** para usarla en pantalla completa.

---

## 🛠️ Ejecución Local

Para levantar el servidor en el entorno de desarrollo:

```bash
# Instalar dependencias (si es necesario)
npm install

# Iniciar el servidor Tok Tok
npm start
# O directamente:
node server.js
```
El servidor arrancará en el puerto `3000` con sincronización WebSocket y HTTP.
