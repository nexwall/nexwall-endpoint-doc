---
title: "KBA-E003: O Windows SmartScreen avisa sobre o instalador"
sidebar_position: 3
description: "Os instaladores da versão candidata ainda não são assinados."
---

# O Windows SmartScreen avisa sobre o instalador

## Sintoma
Ao executar `nexwall-endpoint-<version>-x64.msi` aparece "O Windows protegeu o computador" ou "Editor desconhecido".

## Causa
Os binários do Windows da versão candidata não são assinados com um certificado de assinatura de código. É uma limitação conhecida e a solução está prevista antes da disponibilidade geral.

## O que fazer
Em laboratório, escolha **Mais informações** e **Executar assim mesmo**, ou instale em modo silencioso com `msiexec /i ... /qn` em um PowerShell de administrador. Não instale a versão candidata em computadores de produção. Confira o SHA-256 do instalador com o valor publicado junto à versão antes de executá-lo.
