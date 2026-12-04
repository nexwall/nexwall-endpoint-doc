---
title: "KBA-E014: Um site bloqueado ainda abre"
sidebar_position: 14
description: "O bloqueio web é um filtro DNS; parte do tráfego não o utiliza."
---

# Um site bloqueado ainda abre

## Sintoma
Um domínio ou categoria em modo enforce ainda abre em um navegador.

## Causa
- O navegador usa DNS criptografado (DoH/DoT) ou um proxy, então o filtro DNS do computador não é consultado.
- A página já estava aberta ou o nome está em cache; aguarde o cache expirar ou reinicie o navegador.
- O estado do computador mostra que o filtro não iniciou ou que a consulta de categoria não respondeu (o nome é então permitido de propósito).
- A opção ainda está em **monitor**.

## O que fazer
Verifique o estado na página de saúde do dispositivo, desative o DNS criptografado nos navegadores e mantenha a opção em enforce.
