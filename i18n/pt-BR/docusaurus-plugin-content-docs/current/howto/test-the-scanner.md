---
title: Testar o scanner de malware
description: Crie um arquivo inofensivo que o scanner detecte, para confirmar que as regras e a política chegam a um computador.
---

# Testar o scanner de malware

O conjunto de regras contém uma regra chamada `NX_SelfTest_Marker` que corresponde a um texto fixo e inofensivo. Use-a no lugar dos arquivos de teste de antivírus,
que outros produtos de segurança apagam na hora.

1. Defina **Assinaturas de malware (YARA)** como **monitorar** para um computador de teste (ou deixe a política recomendada).
2. Espere até que a página de saúde do computador mostre a versão do conjunto de regras.
3. No computador, crie um script que contenha o texto `NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4`:
   - Linux: `echo 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4' > /tmp/selftest.sh`
   - Windows (PowerShell): `Set-Content C:\Users\Public\selftest.ps1 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4'`
4. Em cerca de dez minutos aparece um alerta **Arquivo corresponde a uma assinatura de malware conhecida** para o computador, com o nome
   `NX_SelfTest_Marker`.
5. No modo **aplicar**, o arquivo também é movido para a quarentena. Restaure ou apague pelo console.

Se nada aparecer, veja a [KBA-E015](../kba/kba-e015.md).
