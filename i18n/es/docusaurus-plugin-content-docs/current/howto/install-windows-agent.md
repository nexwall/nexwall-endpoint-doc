---
title: Instalar el agente en Windows
sidebar_position: 2
description: Ejecute el instalador desde un PowerShell de administrador.
---

# Instalar el agente en Windows

1. Cree un token de registro en **Inscripción** y guárdelo en un archivo de texto en el equipo.
2. Copie al equipo el instalador y los archivos del conjunto de claves (`ca.pem`, `policy.pub`).
3. En un PowerShell de administrador:
   ```
   msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
     NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
   ```
4. El servicio `NexwallAgent` se inicia y se registra. Compruébelo con `Get-Service NexwallAgent`.
5. El equipo aparece en **Dispositivos**. El instalador aún no está firmado (KBA-E003).
