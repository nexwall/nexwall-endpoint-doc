---
title: Software vulnerável
sidebar_position: 5
description: Como o Nexwall Endpoint encontra programas instalados com vulnerabilidades conhecidas, como o feed de avisos é gerado e entregue, e como ler e agir sobre os resultados.
---

# Software vulnerável

:::tip Um recurso para lembrar
O Nexwall Endpoint mantém um **inventário de cada programa instalado em cada computador, com sua versão**, e o compara com uma lista
continuamente atualizada de vulnerabilidades conhecidas. Você vê, em uma página e no painel, **quantos computadores são afetados e
quais programas precisam de atualização**, e pode ser avisado por e-mail quando surge uma vulnerabilidade séria. A Nexwall também publica a própria lista
como um site público para parceiros e clientes.
:::

## O que é coletado

O agente lê o software instalado, sem varrer arquivos nem a rede:

| Plataforma | Fonte do inventário |
|---|---|
| Linux | O banco de dados de pacotes: dpkg, apk ou RPM. |
| Windows | Os programas registrados para toda a máquina (64 e 32 bits). Atualizações, hotfixes e componentes ocultos do sistema ficam de fora; programas instalados para um único usuário não são lidos. |
| macOS | Os pacotes de aplicativos em `/Applications` e `/System/Applications`. |

O inventário é comparado no próprio computador com um feed de avisos assinado. Apenas os achados saem do computador.

## O feed de avisos

Um feed é uma lista assinada de vulnerabilidades, cada uma com o pacote afetado, a versão da distribuição e a **primeira versão que a corrige**.
A Nexwall o gera a cada seis horas a partir do **Debian Security Tracker**, dos **Ubuntu Security Notices** e do **catálogo da CISA de vulnerabilidades exploradas ativamente**,
e o classifica com o **Exploit Prediction Scoring System** (EPSS). O resultado é:

- **Crítica**: sabidamente explorada por atacantes agora.
- **Alta**: o tracker a classifica como alta, ou a pontuação de predição indica que a exploração é provável (50% ou mais).
- **Média**: o tracker a classifica como média ou não a triou, e existe uma atualização de segurança.

O feed contém correções lançadas como atualizações de segurança após uma versão da distribuição, e vulnerabilidades sem correção que são classificadas
ou exploradas. Correções já incluídas na versão não são listadas, porque toda instalação as tem.

O agente confia em um feed somente se a assinatura é verificada por uma chave que lhe foi dada, se ele não é mais antigo que o já em uso, se não
expirou e se cada entrada está bem formada. Um feed que falha em qualquer verificação é recusado por inteiro e o anterior permanece; um computador nunca relata
"não vulnerável" porque um feed foi danificado.

## Ativar

Abra **Vulnerabilidades** e escolha **Turn on software scanning**. Isso ativa as opções `vuln.scan` e `inventory.device` na
política base. Os primeiros resultados chegam em alguns minutos, e depois a cada mudança no software ou no feed.

![Vulnerabilidades](@site/docs/guide/img/en-vulnerabilities.png)

Nos computadores, o agente precisa da chave que assina o feed (`NEXWALL_ADVISORY_KEY` em `agent.conf`, ou a propriedade do instalador
`NEXWALL_ADVISORY_KEY_FILE` no Windows). Com a chave de atualização também definida, o feed é recebido pelo canal de atualização e não exige nenhuma ação adicional.

## Ler a página

- **Endpoints affected**: computadores com pelo menos um programa vulnerável.
- **Software to update**: programas e versões distintos que precisam de correção.
- **Advisories**: quantos, e quantos não têm correção publicada.
- **Exploited in the wild**: os que devem ser tratados primeiro.

A tabela de avisos é ordenada por urgência: primeiro os explorados, depois a severidade e depois o número de computadores. A tabela de software lista cada
programa e versão, a versão que o corrige e o número de computadores. Os mesmos números aparecem no **Painel**.

## Alertas e e-mail

Um achado **alto, crítico ou explorado** também gera um alerta para aquele computador e aviso, portanto aparece em **Alertas** e é enviado às
rotas de notificação da organização (veja [Alertas e resposta](alerts-response.md)). O alerta se resolve sozinho quando o programa é atualizado ou removido.
Achados médios aparecem na página Vulnerabilidades e no painel sem alerta.

## O site público de avisos

A mesma lista é publicada como um site em que qualquer pessoa pode pesquisar por CVE, pacote ou texto, filtrando por severidade, versão (Debian ou Ubuntu) ou "explorado".
Os parceiros podem direcionar seus clientes a ele. É regenerado a cada seis horas e informa o horário da atualização e as fontes.

## O que ainda não cobre

- Há avisos para pacotes do **Debian 12 e 13** e do **Ubuntu 20.04, 22.04, 24.04 e 25.10** (o tracker do Debian não lista mais o Debian 11). Correções que exigem Ubuntu Pro não são oferecidas, porque uma atualização normal não consegue instalá-las. Distribuições baseadas em RPM e Alpine ainda não estão no feed.
- **Aplicativos do Windows e macOS são inventariados**, mas os avisos para eles ainda não estão no feed. Até lá, esses computadores não mostram achados; isso
  significa "não coberto", não "não vulnerável".
- A severidade vem da classificação da distribuição (Debian ou Canonical), da lista de explorados e da pontuação de predição. Uma pontuação CVSS aparece apenas no texto dos avisos do Ubuntu.
- A verificação relata e não atualiza software. Atualizar é uma decisão do administrador.
