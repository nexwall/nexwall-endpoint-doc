---
title: Sincronización de directorio
sidebar_position: 6
description: Use equipos, grupos, unidades organizativas y usuarios de Active Directory, LDAP o Microsoft Entra ID como destinos de políticas.
---

# Sincronización de directorio

Los equipos, grupos de seguridad, unidades organizativas y, cuando el directorio los conoce, **los usuarios de cada equipo** proceden de Active Directory,
LDAP o Microsoft Entra ID. Las políticas pueden entonces dirigirse a un grupo, una UO, un usuario o un grupo de usuarios, elegidos de listas en la consola.

El Controller puede leer el directorio por sí mismo. Cuando no puede alcanzar su directorio, el conector `nx-dirsync` envía los mismos datos desde un servidor dentro de
su red. Use uno de los dos por organización: cada sincronización reemplaza la anterior.

![Directorio](@site/docs/guide/img/en-directory.png)

## Antes de empezar

1. Emita el token de inscripción de cada equipo con el **nombre del equipo como etiqueta** (`PC-0042`). Así se asocia un equipo del directorio con un dispositivo.
2. Para Active Directory o LDAP, cree una cuenta de servicio de solo lectura (sin derechos de escritura ni grupos de administradores).
3. Para Entra ID, registre una aplicación con los permisos de aplicación `Device.Read.All`, `Group.Read.All` y `User.Read.All` (consentimiento del administrador) y cree un secreto de cliente.

## Conectar desde la consola

1. Abra **Directorio** y seleccione **Conectar un directorio**.
2. Elija el tipo e introduzca la dirección del servidor, la base de búsqueda, la cuenta y la contraseña, o el ID de inquilino, el ID de aplicación y el secreto de cliente.
3. Seleccione **Probar conexión**. La prueba informa de lo que encontró y no guarda nada.
4. Seleccione **Guardar y sincronizar**. El Controller repite entonces la sincronización en el intervalo elegido (de 5 minutos a 24 horas).

El Controller debe poder alcanzar el directorio. Entra ID se alcanza por internet; un servidor local necesita una VPN o un puerto LDAPS publicado.
Las conexiones sin cifrado se rechazan. La contraseña o el secreto guardado se almacena cifrado y no vuelve a mostrarse.

Si una sincronización eliminara más del 30 % de los dispositivos, no se cambia nada y la página le pide revisar el directorio. Si el directorio rechaza las
credenciales, las sincronizaciones programadas se detienen hasta que las corrija.

## Conector para redes privadas (nx-dirsync)

### Preparar

1. Cree una cuenta de servicio de solo lectura en el dominio (sin derechos de escritura ni grupos de administradores).
2. Ponga su contraseña en un archivo (modo 0600) y un token de API de administrador en otro.
3. Emita el token de inscripción de cada equipo con el **nombre del equipo como etiqueta** (`PC-0042`).

### Ejecutar (Active Directory o LDAP)

```
nx-dirsync -ldap-url ldaps://dc1.corp.example:636 -ldap-base DC=corp,DC=example \
  -ldap-bind-dn svc-nexwall@corp.example -ldap-password-file /etc/nexwall/ldap.pw -ldap-ca /etc/nexwall/dc-ca.pem \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

`-once` ejecuta una sincronización (para cron) y `-dry-run` muestra lo que se enviaría. Se rechaza una instantánea vacía o que pierde más del 30 % de los equipos.

### Microsoft Entra ID

Registre una aplicación con los permisos de aplicación `Device.Read.All`, `Group.Read.All` y `User.Read.All` (consentimiento del administrador) y cree un secreto de cliente.

```
nx-dirsync -source entra -entra-tenant <tenant-id-or-domain> -entra-client-id <app-id> -entra-secret-file /etc/nexwall/entra.secret \
  -api-url https://controller.example:8443 -api-token-file /etc/nexwall/api.tok -interval 15m
```

## Usuarios

El usuario de un equipo se lee del directorio: el atributo `managedBy` en Active Directory, los propietarios registrados en Entra ID. Un equipo sin propietario
no tiene usuario, y una política dirigida a un usuario nunca se le aplica.

:::note Probado con
El conector está cubierto por pruebas automatizadas. Aún no se ha probado contra un Active Directory o un inquilino de Entra de producción; informe las diferencias que encuentre.
:::
