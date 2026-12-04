---
title: Aplicar o bloqueio
sidebar_position: 5
description: Como o controle de aplicativos e a proteção web bloqueiam em modo enforce, como mudar com segurança e o que não conseguem fazer.
---

# Aplicar o bloqueio

O controle de aplicativos e a proteção web têm três modos: **off**, **monitor** e **enforce**. Os computadores começam em **monitor**:
relatam o que bloqueariam e não bloqueiam nada. Nada é bloqueado até que você, ou o parceiro que gerencia o Controller,
defina **enforce**.

## Mudar com segurança

1. Deixe a opção em **monitor** por alguns dias e leia os achados e os alertas.
2. Adicione exclusões ou remova entradas que eram legítimas.
3. Defina **enforce** primeiro para um grupo de teste (veja [Políticas](policies.md)) e depois para todos.
4. Abra a página de **saúde** do computador: cada opção mostra `COMPLIANT`, `NON_COMPLIANT` ou `MONITOR_ONLY` com um motivo. Uma opção
   que não pode ser aplicada em um computador informa isso; nunca é relatada como aplicada quando não está.

## Controle de aplicativos

| | Linux | Windows |
|---|---|---|
| Como uma inicialização é recusada | O kernel consulta o agente antes de um programa executar (fanotify) | O Windows inicia o `nx-blocked.exe` no lugar (Image File Execution Options) |
| O que a pessoa vê | O programa não inicia | Uma mensagem informa que o programa está bloqueado pela política |
| Lista de permissão | Caminhos e hashes SHA-256; todo o resto é recusado | Não disponível nesta versão |
| Nunca bloqueados | O agente, shells, serviços do sistema e ferramentas de administração remota | O agente e os programas do sistema |

O bloqueio é por **nome de programa**. Uma cópia renomeada inicia e é relatada como um novo aplicativo em modo monitor.

## Proteção web

O agente executa um pequeno filtro DNS no computador. Em modo enforce, o DNS do computador é enviado a ele. Nomes listados (e seus
subdomínios), curingas e categorias recebem "no such name"; toda outra consulta é encaminhada sem alteração aos servidores DNS que o
computador usava antes. Desativar a opção restaura o DNS do computador.

- As categorias são consultadas no Controller. Se a consulta não responde em cerca de 1,5 segundo, o nome é permitido e o
  estado informa isso.
- O filtro não enxerga DNS criptografado (DoH/DoT) nem conexões a um endereço fixo.
- Se o agente for parado ou encerrado, a próxima inicialização remove o redirecionamento, de modo que o computador não perde o DNS.

Veja também [KBA-E004](../kba/kba-e004.md), [KBA-E013](../kba/kba-e013.md) e [KBA-E014](../kba/kba-e014.md).
