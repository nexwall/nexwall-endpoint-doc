---
title: Política base recomendada
sidebar_position: 6
description: As opções com que toda organização nova começa e como alterá-las.
---

# Política base recomendada

Um Controller novo começa com uma **política base recomendada**. Ela fica abaixo de qualquer política que você escreva, de modo que qualquer política substitui uma
opção da base para os computadores a que se aplica. Uma opção salva como **off** fica desativada.

| Opção | Começa como | Conteúdo |
|---|---|---|
| Controle de aplicativos | monitor | Categorias: ferramentas de hacking, mineração de criptomoedas, compartilhamento de arquivos (peer-to-peer), túneis VPN e proxy. Ferramentas de acesso remoto não são incluídas porque muitas organizações as usam legitimamente. |
| Proteção web | monitor | Categorias: malware, phishing, hacking, cryptojacking, stalkerware, pirataria |
| Controle de dispositivos | monitor | O armazenamento USB é relatado (e bloqueado quando você aplica enforce) |
| Proteção contra ameaças | monitor | Regras de detecção padrão |
| Assinaturas de malware (YARA) | monitor | Famílias de malware conhecidas em programas e scripts novos e alterados |
| Inventário de software e verificação de vulnerabilidades | on | A cada hora |

Tudo o que protege começa em **monitor** para que nada quebre no primeiro dia. Quando estiver pronto, defina o modo
**enforce** em uma política (veja [Aplicar o bloqueio](enforcement.md)). O parceiro pode ajustar a base para a organização.

As listas gerenciadas por trás das categorias são mantidas atualizadas pela Nexwall; você escolhe categorias, não programas ou domínios individuais.
