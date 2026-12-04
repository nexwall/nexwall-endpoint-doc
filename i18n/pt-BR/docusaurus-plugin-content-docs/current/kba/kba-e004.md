---
title: "KBA-E004: Uma regra de categoria web não bloqueia nada em um computador Linux"
sidebar_position: 4
description: "O bloqueio por categorias no Linux exige a política em modo enforce e um Controller acessível."
---

# Uma regra de categoria web não bloqueia nada em um computador Linux

## Sintoma
Uma política com categorias web não mostra achados e não bloqueia nada em um computador Linux.

## Causa
Verifique o estado de proteção do computador no console (saúde do dispositivo):

- O modo é **monitor**. Monitor apenas relata; mude **Proteção web** para **enforce** para bloquear (veja [Aplicar o bloqueio](../guide/enforcement.md)).
- O estado diz que o serviço de categorias não pôde ser alcançado. As categorias são consultadas no Controller quando um nome é solicitado. Se a consulta não responde em cerca de 1,5 segundo, o nome é permitido (fail open) e o estado informa isso. Verifique o caminho de rede até o Controller.
- O estado diz que o filtro DNS local não conseguiu iniciar, por exemplo porque outro programa já usa a porta. O texto do estado indica o motivo.
- O navegador usa DNS criptografado (DoH/DoT), que o filtro não enxerga. Desative-o no navegador ou bloqueie-o com um firewall.

## O que fazer
Corrija a causa mostrada no estado. As versões candidatas anteriores não tinham fonte DNS no Linux; o filtro DNS local a substitui.
