---
title: "KBA-E008: Los correos de alerta no llegan"
sidebar_position: 8
description: "La ruta, el relé de correo y la lista de entregas indican dónde se detiene."
---

# Los correos de alerta no llegan

## Comprobaciones
1. **Configuración**, **Rutas de notificación**: la ruta existe, la dirección es correcta y la severidad mínima no es mayor que la de la alerta esperada.
2. **Configuración**, **Entregas recientes**: una entrega fallida muestra el último error. `connection refused` o `authentication failed` significa que el relé de correo no está configurado o no es accesible.
3. El relé de correo lo elige el operador del Controller, no la organización. En un Controller propio, configure el relé en el servicio de alertas (consulte [Relé de correo](../guide/install.md#relé-de-correo-operador)); en uno alojado, consulte al socio o al soporte de Nexwall.
4. Revise la carpeta de spam del destinatario; los mensajes llegan desde la dirección que configuró el operador.
5. Un webhook que falla muestra el estado HTTP en la misma lista.
