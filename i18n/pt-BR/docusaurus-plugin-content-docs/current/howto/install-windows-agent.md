---
title: Instalar o agente no Windows
sidebar_position: 2
description: Execute o instalador em um PowerShell de administrador.
---

# Instalar o agente no Windows

1. Crie um token de cadastro em **Cadastro** e salve-o em um arquivo de texto no computador.
2. Copie para o computador o instalador e os arquivos do conjunto de chaves (`ca.pem`, `policy.pub`).
3. Em um PowerShell de administrador:
   ```
   msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
     NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
   ```
4. O serviço `NexwallAgent` inicia e se cadastra. Confira com `Get-Service NexwallAgent`.
5. O computador aparece em **Dispositivos**. O instalador ainda não é assinado (KBA-E003).
