# Política de Privacidad / Privacy Policy — Píldora Bro

*Última actualización / Last updated: 2026-12-26*

## Español

**Píldora Bro** (`com.danymaxapps.pildorabro`) está diseñada con privacidad absoluta por defecto:

- **Sin conexión a Internet:** la aplicación **no declara el permiso `android.permission.INTERNET`**. Es técnicamente imposible que envíe datos fuera de tu dispositivo.
- **Cero recopilación de datos:** no recopilamos, almacenamos en servidores externos ni compartimos notificaciones, mensajes, códigos OTP, historial multimedia ni listas de aplicaciones instaladas.
- **Procesamiento 100 % local:** toda la lectura de notificaciones (`NotificationListenerService`), detección de códigos OTP, controles multimedia (`MediaSessionManager`) y eventos del sistema ocurre únicamente en la memoria local de tu teléfono.
- **Uso estricto de Accesibilidad:** el servicio `PildoraAccessibilityService` se limita a `com.android.systemui` con `canRetrieveWindowContent="false"`. Se utiliza exclusivamente para posicionar la píldora dentro de la barra de estado (manteniendo el toque funcional), mostrarla en pantalla de bloqueo y detectar avisos biométricos del sistema. Nunca lee el contenido de tus aplicaciones ni pulsaciones de teclado.
- **Sin anuncios ni rastreadores:** no incluye SDKs de analítica, telemetría ni publicidad.
- **Respaldo en la nube desactivado:** `android:allowBackup="false"`.

Contacto: [GitHub Issues](https://github.com/DanyMaxTellez/Pildora-Bro/issues)

---

## English

**Píldora Bro** (`com.danymaxapps.pildorabro`) is built with strict privacy by default:

- **No Internet access:** the app **does not declare `android.permission.INTERNET`**. It is technically incapable of transmitting any data off your device.
- **Zero data collection:** we do not collect, store externally, or share notifications, messages, OTP codes, media metadata, or installed app lists.
- **100% on-device processing:** notification mirroring (`NotificationListenerService`), OTP extraction, universal media controls (`MediaSessionManager`), and system events run strictly locally on your device.
- **Minimal Accessibility scope:** `PildoraAccessibilityService` is restricted to `com.android.systemui` with `canRetrieveWindowContent="false"`. It is used solely to anchor the pill inside the status bar with touch support, show it on the lock screen, and detect lock-screen biometric alerts. It never reads app screen content or keystrokes.
- **No ads, no analytics, no trackers.**
- **Cloud auto-backup disabled:** `android:allowBackup="false"`.

Contact: [GitHub Issues](https://github.com/DanyMaxTellez/Pildora-Bro/issues)
