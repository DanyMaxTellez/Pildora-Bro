# Changelog — Píldora Bro

## v1.6.0-beta.2 (2026-12-27)

- **Ajuste dinámico al reloj y escudo anti-solapamiento (`0 %` consumo extra):** cuando la píldora está ubicada en la barra de estado, mide automáticamente el ancho real de la hora actual (`12 h / 24 h`, `3` o `4` dígitos y escala de fuente del sistema) para desplazarse suavemente y no tapar nunca el reloj, desconectándose por completo cuando la pantalla se apaga o no hay alertas activas.
- **Apertura fiable desde segundo plano (Android 14 / 15 / 16):** corregido el bundle de envío `ActivityOptions` (modo `BAL` exclusivo de remitente, soporte para intents `Activity` y `Broadcast` y respaldo directo al paquete si un intent caduca) para abrir siempre la app destino al tocar su tarjeta.
- **Prioridad inteligente + orden de llegada:** las notificaciones en vivo (reproducción multimedia, temporizadores, alarmas, llamadas, navegación y descargas con progreso) pasan siempre a primer plano; cuando no hay actividades en vivo, se muestra siempre la última notificación recibida primero.
- **Interfaz más limpia:** eliminado el botón redundante *Ver guía* en la pestaña **Diseño**.

## v1.6.0-beta.1 (2026-12-26) — Primera Beta Pública

- **Cascada de 3 planos con física elástica:** vista expandida con 3 niveles visibles (tarjeta principal + 2 siguientes asomándose debajo con profundidad) en modos **Dinámico** y **Negro AMOLED**, con resortes `SpringAnimation` orgánicos al arrastrar y cambiar de tarjeta.
- **Nuevo icono oficial Familia Bro:** diseño 100 % vectorial adaptativo (normal y monocromo) adaptado a la zona segura de cualquier capa de Android sin recortes.
- **Pulido de interfaz y ergonomía Android:** interruptores con estado ON/OFF diferenciado, feedback táctil nativo (`RippleDrawable`), contraste WCAG AA, objetivos táctiles cómodos (`44–56dp`), soporte para fuentes grandes e integración de la referencia al ecosistema **Familia Bro**.
- **Estabilidad multimedia y OTP:** protección contra bitmaps `HARDWARE` en Android 8–15, controles interactivos en la vista previa multimedia, estabilidad del mazo expandido al pulsar botones y aviso verde de OTP copiado garantizado al colapsar.
- **Compilación `release` optimizada:** tamaño reducido a **~1.8 MB** con R8 + `shrinkResources`, `allowBackup="false"` y firma permanente de producción `CN=DanyMaxApps, OU=Familia Bro`.
