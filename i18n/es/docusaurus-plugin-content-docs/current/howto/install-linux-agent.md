---
title: Instalar el agente en Linux
sidebar_position: 1
description: Instale el paquete, el conjunto de claves y el token, y vea el equipo en la consola.
---

# Instalar el agente en Linux

1. En la consola abra **Inscripción** y cree un token para este equipo.
2. Instale el paquete: `apt install ./nexwall-agent_<version>_amd64.deb` (Debian, Ubuntu) o `dnf install ./nexwall-agent-<version>.x86_64.rpm`.
3. Copie `ca.pem`, `policy.pub` y `update.pub` a `/etc/nexwall/`.
4. Edite `/etc/nexwall/agent.conf`:
   ```
   NEXWALL_URL=https://controller.example:8443
   NEXWALL_POLICY_KEY=/etc/nexwall/policy.pub
   NEXWALL_UPDATE_KEY=/etc/nexwall/update.pub
   ```
5. Guarde el token: `install -m 0600 /dev/stdin /etc/nexwall/enrol-token <<< "<token>"`.
6. Inicie el servicio: `systemctl restart nexwall-agent`.
7. Abra **Dispositivos**: el equipo aparece en un minuto. Si no aparece, vea KBA-E001.
