# Aprendizajes relevantes — Investigación de Git y Control de Versiones

## Fase 2 — Git y Control de Versiones

---

## 1. Introducción

Durante la investigación sobre Git y control de versiones se comprendió la importancia de esta herramienta en el desarrollo moderno de software. Git no solo permite guardar cambios, sino que ayuda a organizar el trabajo, colaborar con otros desarrolladores y mantener un historial claro del proyecto.

Los aprendizajes obtenidos se relacionan con el uso de repositorios, commits, branches, merges, workflows, buenas prácticas y organización profesional de proyectos.

---

## 2. Aprendizajes sobre Git como estándar en la industria

Uno de los aprendizajes principales fue comprender por qué Git se considera una herramienta estándar en la industria del desarrollo de software.

Git es ampliamente utilizado porque permite que cada desarrollador tenga una copia completa del historial del proyecto en su equipo local. Esto facilita trabajar incluso sin conexión, revisar cambios anteriores y mantener mayor independencia respecto a un servidor central.

También se aprendió que Git destaca por su velocidad, su flexibilidad para trabajar con ramas y su integración con plataformas modernas como GitHub, GitLab y herramientas de CI/CD.

---

## 3. Aprendizajes sobre control de versiones

El control de versiones permite registrar la evolución de un proyecto de forma ordenada. Cada cambio importante puede guardarse mediante un commit, lo que permite consultar el historial y entender cómo ha cambiado el proyecto con el tiempo.

También se comprendió que el control de versiones ayuda a evitar la pérdida de información y facilita identificar quién hizo un cambio, cuándo lo hizo y con qué propósito.

En equipos de desarrollo, esta práctica es fundamental porque permite que varias personas trabajen sobre el mismo proyecto de manera coordinada.

---

## 4. Aprendizajes sobre colaboración en equipos

Durante la investigación se comprendió que Git facilita la colaboración entre desarrolladores mediante repositorios compartidos, ramas, commits y Pull Requests.

Un repositorio remoto funciona como punto central de sincronización entre los integrantes del equipo. Cada desarrollador puede trabajar en su equipo local, subir cambios con `push` y descargar actualizaciones con `pull`.

También se aprendió que los Pull Requests permiten revisar cambios antes de integrarlos a la rama principal, lo cual mejora la calidad del proyecto y reduce errores.

---

## 5. Aprendizajes sobre workflows de Git

Un workflow de Git es una forma organizada de trabajar con ramas, commits, revisiones y fusiones.

Se aprendió que no existe un único workflow correcto para todos los proyectos. La elección depende de factores como:

- Tamaño del equipo.
- Frecuencia de lanzamientos.
- Experiencia técnica.
- Nivel de automatización.
- Procesos de revisión y QA.
- Complejidad del producto.

También se comprendió que workflows como GitFlow, GitHub Flow, GitLab Flow, OneFlow y Trunk-Based Development tienen ventajas y riesgos distintos.

Por ejemplo, GitFlow puede ser útil para proyectos con lanzamientos programados, mientras que GitHub Flow puede ser más adecuado para equipos pequeños o proyectos con despliegues frecuentes.

---

## 6. Aprendizajes sobre commits

Los commits son una parte esencial de Git porque representan puntos específicos en el historial del proyecto.

Se aprendió que un buen commit debe ser:

- Claro.
- Pequeño.
- Coherente.
- Descriptivo.
- Relacionado con un solo cambio o propósito.

También se comprendió la importancia de los Conventional Commits, ya que permiten escribir mensajes más organizados y fáciles de entender.

Ejemplos:

```txt
feat: crear estructura inicial del proyecto
docs: actualizar README
fix: corregir error de validación
chore: configurar repositorio
```

Este tipo de mensajes ayuda a que el historial sea más profesional y facilita la generación de changelogs o documentación técnica.

---

## 7. Aprendizajes sobre branches

Las branches permiten trabajar en cambios separados sin afectar directamente la rama principal del proyecto.

Se aprendió que una rama puede utilizarse para desarrollar una nueva funcionalidad, corregir errores, preparar una versión o modificar documentación.

