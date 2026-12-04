---
title: Limites desta versão
sidebar_position: 9
description: O que a versão candidata ainda não faz, e o que foi e o que não foi testado.
---

# Limites desta versão

| Nesta candidata | Fora dela (versões futuras) |
|---|---|
| Agente Linux (DEB, RPM) e agente Windows (MSI, serviço) | macOS; Windows 11 e Server não foram testados |
| Controller em um servidor e no cluster de laboratório hospedado, console, API de administração | Alta disponibilidade |
| Telemetria: osquery e Falco no Linux; Fibratus no Windows | Sensores de rede, mecanismo antivírus |
| Alertas com e-mail e webhook; resposta com aprovação | Isolamento por meio do firewall da Nexwall |
| Sete opções de proteção (veja [Políticas](policies.md)); bloqueio de programas e nomes web em modo enforce (veja [Aplicar o bloqueio](enforcement.md)) | Bloqueio por conteúdo de arquivo (uma cópia renomeada de um programa bloqueado inicia); o DNS criptografado (DoH/DoT) não é filtrado |
| Inventário de software e avisos de vulnerabilidades para pacotes Debian e Ubuntu | Avisos para software de Windows, macOS, baseado em RPM e Alpine |
| Atualizações assinadas com reversão | Binários do Windows assinados |

Além disso:

- A proteção web por nome é um filtro DNS: um navegador que usa seu próprio DNS criptografado (DoH/DoT) não é filtrado, e um programa que se conecta a um endereço fixo sem consulta também não. No Linux, as regras por endereço acrescentam alguma proteção e podem bloquear outros sites no mesmo endereço.
- O bloqueio de aplicativos é por nome de programa, não por conteúdo de arquivo. O Windows precisa do `nx-blocked.exe` do agente ao lado dele. O Linux precisa de root e de um kernel com eventos de permissão do fanotify; se o kernel não os tem, o estado informa.
- Não há componente de kernel; um administrador local pode parar o agente (a proteção contra adulteração relata e restaura as opções).
- Usuários e grupos do diretório foram testados automaticamente, não contra um diretório de produção.
- Idiomas do console: inglês, espanhol, português e italiano.

## Matriz de suporte

| Componente | Testado | Esperado funcionar, não testado |
|---|---|---|
| Controller | Debian 12 (um servidor), k3s | Ubuntu 22.04 e 24.04 |
| Agente Linux | Debian 12 | Debian 13, Ubuntu 22.04 e 24.04, Rocky e Alma 9 |
| Agente Windows | Windows 10 Pro x64 | Windows 11 |
