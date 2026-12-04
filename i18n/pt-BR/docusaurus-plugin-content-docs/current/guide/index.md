---
title: Guia do administrador
sidebar_position: 1
description: Como implantar o Nexwall Endpoint, inscrever computadores, protegê-los com políticas e responder ao que ele encontra. Escrito a partir da versão candidata em execução no laboratório.
---

# Guia do administrador

O Nexwall Endpoint protege os computadores de uma organização (Linux e Windows) e relata o que vê a um **Controller**
que a organização, ou seu parceiro, opera. Você trabalha no **console** do Controller, em um navegador.

Este guia segue a ordem de um primeiro dia:

1. [Instalar o Controller e os agentes](install.md) e ver o primeiro computador aparecer.
2. [Tour pelo console](console-tour.md): para que serve cada página.
3. [Políticas](policies.md): a política base, as políticas nomeadas, a quem se aplicam e as sete opções de proteção.
4. [Software vulnerável](vulnerabilities.md): quais programas instalados têm vulnerabilidades conhecidas e o que atualizar.
5. [Sincronização de diretório](directory.md): use grupos e usuários do Active Directory, LDAP ou Microsoft Entra ID nas políticas.
6. [Aplicar o bloqueio](enforcement.md) e a [política base recomendada](recommended-policy.md): transforme o monitoramento em bloqueio com segurança.
7. [Alertas e resposta](alerts-response.md): notificações por e-mail e webhook, isolar um computador, aprovações.
8. [Resposta automática e o Response Desk](automatic-response.md): isolar sozinho dentro de limites, primeiro em simulação.
9. [Limites desta versão](limits.md): o que não está na versão candidata, para que você teste o que existe.

Respostas curtas a problemas específicos estão na **Base de conhecimento**, e os procedimentos passo a passo nos **Guias práticos** (menu superior).

:::note Versão candidata
Esta é uma versão candidata para testes de laboratório e de parceiros, não para computadores de produção. Os instaladores e binários do Windows ainda
não são assinados e algumas opções de proteção apenas relatam (veja [Limites](limits.md)). Cada afirmação deste guia descreve
o que a candidata faz hoje.
:::

![O painel](@site/docs/guide/img/en-dashboard.png)
