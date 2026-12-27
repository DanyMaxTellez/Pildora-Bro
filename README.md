<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Píldora Bro Icon" />

# Píldora Bro

[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/DanyMaxTellez/Pildora-Bro/releases)
[![APK Size](https://img.shields.io/badge/APK-~1.8%20MB-10B981?style=flat-square)](https://github.com/DanyMaxTellez/Pildora-Bro/releases)
[![Package](https://img.shields.io/badge/Package-com.danymaxapps.pildorabro-0EA5E9?style=flat-square)](https://github.com/DanyMaxTellez/Pildora-Bro/releases)
[![Languages](https://img.shields.io/badge/Idiomas-ES%20%7C%20EN%20%7C%20FR-6366F1?style=flat-square)](https://github.com/DanyMaxTellez/Pildora-Bro/releases)
[![Offline](https://img.shields.io/badge/Privacy-100%25%20Offline%20(No%20Internet)-059669?style=flat-square)](PRIVACY.md)
[![Familia Bro](https://img.shields.io/badge/Ecosistema-Familia%20Bro-F59E0B?style=flat-square)](https://github.com/DanyMaxTellez/Navegador-Bro)

**Interactive status-bar notification pill for Android — 100% offline, ~1.8 MB, part of the Familia Bro ecosystem.**

*Píldora informativa interactiva sobre la barra de estado para Android con cascada de 3 planos con física elástica, detección inteligente de códigos OTP, controles multimedia universales y eventos del sistema en tiempo real — sin permiso de Internet.*

[**⬇️ Descargar última Beta (APK)**](https://github.com/DanyMaxTellez/Pildora-Bro/releases) · [**🔒 Política de Privacidad**](PRIVACY.md) · [**📋 Historial de Cambios**](CHANGELOG.md) · [**🐞 Reportar un error**](https://github.com/DanyMaxTellez/Pildora-Bro/issues/new/choose)

</div>

> **Languages / Idiomas / Langues:** **Español · English · Français** *(automatic system language detection)*
>
> **Note:** This repository distributes official signed APK releases, documentation, and issue tracking for **Píldora Bro** (closed-source freeware).

---

## Capturas de pantalla / Screenshots

| Inicio y Permisos | Pruebas y Privacidad | Cascada 3 Planos (Dinámico) |
| :---: | :---: | :---: |
| <img src="screenshots/01_home_permissions.jpg" width="220" alt="Inicio y Permisos" /> | <img src="screenshots/02_test_hub_privacy.jpg" width="220" alt="Centro de pruebas y Privacidad" /> | <img src="screenshots/03_design_dynamic_cascade.jpg" width="220" alt="Diseño y Cascada Dinámico" /> |

| Cascada 3 Planos (AMOLED) | Eventos en Píldora | Alertas, Multimedia y Filtro |
| :---: | :---: | :---: |
| <img src="screenshots/04_design_amoled_cascade.jpg" width="220" alt="Diseño y Cascada AMOLED" /> | <img src="screenshots/05_events_module.jpg" width="220" alt="Módulo de Eventos" /> | <img src="screenshots/06_alerts_media_otp.jpg" width="220" alt="Alertas, Multimedia y OTP" /> |

---

## Funciones principales (Español)

- **Cascada de 3 planos con física elástica:**
  - Al expandir la píldora, se muestran la tarjeta principal y las 2 siguientes asomándose debajo con profundidad, escala progresiva y su color sólido propio (en modo **Dinámico**) o negro puro con bordes sutiles (en modo **Negro AMOLED**).
  - **Tocar la píldora:** despliega la cascada de tarjetas.
  - **Deslizar hacia abajo:** pasa a la siguiente tarjeta con animación elástica (`SpringAnimation`).
  - **Deslizar a izquierda o derecha:** descarta la notificación y sincroniza con el panel de Android.
  - **Tocar dentro de la tarjeta:** abre la app original; **deslizar arriba o tocar fuera** compacta de nuevo a la píldora.
- **Prioridad inteligente en vivo y por llegada:**
  - Prioriza siempre en primer plano **Actividades en Vivo** (llamadas, navegación, temporizadores, alarmas y descargas con progreso) y el **Reproductor multimedia activo**; cuando no hay eventos en vivo, muestra siempre la notificación más reciente primero.
- **Detección inteligente de códigos OTP:**
  - Detecta códigos de verificación (4–8 dígitos) en SMS/mensajes y añade un botón directo de copia con confirmación verde en la píldora y auto-descarte opcional.
- **Reproductor multimedia universal:**
  - Muestra la carátula circular en la píldora y controles **Anterior / Play-Pausa / Siguiente** directamente en la tarjeta expandida.
- **Eventos del sistema en tiempo real (3–4 s):**
  - Avisos animados breves para desbloqueo / fallo biométrico, carga normal/inalámbrica, 100 % y batería baja, audio cableado/Bluetooth, silencio/vibración/sonido, linterna, Wi-Fi / sin red, ahorro de energía, hotspot y OTP copiado.
- **Personalización completa (`Diseño`), alineación dinámica con el reloj y filtro por app (`Alertas`):**
  - Presets rápidos (`Izquierda`, `Centro`, `Derecha`) + ajuste fino `X / Y` en `dp`, con adaptación automática al ancho de la hora (`12 h / 24 h`, `3` o `4` dígitos) para no tapar nunca el reloj de la barra de estado.
  - Visibilidad configurable en **solo vertical**, **pantalla de bloqueo** y **Always On Display (AOD)**.
  - Buscador y filtro completo de apps de usuario (activas por defecto) y apps del sistema (desactivadas por defecto).
  - **Quick Tile** en Ajustes Rápidos para activar o pausar con un toque.

---

## Key Features (English)

**Píldora Bro** (`com.danymaxapps.pildorabro`) is a lightweight (**~1.8 MB**), 100% offline interactive status-bar notification pill for Android 7.0+ (API 24+):
- **3-layer elastic card cascade** in **Dynamic** and **AMOLED Black** styles (swipe down to cycle, swipe left/right to dismiss, tap to open, swipe up to collapse).
- **Smart live & recency priority:** Live Activities & Universal Media Player stay in the foreground; regular notifications sort by newest arrival first, with dynamic status-bar clock clearance (`12h/24h`, 3 or 4 digits).
- **Smart OTP detection** with 1-tap copy and optional auto-dismiss.
- **Real-time system events** (unlock/biometric, charging/100%/low battery, wired/Bluetooth audio, ringer mode, flashlight, Wi-Fi/offline, power saver, hotspot, OTP copied).
- **Zero Internet permission:** all processing stays strictly on-device. See [PRIVACY.md](PRIVACY.md).

## Résumé (Français)

**Píldora Bro** (`com.danymaxapps.pildorabro`) est une pilule interactive légère (**~1,8 Mo**) et **100 % hors ligne** pour la barre d'état Android : cascade élastique à 3 niveaux (Dynamique & Noir AMOLED), lecteur multimédia universel, détection intelligente des codes OTP, événements système en temps réel et filtre complet par application — sans aucune permission Internet.

---

## Privacidad y permisos

**Píldora Bro no declara el permiso `INTERNET`.** Ninguna notificación, código OTP ni dato sale jamás de tu dispositivo. Consulta [PRIVACY.md](PRIVACY.md).

| Permiso | Uso |
| --- | --- |
| **Acceso a notificaciones** (`NotificationListenerService`) | Lee título, texto, progreso, acciones e iconos para mostrarlos y sincronizar su descarte. |
| **Accesibilidad** (`PildoraAccessibilityService`) | Coloca la píldora *dentro* de la barra de estado manteniendo el toque funcional ahí y permite verla en bloqueo. **`canRetrieveWindowContent="false"`** (no lee el contenido de tus pantallas). |
| **Mostrar sobre otras apps** (`SYSTEM_ALERT_WINDOW`) | Respaldo flotante si desactivas Accesibilidad. |
| **Visibilidad de apps** (`QUERY_ALL_PACKAGES`) | Lista tus apps instaladas dentro del filtro de *Alertas*. |
| **Servicio en primer plano y batería** | Evita cierres agresivos en segundo plano. |

---

## Instalación (APK)

1. Descarga el último APK firmado desde [**GitHub Releases**](https://github.com/DanyMaxTellez/Pildora-Bro/releases/latest).
2. Instálalo en Android 7.0 o superior (API 24+).
3. Abre **Píldora Bro** y concede **Acceso a notificaciones** y **Accesibilidad** (o **Mostrar sobre otras apps** como respaldo).
4. **Si Android 13+ muestra *"Ajuste restringido"* al activar Accesibilidad:**
   - Toca **Info de App (⋮)** desde el diálogo de Píldora Bro → menú **⋮** arriba a la derecha → **Permitir ajustes restringidos**, y vuelve a activar Accesibilidad.

### Verificación de firma (SHA-256)

Todas las versiones oficiales de **Píldora Bro** están firmadas con el certificado permanente `CN=DanyMaxApps, OU=Familia Bro`:

```text
SHA-256: 32:D9:36:A6:DD:3B:B5:D3:F3:8A:D8:C9:A6:78:32:98:C2:EF:35:07:CE:41:9A:BD:9B:13:4F:FC:77:44:C7:6C
```

---

## Ecosistema Familia Bro

**Píldora Bro** forma parte de la **Familia Bro**, un conjunto de aplicaciones ligeras y enfocadas en privacidad para Android:

- [**Navegador Bro**](https://github.com/DanyMaxTellez/Navegador-Bro) — Navegador launcher ligero con Bro Feed, Escudo Web, TV Cast y Bro AI.
- **Píldora Bro** — Píldora informativa interactiva sobre la barra de estado.
- *Otros integrantes del ecosistema:* **Launcher Bro**, **Icon Bro Studio**, **Wall Bro Studio**, **Widget Bro**, **Teclado Bro** y **ES File Bro**.

---

## Créditos / Credits

- **Idea, dirección de producto y diseño:** [**DanyMaxTellez**](https://github.com/DanyMaxTellez) *(DanyMaxApps / Familia Bro)*
- **Asistencia de desarrollo, ingeniería e interfaz:** **Google Antigravity**

---

## Licencia

**All Rights Reserved (Freeware)** — Gratuito para uso personal. Consulta [LICENSE](LICENSE).
