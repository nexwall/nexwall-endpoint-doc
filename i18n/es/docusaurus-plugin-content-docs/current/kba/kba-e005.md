---
title: "KBA-E005: La página Vulnerabilidades está vacía"
sidebar_position: 5
description: "El análisis de software está desactivado, el feed no ha llegado o la plataforma no está cubierta."
---

# La página Vulnerabilidades está vacía

## Síntoma
**Vulnerabilidades** no muestra hallazgos, o un aviso indica que el análisis está desactivado.

## Comprobaciones
1. El aviso "Software scanning is off": elija **Turn on software scanning**. Espere unos minutos.
2. El equipo tiene la clave de avisos. Linux: `NEXWALL_ADVISORY_KEY` en `/etc/nexwall/agent.conf`. Windows: la propiedad del instalador `NEXWALL_ADVISORY_KEY_FILE`. Sin ella el agente no puede confiar en un feed y no informa nada.
3. El feed ha llegado al equipo: en Linux existe `/var/lib/nexwall-agent/advisories/feed.json`. Si la clave de actualización está configurada, el feed llega solo; si no, copie allí el feed firmado.
4. La plataforma está cubierta. Hay avisos para paquetes de Debian 12 y 13 y Ubuntu 20.04, 22.04, 24.04 y 25.10. Los equipos Windows, macOS, basados en RPM y Alpine se inventarían pero aún no tienen avisos, por lo que no muestran nada. Eso significa "no cubierto", no "no vulnerable".
5. El registro: `journalctl -u nexwall-agent | grep -i advisory` indica si se rechazó un feed (consulte KBA-E006).
