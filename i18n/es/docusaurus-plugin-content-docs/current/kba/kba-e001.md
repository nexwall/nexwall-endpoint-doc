---
title: "KBA-E001: El equipo no aparece tras la instalación"
sidebar_position: 1
description: "Compruebe, en orden, el token, la dirección, el conjunto de certificados y el reloj."
---

# El equipo no aparece tras la instalación

## Síntoma
El agente está instalado pero el equipo no figura en **Dispositivos** después de varios minutos.

## Causa y solución
Compruebe estos puntos en orden en el equipo.

1. **Token.** Un token de inscripción se usa una sola vez y caduca. Cree uno nuevo en **Inscripción**. En Linux el archivo del token se elimina tras una inscripción correcta; si falta el archivo y el equipo nunca apareció, la inscripción falló: consulte el registro (paso 4).
2. **Dirección.** `NEXWALL_URL` en `agent.conf` debe ser la dirección del Controller, con `https://` y el puerto correcto (8443 en un Controller propio, 9443 en uno alojado). Los Controller alojados también necesitan `NEXWALL_SERVER_NAME`.
3. **Conjunto de certificados.** `ca.pem` y `policy.pub` deben proceder del mismo Controller. Una CA distinta hace fallar la conexión.
4. **Registro.** Linux: `journalctl -u nexwall-agent -n 50`. Windows: Visor de eventos, origen `NexwallAgent`. Una línea con `enrolment failed` y un motivo indica la causa.
5. **Reloj.** Un reloj desfasado más de unos minutos hace que los certificados parezcan inválidos. Corrija la hora y reinicie el agente.
6. **Red.** El equipo debe alcanzar el Controller en el puerto indicado; un proxy o firewall que inspeccione TLS rompe la conexión.
