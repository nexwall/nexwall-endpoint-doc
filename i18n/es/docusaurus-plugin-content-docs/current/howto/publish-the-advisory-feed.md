---
title: Publicar el feed de vulnerabilidades (operador)
sidebar_position: 10
description: Genere, firme y publique el feed en el canal de actualización.
---

# Publicar el feed de vulnerabilidades (operador)

Para quienes operan la plataforma.

1. Cree una clave de firma una sola vez: `nx-advisory keygen -out keys/` y mantenga `advisory.key` fuera de los equipos; entregue `advisory.pub` a los equipos.
2. Ejecute el servicio: `nx-advisory-feed -serve :8480 -every 6h -out /data -key keys/advisory.key`. Se regenera cada seis horas, sirve el sitio web público y escribe `/data/feed.signed.json`.
3. Publique el feed firmado en el canal de actualización: `nx-controller -operator-db -update-op publish -update-component nx-advisories -update-os any -update-arch any -update-version 0.0.<sequence> -update-file feed.signed.json -update-stage canary`, y luego `promote` a `general`.
4. Los equipos con la clave de actualización y la clave de avisos lo reciben solos y vuelven a analizar de inmediato.

El manifiesto de Kubernetes `nx-advisories.yaml` ejecuta el paso 2 como servicio con el sitio web público detrás de un ingress.