También se comprendió que usar ramas mejora la organización del trabajo, ya que cada tarea puede desarrollarse de forma aislada antes de integrarse al proyecto principal.

Ejemplos de nombres de ramas:

```txt
feature/login
bugfix/menu-responsive
hotfix/error-produccion
docs/update-readme
release/v1.0
```

---

## 8. Aprendizajes sobre merges

El merge permite integrar los cambios de una rama en otra.

Durante la investigación se aprendió que Git puede aplicar diferentes tipos de fusión, como:

- Fast-forward.
- Fusión a tres bandas.
- Squash merge.
- Merge con conflicto.

También se comprendió que los conflictos aparecen cuando dos cambios afectan la misma parte de un archivo y Git no puede decidir automáticamente cuál conservar.

Esto enseñó la importancia de revisar cuidadosamente los cambios antes de fusionarlos.

---

## 9. Aprendizajes sobre versionado

Git registra snapshots del proyecto mediante commits. Esto significa que cada commit representa una versión del estado del proyecto en un momento específico.

También se aprendió que el versionado semántico ayuda a relacionar los cambios del proyecto con versiones de software:

| Cambio | Tipo de versión | Significado |
|---|---|---|
| `fix` | PATCH | Corrección de errores |
| `feat` | MINOR | Nueva funcionalidad compatible |
| `BREAKING CHANGE` | MAJOR | Cambio que rompe compatibilidad |

Este aprendizaje es importante porque permite entender cómo se organizan las versiones en proyectos profesionales.

---

## 10. Aprendizajes sobre organización de repositorios

La investigación permitió comprender que un repositorio bien organizado facilita la colaboración, el mantenimiento y la escalabilidad del proyecto.

Un repositorio debe tener nombres claros, una estructura comprensible y documentación suficiente para que otros desarrolladores puedan entenderlo.

También se aprendió la diferencia entre monorepo y polyrepo:

| Modelo | Aprendizaje |
|---|---|
| Monorepo | Permite mantener varios proyectos relacionados dentro de un solo repositorio. |
| Polyrepo | Permite separar proyectos o servicios en repositorios independientes. |

Ambos modelos pueden ser útiles, dependiendo del tamaño del proyecto y de la forma de trabajo del equipo.

---

## 11. Relación con la práctica realizada

Los conceptos investigados se relacionan directamente con la práctica realizada en el repositorio `Git_Instalacion`.

En la práctica se aplicaron aprendizajes como:

- Crear un repositorio local.
- Organizar una estructura inicial de proyecto.
- Registrar cambios mediante commits.
- Utilizar mensajes de commit descriptivos.
- Revisar el historial con `git log`.
- Trabajar desde VS Code integrado con WSL.
- Comprender la importancia de la rama principal `main`.

El commit:

```txt
feat: crear estructura inicial del proyecto
```

aplica una buena práctica de Conventional Commits, ya que usa el prefijo `feat` para indicar que se agregó una estructura inicial al proyecto.

---

## 12. Aprendizajes personales

A nivel personal, esta investigación ayudó a comprender que Git no debe verse solo como una herramienta para guardar archivos, sino como un sistema para organizar el trabajo de desarrollo.

También se comprendió que trabajar con Git requiere práctica constante, especialmente para recordar comandos, identificar la rama actual y entender el flujo correcto antes de hacer commits o merges.

Otro aprendizaje importante fue reconocer que la documentación del workflow es tan importante como la práctica técnica, ya que permite explicar qué se hizo, por qué se hizo y cómo se puede repetir el proceso.

---

## 13. Conclusión

La investigación sobre Git y control de versiones permitió comprender la importancia de Git en proyectos reales de desarrollo. Sus principales ventajas son el control del historial, la colaboración en equipo, el uso de ramas, la integración de cambios y la organización profesional del proyecto.

Los aprendizajes más relevantes fueron entender cómo funcionan los commits, branches, merges, workflows y buenas prácticas de organización. Estos conocimientos son fundamentales para trabajar de manera más profesional y preparar proyectos que puedan crecer, mantenerse y colaborar con otros desarrolladores.
