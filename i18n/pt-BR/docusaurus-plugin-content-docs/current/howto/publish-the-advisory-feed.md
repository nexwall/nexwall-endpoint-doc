---
title: Publicar o feed de vulnerabilidades (operador)
sidebar_position: 10
description: Gere, assine e publique o feed no canal de atualização.
---

# Publicar o feed de vulnerabilidades (operador)

Para quem opera a plataforma.

1. Crie uma chave de assinatura uma única vez: `nx-advisory keygen -out keys/` e mantenha `advisory.key` fora dos computadores; entregue `advisory.pub` aos computadores.
2. Execute o serviço: `nx-advisory-feed -serve :8480 -every 6h -out /data -key keys/advisory.key`. Ele refaz o feed a cada seis horas, serve o site público e grava `/data/feed.signed.json`.
3. Publique o feed assinado no canal de atualização: `nx-controller -operator-db -update-op publish -update-component nx-advisories -update-os any -update-arch any -update-version 0.0.<sequence> -update-file feed.signed.json -update-stage canary`, e depois `promote` para `general`.
4. Os computadores com a chave de atualização e a chave de avisos o recebem sozinhos e varrem de novo na hora.

O manifesto Kubernetes `nx-advisories.yaml` executa o passo 2 como serviço, com o site público atrás de um ingress.
