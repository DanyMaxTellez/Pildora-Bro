# Changelog — Píldora Bro

## v1.6.0-beta.2 (2026-12-26)

- **Apertura de apps desde segundo plano (Android 14/15/16):** corregido el envío de `PendingIntent` en compilación `release` (`ActivityOptions` BAL sin sobrescritura del método obsoleto de Android 13) para que tocar una notificación abra siempre su app destino aunque Píldora Bro no esté en primer plano.
- **Prioridad inteligente en píldora compacta y expandida:** las notificaciones en vivo (reproducción multimedia, temporizadores, alarmas, llamadas, navegación y descargas con progreso) pasan siempre a primer plano. Cuando no hay eventos en vivo, las notificaciones se ordenan por orden de llegada mostrando la más reciente primero. Las notificaciones de prueba ya no bloquean a las notificaciones reales.
- **Diseño más limpio:** eliminado el botón redundante *Ver guía* en la pestaña **Diseño** (mover los deslizadores X/Y ya muestra la píldora en tiempo real).

## v1.6.0-beta.1 (2026-12-26) — Primera Beta Pública

- **Cascada de 3 planos con física elástica:** vista expandida con 3 niveles visibles (tarjeta principal + 2 siguientes asomándose debajo con profundidad) en modos **Dinámico** y **Negro AMOLED**, con resortes `SpringAnimation` orgánicos al arrastrar y cambiar de tarjeta.
- **Nuevo icono oficial Familia Bro:** diseño 100 % vectorial adaptativo (normal y monocromo) adaptado a la zona segura de cualquier capa de Android sin recortes.
- **Pulido de interfaz y ergonomía Android:** interruptores con estado ON/OFF diferenciado, feedback táctil nativo (`RippleDrawable`), contraste WCAG AA, objetivos táctiles cómodos (`44–56dp`), soporte para fuentes grandes e integración de la referencia al ecosistema **Familia Bro**.
- **Estabilidad multimedia y OTP:** protección contra bitmaps `HARDWARE` en Android 8–15, controles interactivos en la vista previa multimedia, estabilidad del mazo expandido al pulsar botones y aviso verde de OTP copiado garantizado al colapsar.
- **Compilación `release` optimizada:** tamaño reducido a **~1.8 MB** con R8 + `shrinkResources`, `allowBackup="false"` y firma permanente de producción `CN=DanyMaxApps, OU=Familia Bro`.
