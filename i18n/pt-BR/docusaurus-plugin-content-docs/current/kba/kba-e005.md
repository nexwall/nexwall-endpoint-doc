---
title: "KBA-E005: A página Vulnerabilidades está vazia"
sidebar_position: 5
description: "A verificação de software está desativada, o feed não chegou ou a plataforma não é coberta."
---

# A página Vulnerabilidades está vazia

## Sintoma
**Vulnerabilidades** não mostra achados, ou um aviso diz que a verificação está desativada.

## Verificações
1. O aviso "Software scanning is off": escolha **Turn on software scanning**. Aguarde alguns minutos.
2. O computador tem a chave de avisos. Linux: `NEXWALL_ADVISORY_KEY` em `/etc/nexwall/agent.conf`. Windows: a propriedade do instalador `NEXWALL_ADVISORY_KEY_FILE`. Sem ela o agente não pode confiar em um feed e não relata nada.
3. O feed chegou ao computador: no Linux existe `/var/lib/nexwall-agent/advisories/feed.json`. Se a chave de atualização está configurada, o feed chega sozinho; caso contrário, copie para lá o feed assinado.
4. A plataforma é coberta. Há avisos para pacotes do Debian 12 e 13 e do Ubuntu 20.04, 22.04, 24.04 e 25.10. Computadores Windows, macOS, baseados em RPM e Alpine são inventariados, mas ainda não têm avisos, então não mostram nada. Isso significa "não coberto", não "não vulnerável".
5. O log: `journalctl -u nexwall-agent | grep -i advisory` indica se um feed foi recusado (veja KBA-E006).
