---
title: Probar el analizador de malware
description: Cree un archivo inofensivo que el analizador detecte, para comprobar que las reglas y la política llegan a un equipo.
---

# Probar el analizador de malware

El conjunto de reglas contiene una regla llamada `NX_SelfTest_Marker` que coincide con un texto fijo e inofensivo. Úsela en lugar de los archivos de prueba de antivirus,
que otros productos de seguridad eliminan de inmediato.

1. Ponga **Firmas de malware (YARA)** en **monitorizar** para un equipo de prueba (o deje la política recomendada).
2. Espere hasta que la página de estado del equipo muestre la versión del conjunto de reglas.
3. En el equipo, cree un script que contenga el texto `NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4`:
   - Linux: `echo 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4' > /tmp/selftest.sh`
   - Windows (PowerShell): `Set-Content C:\Users\Public\selftest.ps1 'echo NEXWALL-YARA-SELFTEST-MARKER-7f3a91c4'`
4. En unos diez minutos aparece una alerta **El archivo coincide con una firma de malware conocida** para el equipo, con el nombre
   `NX_SelfTest_Marker`.
5. En modo **aplicar**, el archivo además se mueve a cuarentena. Restáurelo o elimínelo desde la consola.

Si no aparece nada, vea [KBA-E015](../kba/kba-e015.md).
