---
title: "KBA-E003: Windows SmartScreen advierte sobre el instalador"
sidebar_position: 3
description: "Los instaladores de la versión candidata aún no están firmados."
---

# Windows SmartScreen advierte sobre el instalador

## Síntoma
Al ejecutar `nexwall-endpoint-<version>-x64.msi` aparece "Windows protegió su PC" o "Editor desconocido".

## Causa
Los binarios de Windows de la versión candidata no están firmados con un certificado de firma de código. Es un límite conocido y está previsto resolverlo antes de la disponibilidad general.

## Qué hacer
En un laboratorio, elija **Más información** y **Ejecutar de todas formas**, o instale en silencio con `msiexec /i ... /qn` desde un PowerShell de administrador. No instale la versión candidata en equipos de producción. Verifique el SHA-256 del instalador con el valor publicado junto a la versión antes de ejecutarlo.
