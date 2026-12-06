# Triaje de alerta Wazuh 5902: persistencia por creación de cuenta (MITRE T1136)

Reporte de triaje de una alerta de persistencia generada en un laboratorio propio: la creación de una cuenta local sospechosa en una máquina virtual monitoreada con Wazuh.

## Contexto

Este laboratorio es la continuación de [wazuh-soc-lab](https://github.com/belldiana/wazuh-soc-lab). Aquí analizo una alerta distinta: la regla **5902** ("New user added to the system", nivel 8), asociada a la técnica **T1136 – Create Account** (táctica *Persistence*) de MITRE ATT&CK.

## Entorno

- **Wazuh manager y dashboard:** equipo anfitrión (Ubuntu).
- **Agente Wazuh (001):** VM `soc-lab-server` en VirtualBox, con red NAT.
- **Acceso a la VM:** por SSH desde el equipo anfitrión.

## Qué se simuló

Yo misma creé la cuenta `soporte` en la VM con `adduser`, a propósito, para generar alertas de persistencia y practicar su análisis. **No es un incidente real.**

Se generaron tres alertas relacionadas:

| Regla | Descripción | Evento |
|-------|-------------|--------|
| 5901 | New group added to the system | Creación del grupo `soporte` |
| 5902 | New user added to the system | Creación del usuario `soporte` |
| 5904 | Information from the user was changed | Modificación de la información de la cuenta |

## Aclaraciones para leer el reporte

- **Horas en UTC.** El dashboard de Wazuh muestra la hora local del navegador (UTC-3), así que una misma alerta aparece 3 horas antes que en el log. El reporte usa siempre UTC.
- **Dirección `10.0.2.2`.** Es la puerta de enlace de la red NAT de VirtualBox, es decir, el propio equipo anfitrión. No es una IP externa.
- **Comprobaciones del 6 de diciembre.** Los comandos `id soporte` y `last soporte` se ejecutaron el 6-dic, dos días después del evento (4-dic).

## Contenido

- [`reporte-triaje.md`](reporte-triaje.md): análisis completo (QUÉ, QUIÉN, PRUEBA, RIESGO y SIGUIENTE PASO).
- [`evidencias/`](evidencias/): capturas de la alerta en Wazuh y del log del sistema.

## Resumen del resultado

- La cuenta `soporte` se creó con shell `/bin/bash` y contraseña.
- A fecha 6-dic, `id soporte` muestra que no pertenece al grupo `sudo`.
- A fecha 6-dic, `last soporte` y `auth.log` no muestran ningún inicio de sesión de la cuenta desde su creación.
- **Riesgo valorado como bajo** en este laboratorio. En un caso real, la investigación debería centrarse en cómo el usuario `a` obtuvo acceso administrativo.

## Referencias

- [MITRE ATT&CK – T1136 Create Account](https://attack.mitre.org/techniques/T1136/)

- Nota sobre el uso de IA

La investigación es mía: ejecuté los comandos en la VM, revisé las alertas en Wazuh, hice las comprobaciones (id soporte, last soporte, revisión de auth.log) y redacté las secciones QUÉ y QUIÉN, además de un primer borrador de RIESGO.

Usé Claude (Anthropic) como apoyo para guiar los comandos paso a paso, revisar mi redacción y corregir imprecisiones, y para dar forma a la versión final de RIESGO y SIGUIENTE PASO a partir de mis análisis y comprobaciones. También lo usé para preparar el formato Markdown del README y del reporte.
