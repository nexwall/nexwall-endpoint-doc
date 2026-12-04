---
title: "KBA-E010: A sincronização de diretório não mostra usuários nem grupos"
sidebar_position: 10
description: "O conector precisa das permissões, dos rótulos dos computadores e de um proprietário em cada computador."
---

# A sincronização de diretório não mostra usuários nem grupos

## Verificações
1. A linha de relatório do `nx-dirsync` informa quantos computadores foram associados a um dispositivo. Os computadores são associados pelo **rótulo do token de inscrição**, que deve ser igual ao nome do computador.
2. Grupos: a conta de serviço precisa ler a participação em grupos. No Entra ID o aplicativo precisa de `Group.Read.All` com consentimento do administrador.
3. Usuários: o Active Directory usa o atributo `managedBy` da conta do computador; o Entra usa os proprietários registrados e precisa de `User.Read.All`. Um computador sem proprietário não tem usuário.
4. Um snapshot vazio ou que perde mais de 30% dos computadores é recusado; execute uma vez com `-dry-run` e leia o relatório.
5. Use uma única fonte por organização: cada envio substitui o snapshot anterior.
