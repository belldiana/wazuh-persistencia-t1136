# Reporte de triaje: alerta Wazuh 5902 (creación de cuenta, MITRE T1136)

> Todas las horas están en UTC. El dashboard de Wazuh muestra la hora local del navegador (UTC-3). Contexto del laboratorio en el [README](README.md).

## QUÉ

El 4 de diciembre de 2026 a las 23:21:05 UTC, el agente de Wazuh (001) instalado en la VM `soc-lab-server` detectó la creación de un nuevo usuario llamado `soporte`, lo que generó una alerta de nivel 8 con `rule.id` 5902 ("New user added to the system").

En el mismo segundo se registró la creación del grupo `soporte` (alerta `5901`, "New group added to the system"). Poco más de un minuto después, a las 23:22:30, se modificó la información de la cuenta (alerta `5904`, "Information from the user was changed").

<!-- REVISAR: confirmar en Wazuh la hora exacta de la alerta 5904 (rule.id: 5904) y ajustar 23:22:30 si hace falta. Este comentario no se ve en GitHub. -->

## QUIÉN

**Quién ejecutó el comando.** El log del sistema registra que el usuario `a` ejecutó con `sudo` el comando `/usr/sbin/adduser soporte` como root, desde la terminal `pts/0`, a las 23:21:05. Esa es la prueba directa. Como dato que lo corrobora, a las 23:18:35 el usuario `a` había iniciado sesión por SSH desde `10.0.2.2` (el equipo anfitrión; ver README). No se afirma que fuera la misma sesión: `sudo` registra `pts/0` y `useradd` registra `from=/dev/pts/1`.

**Cuenta creada** (campos de la alerta 5902):

- `data.dstuser`: `soporte` (nombre de la cuenta creada).
- `data.uid`: `1001` (identificador numérico de la cuenta).
- `data.gid`: `1001` (identificador del grupo; se creó un grupo propio, por eso surgió también la alerta 5901).
- `data.home`: `/home/soporte` (carpeta personal de la cuenta).
- `data.shell`: `/bin/bash` (la cuenta puede iniciar sesión y ejecutar comandos).

El `full_log` de la alerta indica `from=/dev/pts/1`, es decir, que `useradd` se ejecutó desde una sesión interactiva.

## PRUEBA

**Evidencia 1: alerta en Wazuh.** Regla 5902, nivel 8, agente `soc-lab-server` (001), técnica MITRE T1136 (Create Account), táctica Persistence.

![Alerta 5902, parte 1](evidencias/01-alerta-5902-parte1.png)

![Alerta 5902, parte 2](evidencias/02-alerta-5902-parte2.png)

**Evidencia 2: log del sistema** (`/var/log/auth.log.2.gz`, archivo rotado que cubre el 4-dic):

```
2026-12-04T23:21:05.678176+00:00 soc-lab sudo:        a : TTY=pts/0 ; PWD=/home/a ; USER=root ; COMMAND=/usr/sbin/adduser soporte
2026-12-04T23:21:05.794317+00:00 soc-lab groupadd[2427]: group added to /etc/group: name=soporte, GID=1001
2026-12-04T23:21:05.798887+00:00 soc-lab groupadd[2427]: group added to /etc/gshadow: name=soporte
2026-12-04T23:21:05.800487+00:00 soc-lab groupadd[2427]: new group: name=soporte, GID=1001
2026-12-04T23:21:05.824128+00:00 soc-lab useradd[2434]: new user: name=soporte, UID=1001, GID=1001, home=/home/soporte, shell=/bin/bash, from=/dev/pts/1
2026-12-04T23:22:07.745330+00:00 soc-lab passwd[2447]: pam_unix(passwd:chauthtok): password changed for soporte
2026-12-04T23:22:30.445603+00:00 soc-lab chfn[2464]: changed user 'soporte' information
2026-12-04T23:22:38.388260+00:00 soc-lab gpasswd[2474]: members of group users set by root to soporte
```

![Log del sistema](evidencias/03-auth-log-creacion-soporte.png)

**Correlación.** La alerta y el log coinciden en usuario, UID, GID, home, shell y hora, así que el evento queda confirmado por dos fuentes independientes. Wazuh leyó el evento del journal de systemd (`location: journald`), por eso la alerta existe aunque `auth.log` rotara después.

## RIESGO

El 4 de diciembre de 2026 a las 23:21 UTC se creó la cuenta `soporte`, con shell `/bin/bash` y contraseña, por lo que puede iniciar sesión y ejecutar comandos. El nombre es genérico y parece legítimo en un sistema, lo que ayuda a que pase desapercibida.

La secuencia es sospechosa: la cuenta se creó unos 2,5 minutos después del login SSH del usuario `a` (23:18:35), y la contraseña y la modificación de la cuenta siguieron en menos de 2 minutos (23:22:07 a 23:22:38). Además, no hay ningún ticket de cambio asociado.

La regla 5902 está asociada a la técnica T1136 (Create Account), táctica Persistence: una cuenta así puede servir para mantener acceso al sistema aunque cambie la contraseña del usuario original.

A fecha 6 de diciembre, `id soporte` muestra que la cuenta no pertenece al grupo `sudo`, y `last soporte` junto con la revisión de `auth.log` no muestran ningún inicio de sesión desde su creación. Como el evento es una simulación hecha por mí en mi propio equipo, valoro el riesgo como **bajo** en este laboratorio.

En un caso real, el problema de fondo sería cómo el usuario `a` obtuvo acceso administrativo para ejecutar `adduser` con `sudo`, y ese sería el foco de la investigación.

## SIGUIENTE PASO

**En un caso real:**

1. Validar con el responsable del sistema si la cuenta `soporte` es legítima (ticket de cambio).
2. Revisar cómo se autenticó el usuario `a` (origen del login SSH, método de acceso y si hubo intentos fallidos previos).
3. Bloquear la cuenta `soporte` mientras se investiga y vigilar cualquier inicio de sesión suyo.
4. Si no hay justificación, eliminar la cuenta y revisar otros cambios hechos con `sudo` en el mismo periodo.

**En este laboratorio:** eliminar la cuenta `soporte` de la VM y comprobar que ya no existe.

<!-- REVISAR: cuando borres la cuenta, añadir aquí la fecha y la comprobación (por ejemplo, el resultado de `id soporte`). Este comentario no se ve en GitHub. -->

## Referencias

- [MITRE ATT&CK – T1136 Create Account](https://attack.mitre.org/techniques/T1136/)
