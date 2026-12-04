---
title: Instalar el Controller y los agentes
sidebar_position: 2
description: Orden de instalación, tokens de inscripción, el paquete Linux y el instalador de Windows, y cómo comprobar que un equipo informa.
---

# Instalar el Controller y los agentes

## Antes de empezar

- Un servidor para el Controller. Debian 12 con systemd es el sistema probado. Los socios pueden usar en su lugar el Controller que
  Nexwall aloja para ellos; la consola y todo lo que sigue funcionan igual.
- Un equipo Linux y/o un equipo Windows 10 x64 para la primera prueba. Una máquina virtual sirve. **No use un equipo de
  producción.**
- Los equipos deben alcanzar el Controller en TCP 8443 (la dirección del Controller en la configuración del agente; los Controllers alojados usan 9443).
  Los administradores acceden a la consola desde un navegador.

## 1. Controller

Siga `INSTALL-SERVER.md` para un servidor (unos cinco minutos), o el chart de Kubernetes para un Controller alojado. Guarde la contraseña de
copia de seguridad que crea el instalador. Abra la dirección de la consola e inicie sesión (Controllers alojados: desde el Portal de Socios).

## 1a. Descargar los instaladores

Abra **Instaladores** en la consola (grupo Dispositivos e Inscripción). La página lista los paquetes Linux (`.deb`, `.rpm`) de esta
versión con su SHA-256. Descargue el de su sistema y compare la suma de verificación antes de instalar. Si el instalador de Windows
no aparece en la lista, su Controller aún no lo incluye: consulte a su socio o al soporte de Nexwall.

![Página de instaladores](@site/docs/guide/img/en-downloads.png)

## 2. Token de inscripción

En la consola abra **Inscripción** y cree un token. Es de un solo uso y caduca. Cree un token por equipo. La página muestra los
comandos exactos para Linux y Windows con la dirección de su Controller ya rellenada.

![Página de inscripción](@site/docs/guide/img/en-enrol.png)

## 3. Agente Linux

1. Instale el paquete `nexwall-agent` (DEB o RPM).
2. Copie el conjunto del agente (`ca.pem`, `policy.pub`, `update.pub`) a `/etc/nexwall/`.
3. En `/etc/nexwall/agent.conf` establezca `NEXWALL_URL` y las rutas de las claves. Para recibir el feed de vulnerabilidades automáticamente establezca también
   `NEXWALL_ADVISORY_KEY` (consulte [Software vulnerable](vulnerabilities.md)).
4. Ponga el token en `/etc/nexwall/enrol-token` (modo 0600) y ejecute `systemctl restart nexwall-agent`.

## 4. Agente Windows

En un PowerShell de administrador, con los archivos del conjunto en el equipo:

```
msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
  NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
```

El servicio `NexwallAgent` se inicia, se inscribe e inicia el sensor de Windows. Windows Defender sigue siendo el antivirus; Nexwall nunca
se registra como tal. El instalador aún no está firmado, por lo que SmartScreen puede advertir.

## Canal de respuesta (aislar, recopilar, terminar un proceso)

Las acciones de respuesta solo llegan a un equipo cuyo agente tiene activado el canal de respuesta. Cada orden está firmada y el agente la comprueba
con la clave de políticas, por lo que el canal necesita `NEXWALL_POLICY_KEY`.

- **Compilaciones del agente hasta 0.1.0-rc1.23:** el canal está **desactivado** hasta que lo active con `NEXWALL_RESPONSE=on`.
- **Compilaciones posteriores:** una instalación **nueva** lo tiene activado una vez configurada la clave de políticas. Una actualización conserva lo que el equipo
  tenía. Para mantenerlo desactivado, establezca `NEXWALL_RESPONSE=off` (Windows: `msiexec ... NEXWALL_RESPONSE=off`; Linux: establezca
  `NEXWALL_RESPONSE=off` en el entorno de la primera instalación o en `agent.conf`).

Para cambiarlo en un equipo instalado, edite la configuración del agente (Linux `/etc/nexwall/agent.conf`, Windows
`C:\ProgramData\Nexwall\agent.conf`), establezca `NEXWALL_RESPONSE=on` u `off` y reinicie el agente (`systemctl restart
nexwall-agent`, o `Restart-Service NexwallAgent`).

## 5. Comprobar

En un minuto el equipo aparece en **Dispositivos** con su sistema operativo, la versión del agente y la salud de cada sensor.

![Dispositivos](@site/docs/guide/img/en-devices.png)

Si no aparece, consulte el artículo de la base de conocimiento *El equipo no aparece tras la instalación*.

## Relé de correo (operador)

El alertador del Controller envía el correo de alertas y de respuesta. Sin un relé, las rutas de correo quedan en cola y esperan. Configúrelo en los valores de Helm:

```
mail:
  host: smtp.example.net      # relay address
  port: 587                   # 587 STARTTLS, 465 with implicitTLS, 25 with plaintextPrivate
  from: endpoint@example.net  # sender address
  plaintextPrivate: false     # true only for a relay on a private address (for example a VPN) with no TLS and no login
  implicitTLS: false
```

Aplíquelo con `helm upgrade --reuse-values --set mail.host=... --set mail.from=...`. Luego agregue una ruta de correo en la consola y revise **Entregas recientes**.
