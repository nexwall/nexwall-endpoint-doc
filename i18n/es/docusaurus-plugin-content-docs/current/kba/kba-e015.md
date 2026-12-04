---
title: "KBA-E015: El análisis de malware no genera alertas en un equipo"
sidebar_position: 15
description: "Qué comprobar cuando el analizador no informa del archivo de autoprueba."
---

# El análisis de malware no genera alertas en un equipo

## Síntoma
El archivo de autoprueba (consulte [Probar el analizador de malware](../howto/test-the-scanner.md)) se crea y no aparece ninguna alerta tras diez minutos.

## Causa
- La opción está en **off**, o la política no ha llegado al equipo (compruebe el último contacto y la revisión de la política).
- Aún no ha llegado ningún conjunto de reglas: el estado indica que espera el conjunto de reglas YARA. El equipo debe alcanzar el Controller y tener configurada la clave de actualización.
- Faltan los programas YARA en el equipo ("the YARA programs are not installed"). Reinstale el paquete actual del agente.
- El archivo está en una carpeta que no se analiza o está excluida, o supera el límite de tamaño.
- El mismo contenido de archivo ya se informó en las últimas 24 horas (una alerta por archivo y regla al día).
- Linux: un servicio de agente antiguo se ejecutaba con un `/tmp` privado y no podía ver los archivos allí. Actualice al paquete actual.

## Qué hacer
Abra la página de salud del equipo y lea el estado de **Malware signatures (YARA)**: indica cuál de los casos anteriores aplica. Repita la prueba con un archivo en una carpeta de usuario como `/root` o `C:\Users\Public`. Si el estado es correcto y la alerta sigue sin aparecer, recopile el paquete de diagnóstico ([KBA-E011](./kba-e011.md)) y contacte con soporte.
