---
title: Conectar Active Directory
sidebar_position: 9
description: Conecte Active Directory desde la consola o ejecute nx-dirsync dentro de su red.
---

# Conectar Active Directory

Si el Controller puede llegar a su controlador de dominio (VPN o LDAPS publicado), conéctelo en la consola: vea [Sincronización de directorio](../guide/directory.md).
En caso contrario, ejecute el conector en un equipo dentro de su red:

1. Cree una cuenta de servicio de solo lectura y guarde su contraseña en un archivo con modo 0600.
2. Guarde un token de API de administrador en otro archivo 0600.
3. Ejecute `nx-dirsync` con su dirección LDAP, el DN base, la cuenta y la dirección del Controller (vea [Sincronización de directorio](../guide/directory.md)). Añada `-dry-run` la primera vez.
4. Abra **Directorio**: aparecen los grupos, UO, usuarios y equipos. Úselos en **Se aplica a**.
