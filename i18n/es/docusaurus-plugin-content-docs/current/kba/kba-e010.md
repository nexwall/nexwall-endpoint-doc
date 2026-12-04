---
title: "KBA-E010: La sincronización de directorio no muestra usuarios ni grupos"
sidebar_position: 10
description: "El conector necesita los permisos, las etiquetas de los equipos y un propietario en cada equipo."
---

# La sincronización de directorio no muestra usuarios ni grupos

## Comprobaciones
1. La línea de informe de `nx-dirsync` indica cuántos equipos se asociaron a un dispositivo. Los equipos se asocian por la **etiqueta del token de inscripción**, que debe coincidir con el nombre del equipo.
2. Grupos: la cuenta de servicio debe poder leer la pertenencia a grupos. En Entra ID la aplicación necesita `Group.Read.All` con consentimiento del administrador.
3. Usuarios: Active Directory usa el atributo `managedBy` de la cuenta del equipo; Entra usa los propietarios registrados y necesita `User.Read.All`. Un equipo sin propietario no tiene usuario.
4. Se rechaza una instantánea vacía o que pierde más del 30 % de los equipos; ejecute una vez con `-dry-run` y lea el informe.
5. Use una sola fuente por organización: cada envío reemplaza la instantánea anterior.
