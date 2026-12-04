---
title: "KBA-E015: A verificação de malware não gera alerta em um computador"
sidebar_position: 15
description: "O que verificar quando o scanner não relata o arquivo de autoteste."
---

# A verificação de malware não gera alerta em um computador

## Sintoma
O arquivo de autoteste (veja [Testar o scanner de malware](../howto/test-the-scanner.md)) é criado e nenhum alerta aparece após dez minutos.

## Causa
- A opção está em **off**, ou a política não chegou ao computador (verifique o último contato e a revisão da política).
- Nenhum conjunto de regras chegou ainda: o estado diz que aguarda o conjunto de regras YARA. O computador deve alcançar o Controller e ter a chave de atualização configurada.
- Os programas YARA não estão no computador ("the YARA programs are not installed"). Reinstale o pacote atual do agente.
- O arquivo está em uma pasta que não é verificada ou está excluída, ou é maior que o limite de tamanho.
- O mesmo conteúdo de arquivo já foi relatado nas últimas 24 horas (um alerta por arquivo e regra por dia).
- Linux: um serviço de agente antigo rodava com um `/tmp` privado e não enxergava arquivos ali. Atualize para o pacote atual.

## O que fazer
Abra a página de saúde do computador e leia o estado de **Malware signatures (YARA)**: ele indica qual dos casos acima se aplica. Repita o teste com um arquivo em uma pasta de usuário como `/root` ou `C:\Users\Public`. Se o estado estiver saudável e o alerta continuar sem aparecer, colete o pacote de diagnóstico ([KBA-E011](./kba-e011.md)) e contate o suporte.
