---
title: Políticas
sidebar_position: 4
description: A política base, as políticas nomeadas com prioridades e alvos, as sete opções de proteção e o que cada uma realmente faz hoje.
---

# Políticas

Uma política diz como os computadores devem ser protegidos. Cada opção de proteção está em **off**, **monitor** (apenas relatar) ou **enforce**.

## Como as políticas se combinam

- A **política base** se aplica a todos os computadores da organização. Uma opção da política base pode ser **travada**, de modo que nenhuma
  outra política possa alterá-la.
- As **políticas nomeadas** ficam em uma lista ordenada. A prioridade 1 é a mais alta. Uma política se aplica aos computadores que ela **tem como alvo**: todos,
  um grupo, uma unidade organizacional, uma tag, um computador específico, um usuário ou um grupo de usuários. Escolha os alvos na lista (pesquise e marque) em vez de digitar nomes.
- Para um computador, a política base e todas as políticas correspondentes são combinadas; a de maior prioridade vence quando divergem, a menos que a política base tenha travado a opção.
- Abra um computador e veja sua **política efetiva** para saber quais políticas corresponderam e quais foram ignoradas, e por quê.

![Políticas](@site/docs/guide/img/en-policies.png)

## Criar uma política

Abra **Políticas**, escolha **Nova política**, dê um nome, escolha a quem ela se aplica e defina as opções de proteção. As categorias web e
os aplicativos são escolhidos em listas pesquisáveis.

![Editor de políticas](@site/docs/guide/img/en-policy-editor.png)

## As opções de proteção

| Opção | O que faz hoje |
|---|---|
| Firewall do computador | Uma lista de permissão de entrada; o vínculo com o Controller é sempre mantido. Aplicar enforce sem uma regra de permissão é recusado ao salvar. Regras criadas por outros produtos não são removidas. |
| Controle de dispositivos | Bloqueia dispositivos de armazenamento USB retirando sua autorização no kernel; é possível listar os ids de fabricante e produto permitidos. |
| Proteção web | Em **enforce** o computador responde "no such name" para os domínios listados (e seus subdomínios), para curingas como `*.example.net` e para as **categorias** escolhidas, por meio de um pequeno filtro DNS que roda no computador. Todo o resto é encaminhado sem alteração aos servidores DNS que o computador já usava. No Linux as regras por endereço também são mantidas. Em **monitor** apenas gera um achado. Veja [Aplicar o bloqueio](enforcement.md). |
| Assinaturas de malware (YARA) | Programas e scripts novos e alterados nos locais habituais são verificados contra famílias de malware conhecidas. **Monitor** gera um alerta, **enforce** também move o arquivo para a quarentena. Veja [Verificação de malware](malware-scanning.md). |
| Controle de aplicativos | Em **monitor**, os aplicativos e categorias escolhidos são relatados quando iniciam. Em **enforce** são recusados na inicialização, no Linux e no Windows. Uma lista de permissão de caminhos ou hashes pode ser usada no lugar. O bloqueio é por nome de programa. Veja [Aplicar o bloqueio](enforcement.md). |
| Exclusões | Eventos de um caminho ou processo são descartados no agente; regras de alerta podem ser excluídas no Controller. |
| Proteção contra ameaças | Desativar regras, definir uma severidade mínima, escolher regras para as quais o isolamento é solicitado (uma pessoa ainda aprova). |
| Antiadulteração | Uma opção de firewall, USB ou web alterada é restaurada e relatada; um computador que para de relatar gera um alerta após cinco minutos. |

## Verificação de software

A verificação do software instalado em busca de vulnerabilidades conhecidas é ativada na página **Vulnerabilidades**; veja [Software vulnerável](vulnerabilities.md).
