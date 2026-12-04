---
title: "KBA-E008: Os e-mails de alerta não chegam"
sidebar_position: 8
description: "A rota, o relé de e-mail e a lista de entregas mostram onde para."
---

# Os e-mails de alerta não chegam

## Verificações
1. **Configurações**, **Rotas de notificação**: a rota existe, o endereço está correto e a severidade mínima não é maior que a do alerta esperado.
2. **Configurações**, **Entregas recentes**: uma entrega com falha mostra o último erro. `connection refused` ou `authentication failed` significa que o relé de e-mail não está configurado ou não está acessível.
3. O relé de e-mail é escolhido pelo operador do Controller, não pela organização. Em um Controller próprio, configure o relé no serviço de alertas (veja [Relé de e-mail](../guide/install.md#relé-de-e-mail-operador)); em um hospedado, consulte o parceiro ou o suporte da Nexwall.
4. Verifique a pasta de spam do destinatário; as mensagens saem do endereço configurado pelo operador.
5. Um webhook que falha mostra o status HTTP na mesma lista.
