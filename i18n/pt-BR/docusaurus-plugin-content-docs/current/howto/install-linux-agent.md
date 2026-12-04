---
title: Instalar o agente no Linux
sidebar_position: 1
description: Instale o pacote, o conjunto de chaves e o token, e veja o computador no console.
---

# Instalar o agente no Linux

1. No console abra **Cadastro** e crie um token para este computador.
2. Instale o pacote: `apt install ./nexwall-agent_<version>_amd64.deb` (Debian, Ubuntu) ou `dnf install ./nexwall-agent-<version>.x86_64.rpm`.
3. Copie `ca.pem`, `policy.pub` e `update.pub` para `/etc/nexwall/`.
4. Edite `/etc/nexwall/agent.conf`:
   ```
   NEXWALL_URL=https://controller.example:8443
   NEXWALL_POLICY_KEY=/etc/nexwall/policy.pub
   NEXWALL_UPDATE_KEY=/etc/nexwall/update.pub
   ```
5. Salve o token: `install -m 0600 /dev/stdin /etc/nexwall/enrol-token <<< "<token>"`.
6. Inicie o serviço: `systemctl restart nexwall-agent`.
7. Abra **Dispositivos**: o computador aparece em até um minuto. Se não aparecer, veja a KBA-E001.
