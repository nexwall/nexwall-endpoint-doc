---
title: Testar a resposta automática em simulação
sidebar_position: 8
description: Veja o que a resposta automática isolaria antes de ela alterar qualquer coisa.
---

# Testar a resposta automática em simulação

1. Abra **Resposta** e encontre **Resposta automática**.
2. Defina **Modo** como **Teste a seco (só registrar)**. Mantenha **Severidade mínima (4 a 6)** em 4 ou mais e **Detecções diferentes necessárias** em 2 ou mais.
3. Escolha **Salvar**. Nada muda em nenhum computador.
4. Depois de alguns dias leia a lista de decisões: as linhas **Teria isolado**, **Retido por um limite** e **Excluído** mostram o que o modo Aplicar faria e por quê.
5. Adicione em **Nunca isolar estes computadores (ids de dispositivo)** os computadores que jamais devem ser isolados (servidores, por exemplo).
6. Quando as decisões estiverem certas, defina **Modo** como **Aplicar**. Cada isolamento termina sozinho depois de **Isolar por (minutos)** e você pode liberar um computador antes em **Resposta**.
