---
title: Límites de esta versión
sidebar_position: 9
description: Lo que la versión candidata aún no hace y lo que se ha probado y lo que no.
---

# Límites de esta versión

| En esta candidata | No incluido (versiones posteriores) |
|---|---|
| Agente Linux (DEB, RPM) y agente Windows (MSI, servicio) | macOS; Windows 11 y Server no están probados |
| Controller en un servidor y en el clúster de laboratorio alojado, consola, API de administración | Alta disponibilidad |
| Telemetría: osquery y Falco en Linux; Fibratus en Windows | Sensores de red, motor antivirus |
| Alertas con correo y webhook; respuesta con aprobación | Aislamiento mediante el firewall de Nexwall |
| Siete opciones de protección (consulte [Políticas](policies.md)); bloqueo de programas y nombres web en modo enforce (consulte [Aplicar bloqueo](enforcement.md)) | Bloqueo por contenido de archivo (se inicia una copia renombrada de un programa bloqueado); el DNS cifrado (DoH/DoT) no se filtra |
| Inventario de software y avisos de vulnerabilidades para paquetes de Debian y Ubuntu | Avisos para software de Windows, macOS, basado en RPM y Alpine |
| Actualizaciones firmadas con reversión | Binarios de Windows firmados |

Además:

- La protección web por nombre es un filtro DNS: un navegador que usa su propio DNS cifrado (DoH/DoT) no se filtra, y un programa que se conecta a una dirección fija sin consulta tampoco. En Linux, las reglas por dirección añaden algo de protección y pueden bloquear otros sitios de la misma dirección.
- El bloqueo de aplicaciones es por nombre de programa, no por contenido de archivo. Windows necesita `nx-blocked.exe` del agente junto a él. Linux necesita root y un kernel con eventos de permiso de fanotify; si el kernel no los tiene, el estado lo indica.
- No hay componente de kernel; un administrador local puede detener el agente (la protección contra manipulación informa y restaura las opciones).
- Los usuarios y grupos del directorio se probaron automáticamente, no contra un directorio de producción.
- Idiomas de la consola: inglés, español, portugués e italiano.

## Matriz de compatibilidad

| Componente | Probado | Se espera que funcione, no probado |
|---|---|---|
| Controller | Debian 12 (un servidor), k3s | Ubuntu 22.04 y 24.04 |
| Agente Linux | Debian 12 | Debian 13, Ubuntu 22.04 y 24.04, Rocky y Alma 9 |
| Agente Windows | Windows 10 Pro x64 | Windows 11 |
