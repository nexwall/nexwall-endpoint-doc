---
title: Conectar o Active Directory
sidebar_position: 9
description: Conecte o Active Directory pelo console ou execute o nx-dirsync dentro da sua rede.
---

# Conectar o Active Directory

Se o Controller alcança o seu controlador de domínio (VPN ou LDAPS publicado), conecte-o no console: veja [Sincronização de diretório](../guide/directory.md).
Caso contrário, execute o conector em um computador dentro da sua rede:

1. Crie uma conta de serviço somente leitura e salve a senha em um arquivo com modo 0600.
2. Salve um token de API de administrador em outro arquivo 0600.
3. Execute o `nx-dirsync` com o endereço LDAP, o DN base, a conta e o endereço do Controller (veja [Sincronização de diretório](../guide/directory.md)). Adicione `-dry-run` na primeira vez.
4. Abra **Diretório**: aparecem os grupos, UOs, usuários e computadores. Use-os em **Aplica-se a**.
