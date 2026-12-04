---
title: Sincronização de diretório
sidebar_position: 6
description: Use computadores, grupos, unidades organizacionais e usuários do Active Directory, LDAP ou Microsoft Entra ID como alvos de políticas.
---

# Sincronização de diretório

Computadores, grupos de segurança, unidades organizacionais e, quando o diretório os conhece, **os usuários de cada computador** vêm do Active Directory,
LDAP ou Microsoft Entra ID. As políticas podem então ter como alvo um grupo, uma UO, um usuário ou um grupo de usuários, escolhidos em listas no console.

O Controller pode ler o diretório por conta própria. Quando não alcança o seu diretório, o conector `nx-dirsync` envia os mesmos dados a partir de um servidor dentro da
sua rede. Use um dos dois por organização: cada sincronização substitui a anterior.

![Diretório](@site/docs/guide/img/en-directory.png)

## Antes de começar

1. Emita o token de inscrição de cada computador com o **nome do computador como rótulo** (`PC-0042`). É assim que um computador do diretório é associado a um dispositivo.
2. Para Active Directory ou LDAP, crie uma conta de serviço somente leitura (sem direitos de escrita e sem grupos de administradores).
3. Para o Entra ID, registre um aplicativo com as permissões de aplicativo `Device.Read.All`, `Group.Read.All` e `User.Read.All` (consentimento do administrador) e crie um segredo de cliente.

## Conectar pelo console

1. Abra **Diretório** e selecione **Conectar um diretório**.
2. Escolha o tipo e informe o endereço do servidor, a base de pesquisa, a conta e a senha, ou o ID do locatário, o ID do aplicativo e o segredo de cliente.
3. Selecione **Testar conexão**. O teste informa o que encontrou e não armazena nada.
4. Selecione **Salvar e sincronizar**. O Controller repete então a sincronização no intervalo escolhido (de 5 minutos a 24 horas).

O Controller precisa alcançar o diretório. O Entra ID é alcançado pela internet; um servidor local precisa de uma VPN ou de uma porta LDAPS publicada.
Conexões sem criptografia são recusadas. A senha ou o segredo salvo é armazenado criptografado e nunca é exibido novamente.

Se uma sincronização removesse mais de 30% dos dispositivos, nada é alterado e a página pede que você verifique o diretório. Se o diretório recusar as
credenciais, as sincronizações agendadas param até você corrigi-las.

## Conector para redes privadas (nx-dirsync)

### Preparar

1. Crie uma conta de serviço somente leitura no domínio (sem direitos de escrita e sem grupos de administradores).
2. Coloque a senha dela em um arquivo (modo 0600) e um token de API de administrador em outro.
3. Emita o token de inscrição de cada computador com o **nome do computador como rótulo** (`PC-0042`).

### Executar (Active Directory ou LDAP)

```
nx-dirsync -ldap-url ldaps://dc1.corp.example:636 -ldap-base DC=corp,DC=example \
  -ldap-bind-dn svc-nexwall@corp.example -ldap-password-file /etc/nexwall/ldap.pw -ldap-ca /etc/nexwall/dc-ca.pem \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

`-once` executa uma sincronização (para cron) e `-dry-run` mostra o que seria enviado. Um snapshot vazio ou que perde mais de 30% dos computadores é recusado.

### Microsoft Entra ID

Registre um aplicativo com as permissões de aplicativo `Device.Read.All`, `Group.Read.All` e `User.Read.All` (consentimento do administrador) e crie um segredo de cliente.

```
nx-dirsync -source entra -entra-tenant <tenant-id-or-domain> -entra-client-id <app-id> -entra-secret-file /etc/nexwall/entra.secret \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

## Usuários

O usuário de um computador é lido do diretório: o atributo `managedBy` no Active Directory, os proprietários registrados no Entra ID. Um computador sem proprietário
não tem usuário, e uma política voltada a um usuário nunca se aplica a ele.

:::note Testado com
O conector é coberto por testes automatizados. Ainda não foi testado contra um Active Directory ou locatário Entra de produção; relate as diferenças que encontrar.
:::
