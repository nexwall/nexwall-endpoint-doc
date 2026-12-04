---
title: Instalar o Controller e os agentes
sidebar_position: 2
description: Ordem de instalação, tokens de inscrição, o pacote Linux e o instalador do Windows, e como verificar se um computador está relatando.
---

# Instalar o Controller e os agentes

## Antes de começar

- Um servidor para o Controller. Debian 12 com systemd é o sistema testado. Os parceiros podem usar, em vez disso, o Controller que a
  Nexwall hospeda para eles; o console e tudo o que segue funcionam da mesma forma.
- Um computador Linux e/ou um computador Windows 10 x64 para o primeiro teste. Uma máquina virtual serve. **Não use um computador de
  produção.**
- Os computadores devem alcançar o Controller na TCP 8443 (o endereço do Controller nas configurações do agente; Controllers hospedados usam 9443).
  Os administradores acessam o console em um navegador.

## 1. Controller

Siga o `INSTALL-SERVER.md` para um servidor (cerca de cinco minutos), ou o chart do Kubernetes para um Controller hospedado. Guarde a senha de
backup criada pelo instalador. Abra o endereço do console e faça login (Controllers hospedados: pelo Portal de Parceiros).

## 1a. Baixar os instaladores

Abra **Instaladores** no console (grupo Dispositivos e Inscrição). A página lista os pacotes Linux (`.deb`, `.rpm`) desta
versão com o SHA-256. Baixe o do seu sistema e compare a soma de verificação antes de instalar. Se o instalador do Windows
não estiver listado, o seu Controller ainda não o inclui: consulte o seu parceiro ou o suporte da Nexwall.

![Página de instaladores](@site/docs/guide/img/en-downloads.png)

## 2. Token de inscrição

No console, abra **Inscrição** e crie um token. Ele é de uso único e expira. Crie um token por computador. A página mostra os
comandos exatos para Linux e Windows com o endereço do seu Controller já preenchido.

![Página de inscrição](@site/docs/guide/img/en-enrol.png)

## 3. Agente Linux

1. Instale o pacote `nexwall-agent` (DEB ou RPM).
2. Copie o pacote do agente (`ca.pem`, `policy.pub`, `update.pub`) para `/etc/nexwall/`.
3. Em `/etc/nexwall/agent.conf` defina `NEXWALL_URL` e os caminhos das chaves. Para receber o feed de vulnerabilidades automaticamente defina também
   `NEXWALL_ADVISORY_KEY` (veja [Software vulnerável](vulnerabilities.md)).
4. Coloque o token em `/etc/nexwall/enrol-token` (modo 0600) e execute `systemctl restart nexwall-agent`.

## 4. Agente Windows

Em um PowerShell de administrador, com os arquivos do pacote no computador:

```
msiexec /i nexwall-endpoint-<version>-x64.msi /qn NEXWALL_URL=https://<server>:8443 NEXWALL_CA_FILE=C:\path\ca.pem ^
  NEXWALL_POLICY_KEY_FILE=C:\path\policy.pub NEXWALL_POLICY_KEY_ID=<id> NEXWALL_ENROL_TOKEN_FILE=C:\path\token.txt
```

O serviço `NexwallAgent` inicia, se inscreve e inicia o sensor do Windows. O Windows Defender continua sendo o antivírus; a Nexwall nunca
se registra como tal. O instalador ainda não é assinado, então o SmartScreen pode avisar.

## Canal de resposta (isolar, coletar, encerrar um processo)

As ações de resposta só chegam a um computador cujo agente tenha o canal de resposta ativado. Cada ordem é assinada e o agente a verifica
com a chave de políticas, portanto o canal precisa de `NEXWALL_POLICY_KEY`.

- **Builds do agente até 0.1.0-rc1.23:** o canal fica **desativado** até você ativá-lo com `NEXWALL_RESPONSE=on`.
- **Builds posteriores:** uma instalação **nova** o tem ativado assim que a chave de políticas é configurada. Uma atualização mantém o que o computador
  tinha. Para mantê-lo desativado, defina `NEXWALL_RESPONSE=off` (Windows: `msiexec ... NEXWALL_RESPONSE=off`; Linux: defina
  `NEXWALL_RESPONSE=off` no ambiente da primeira instalação ou em `agent.conf`).

Para alterá-lo em um computador já instalado, edite a configuração do agente (Linux `/etc/nexwall/agent.conf`, Windows
`C:\ProgramData\Nexwall\agent.conf`), defina `NEXWALL_RESPONSE=on` ou `off` e reinicie o agente (`systemctl restart
nexwall-agent`, ou `Restart-Service NexwallAgent`).

## 5. Verificar

Em um minuto o computador aparece em **Dispositivos** com o sistema operacional, a versão do agente e a saúde de cada sensor.

![Dispositivos](@site/docs/guide/img/en-devices.png)

Se não aparecer, veja o artigo da base de conhecimento *O computador não aparece após a instalação*.

## Relé de e-mail (operador)

O e-mail de alertas e de resposta é enviado pelo alertador do Controller. Sem um relé, as rotas de e-mail ficam em fila e aguardam. Configure-o nos valores do Helm:

```
mail:
  host: smtp.example.net      # relay address
  port: 587                   # 587 STARTTLS, 465 with implicitTLS, 25 with plaintextPrivate
  from: endpoint@example.net  # sender address
  plaintextPrivate: false     # true only for a relay on a private address (for example a VPN) with no TLS and no login
  implicitTLS: false
```

Aplique com `helm upgrade --reuse-values --set mail.host=... --set mail.from=...`. Depois adicione uma rota de e-mail no console e verifique **Entregas recentes**.
