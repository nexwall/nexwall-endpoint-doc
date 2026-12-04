---
title: "KBA-E001: O computador não aparece após a instalação"
sidebar_position: 1
description: "Verifique, em ordem, o token, o endereço, o conjunto de certificados e o relógio."
---

# O computador não aparece após a instalação

## Sintoma
O agente está instalado, mas o computador não aparece em **Dispositivos** após vários minutos.

## Causa e solução
Verifique estes pontos, em ordem, no computador.

1. **Token.** Um token de inscrição é usado uma única vez e expira. Crie um novo em **Inscrição**. No Linux o arquivo do token é removido após uma inscrição bem-sucedida; se o arquivo sumiu e o computador nunca apareceu, a inscrição falhou: consulte o log (passo 4).
2. **Endereço.** `NEXWALL_URL` em `agent.conf` deve ser o endereço do Controller, com `https://` e a porta correta (8443 em um Controller próprio, 9443 em um hospedado). Controllers hospedados também precisam de `NEXWALL_SERVER_NAME`.
3. **Conjunto de certificados.** `ca.pem` e `policy.pub` devem vir do mesmo Controller. Uma CA diferente faz a conexão falhar.
4. **Log.** Linux: `journalctl -u nexwall-agent -n 50`. Windows: Visualizador de Eventos, origem `NexwallAgent`. Uma linha com `enrolment failed` e um motivo indica a causa.
5. **Relógio.** Um relógio errado por mais de alguns minutos faz os certificados parecerem inválidos. Corrija a hora e reinicie o agente.
6. **Rede.** O computador deve alcançar o Controller na porta acima; um proxy ou firewall que inspeciona TLS quebra a conexão.
