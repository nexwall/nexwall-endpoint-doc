---
title: Guía del administrador
sidebar_position: 1
description: Cómo desplegar Nexwall Endpoint, inscribir equipos, protegerlos con políticas y responder a lo que detecta. Escrita a partir de la versión candidata que funciona en el laboratorio.
---

# Guía del administrador

Nexwall Endpoint protege los equipos de una organización (Linux y Windows) e informa lo que ve a un **Controller**
que la organización, o su socio, opera. Usted trabaja en la **consola** del Controller, en un navegador.

Esta guía sigue el orden de un primer día:

1. [Instalar el Controller y los agentes](install.md) y ver aparecer el primer equipo.
2. [Recorrido por la consola](console-tour.md): para qué sirve cada página.
3. [Políticas](policies.md): la política base, las políticas con nombre, a quién se aplican y las siete opciones de protección.
4. [Software vulnerable](vulnerabilities.md): qué programas instalados tienen vulnerabilidades conocidas y qué actualizar.
5. [Sincronización de directorio](directory.md): use grupos y usuarios de Active Directory, LDAP o Microsoft Entra ID en las políticas.
6. [Aplicar bloqueo](enforcement.md) y la [política base recomendada](recommended-policy.md): convierta el monitoreo en bloqueo de forma segura.
7. [Alertas y respuesta](alerts-response.md): notificaciones por correo y webhook, aislar un equipo, aprobaciones.
8. [Respuesta automática y Response Desk](automatic-response.md): aislar por sí solo dentro de límites, primero en simulación.
9. [Límites de esta versión](limits.md): qué no está en la versión candidata, para que pruebe lo que existe.

Las respuestas breves a problemas concretos están en la **Base de conocimiento**, y los procedimientos paso a paso en las **Guías prácticas** (menú superior).

:::note Versión candidata
Esta es una versión candidata para pruebas de laboratorio y de socios, no para equipos de producción. Los instaladores y binarios de Windows aún
no están firmados y algunas opciones de protección solo informan (consulte [Límites](limits.md)). Cada afirmación de esta guía describe
lo que la candidata hace hoy.
:::

![El panel](@site/docs/guide/img/en-dashboard.png)
