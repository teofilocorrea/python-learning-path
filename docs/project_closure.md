# Cierre de proyecto: Fase 0 — Hub y fundamentos de GitHub

## Resumen

Se creó el hub `python-learning-path`, el repositorio central de la ruta, y se ejecutó el ciclo completo de trabajo sobre él: ticket en Jira, rama, Pull Request, revisión y merge a `main`. Además se conectó GitHub con Jira para que cada cambio quede enlazado a su ticket.

## Objetivo

Establecer la base de gestión de la ruta: un repositorio público con estructura estándar y un flujo de trabajo trazable de punta a punta, antes de escribir la primera línea de Python.

## Entregables

- Repositorio `python-learning-path` con `README.md`, `.gitignore`, licencia MIT y carpetas `asset/` y `docs/`.
- README con la presentación del proyecto, la tabla de las 7 fases y la forma de trabajo.
- Primer Pull Request fusionado con *squash and merge*.
- Integración GitHub for Atlassian conectada solo al repositorio del proyecto.
- Este documento de cierre.

## Qué se aprendió

- **Rama, commit, PR y merge:** cada ticket tiene su rama, los commits son pasos guardados y el PR es el punto de revisión antes de llegar a `main`.
- **Lectura del diff:** el verde y el rojo muestran qué se agregó y qué se quitó, lo que permite revisar sin leer el archivo completo.
- **Estrategias de fusión:** *squash* deja un historial limpio, de un commit por entregable.
- **Trazabilidad con Jira:** el enlace funciona por la clave del ticket en la rama, los commits y el título del PR.
- **Mínimo privilegio:** la app de Atlassian se instaló solo sobre el repositorio necesario.

## Lección de gestión

La rama y el PR iniciales usaron una clave (`PYL-1`) que no coincidía con la del ticket real (`PMO-1`), y Jira no los enlazó. Se corrigió editando el título del PR. Conclusión: la clave debe nacer en Jira y propagarse a GitHub, no al revés. Por eso desde la Fase 1 las ramas se crean desde el propio ticket.

## Evidencia

- Ticket Jira `PMO-1`, con el panel Development mostrando 1 pull request fusionado.
- Pull Request #1 en `teofilocorrea/python-learning-path`.

## Siguientes pasos

- Fase 1: Fundamentos de Python, con Issues de GitHub y ramas creadas desde Jira.
- Subir el banner del README a `asset/`.

---

## Copy del post de LinkedIn

Antes de escribir código, quise asegurarme de que el trabajo se pudiera gestionar.

Arranqué mi ruta de Python aplicado a datos por donde casi nadie empieza: el control de cambios.

En la Fase 0 monté mi repositorio hub en GitHub, creé mi primer Pull Request, lo revisé línea por línea y lo fusioné a main con squash para dejar un historial limpio. Luego conecté GitHub con Jira para que cada cambio quede enlazado a su ticket.

También me equivoqué: usé una clave de ticket distinta a la real y Jira no vio mi trabajo. Lo corregí y quedó como lección: la clave nace en Jira y viaja a la rama, al commit y al PR.

Lo que esto significa para gestionar proyectos: un tablero solo dice la verdad si el código lleva la clave del ticket; esa regla simple me da visibilidad real sin tener que preguntarle a nadie.

#ProjectManagement #GitHub #Jira

*Notas: sin enlaces en el cuerpo (el enlace al repo va en el primer comentario), máximo 3 hashtags.*

## Textos del proyecto de LinkedIn

- **Nombre del proyecto:** Python Learning Path — Fase 0: Hub y fundamentos de GitHub
- **Descripción:** Repositorio central de una ruta de Python aplicado a datos. Incluye flujo de trabajo con ramas, Pull Requests e integración GitHub-Jira para trazabilidad de punta a punta.
- **Habilidades:** GitHub, Jira, Gestión de proyectos, Control de versiones, Documentación técnica
- **Rol:** Project Manager técnico

## Descripción del arte (banner)

Fondo oscuro sobrio. Una línea horizontal principal que representa la rama `main`, de la que sale una rama corta que regresa y se une, con un nodo morado en el punto de fusión. A la izquierda, el título "Python Learning Path" y el subtítulo "De fundamentos a métricas de gestión". Debajo, la frase "Hub de proyectos de un PM técnico que decide con datos" y tres etiquetas pequeñas: Python · GitHub · Jira. Paleta azul y morado, tipografía limpia y mucho espacio libre.
