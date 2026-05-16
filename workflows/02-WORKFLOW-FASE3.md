# Workflow documentado del proyecto

## GitHub, documentación y control de cambios

---

## 1. Descripción general

Este documento describe el flujo de trabajo utilizado para organizar, documentar y actualizar el repositorio durante la fase de investigación y práctica con Git y GitHub.

El workflow se basa en el uso de una rama principal llamada `main` y una rama secundaria llamada `docs/actualizacion`, utilizada para trabajar cambios relacionados con documentación. Este flujo permite mantener el proyecto ordenado, controlar los cambios y evitar modificar directamente la rama principal sin una revisión previa.

---

## 2. Objetivo del workflow

El objetivo de este workflow es establecer un proceso claro para trabajar dentro del repositorio.

Este flujo permite:

- Crear y organizar archivos de documentación.
- Registrar cambios mediante commits.
- Trabajar con ramas específicas.
- Conectar el repositorio local con GitHub.
- Subir actualizaciones al repositorio remoto.
- Mantener un historial de cambios claro.
- Integrar cambios a la rama principal de forma ordenada.

---

## 3. Estructura general del repositorio

La estructura utilizada para organizar el proyecto fue la siguiente:

```text
git_prueba2/
├── README.md
├── docs/
│   ├── workflow-documentado.md
│   ├── documentacion-tecnica-detallada.md
│   ├── aprendizajes-relevantes-investigacion.md
│   ├── troubleshooting-branch-commits.md
│   ├── analisis-react.md
│   └── analisis-nodejs.md
├── evidencias/
│   ├── capturas-terminal/
│   └── vscode/
└── src/
    └── ejemplo.txt
```

---

## 4. Ramas utilizadas

Durante el flujo de trabajo se utilizaron ramas para separar los cambios de documentación de la rama principal.

| Rama | Propósito |
|---|---|
| `main` | Rama principal del proyecto. Contiene la versión estable del repositorio. |
| `docs/actualizacion` | Rama utilizada para agregar o modificar documentación. |

---

## 5. Flujo general de trabajo

El workflow seguido fue el siguiente:

```text
Crear o actualizar archivos
        ↓
Verificar estado del repositorio
        ↓
Agregar cambios al área de preparación
        ↓
Crear commit descriptivo
        ↓
Subir cambios a GitHub
        ↓
Integrar cambios a main
```

Este flujo permite mantener un control ordenado de los cambios realizados dentro del proyecto.

---

## 6. Inicialización del repositorio

Primero se creó el repositorio local con Git.

```bash
git init
```

Este comando permitió iniciar el control de versiones dentro de la carpeta del proyecto.

---

## 7. Creación del archivo README

Después se creó un archivo `README.md` para presentar el repositorio.

```bash
echo "# git_prueba2" >> README.md
```

El archivo `README.md` sirve como presentación principal del proyecto y permite explicar el propósito del repositorio.

---

## 8. Agregar archivos al área de preparación

Para preparar los archivos antes del commit se utilizó el siguiente comando:

```bash
git add .
```

Este comando agrega todos los archivos nuevos o modificados al área de preparación.

---

## 9. Creación del primer commit

Después de agregar los archivos, se creó el primer commit.

```bash
git commit -m "chore: crear estructura inicial del proyecto"
```

Este commit registró la primera versión del repositorio.

---

## 10. Cambio de nombre de la rama principal

La rama principal fue renombrada como `main`.

```bash
git branch -M main
```

Esto permite trabajar con una nomenclatura más actual y común en GitHub.

---

## 11. Conexión del repositorio local con GitHub

El repositorio local se conectó con el repositorio remoto mediante `origin`.

```bash
git remote add origin https://github.com/Jothwyyy/git_prueba2.git
```

Este comando permite vincular el proyecto local con el repositorio creado en GitHub.

---

## 12. Publicación del repositorio en GitHub

Después de conectar el repositorio local con el remoto, se subieron los cambios a GitHub.

```bash
git push -u origin main
```

Con este comando, la rama `main` quedó publicada en GitHub.

---

## 13. Trabajo con ramas

Para evitar modificar directamente la rama principal, se creó una rama secundaria para la documentación.

```bash
git checkout -b docs/actualizacion
```

Esta rama se utilizó para agregar archivos relacionados con documentación técnica, aprendizajes relevantes, troubleshooting y análisis de proyectos Open Source.

---

## 14. Actualización de documentación

Dentro de la rama de documentación se agregaron o modificaron archivos como:

```text
workflow-documentado.md
documentacion-tecnica-detallada.md
aprendizajes-relevantes-investigacion.md
troubleshooting-branch-commits.md
analisis-react.md
analisis-nodejs.md
```

Después de crear o modificar archivos, se verificó el estado del repositorio:

```bash
git status
```

Luego se agregaron los cambios:

```bash
git add .
```

Y se creó un commit descriptivo:

```bash
git commit -m "docs: agregar documentacion tecnica"
```

---

## 15. Subir una rama secundaria a GitHub

Cuando se creó la rama `docs/actualizacion`, fue necesario conectarla con el repositorio remoto.

```bash
git push -u origin docs/actualizacion
```

Este comando subió la rama a GitHub y estableció una relación entre la rama local y la rama remota.

Después de ejecutar este comando una vez, los siguientes cambios pueden subirse usando solamente:

```bash
git push
```

---

## 16. Integración de cambios a la rama main

Después de terminar los cambios en la rama secundaria, se regresó a la rama principal:

```bash
git checkout main
```

Luego se integraron los cambios:

```bash
git merge docs/actualizacion
```

Finalmente, se subió la rama principal actualizada:

```bash
git push
```

---

## 17. Convención de commits utilizada

Se utilizaron mensajes de commit descriptivos para identificar claramente el tipo de cambio realizado.

Ejemplos:

```bash
git commit -m "docs: agregar workflow documentado"
git commit -m "docs: agregar troubleshooting"
git commit -m "docs: agregar aprendizajes relevantes"
git commit -m "docs: agregar analisis de proyecto open source"
```

### Tipos de commits utilizados

| Tipo | Uso |
|---|---|
| `docs` | Cambios relacionados con documentación. |
| `chore` | Cambios de organización o configuración general. |
| `fix` | Corrección de errores. |
| `feat` | Agregar una nueva funcionalidad. |

---

## 18. Comandos principales del workflow

Los comandos más importantes utilizados durante este workflow fueron:

```bash
git status
git branch
git checkout -b docs/actualizacion
git add .
git commit -m "docs: mensaje del cambio"
git push -u origin docs/actualizacion
git checkout main
git merge docs/actualizacion
git push
```

---

## 19. Buenas prácticas aplicadas

Durante el workflow se aplicaron las siguientes buenas prácticas:

- Mantener una rama principal estable.
- Crear ramas para cambios específicos.
- Usar nombres descriptivos para las ramas.
- Verificar la rama activa antes de hacer commits.
- Usar mensajes de commit claros.
- Organizar la documentación dentro de la carpeta `docs/`.
- Subir los cambios al repositorio remoto.
- Mantener un historial de cambios ordenado.
- Separar los cambios de documentación de la rama principal.

---

## 20. Problema identificado durante el workflow

Durante el proceso se presentó una dificultad al cambiar de branch antes de realizar commits en la rama correspondiente.

El problema consistió en no verificar la rama activa antes de realizar cambios. Esto podía provocar que un commit quedara registrado en una rama incorrecta.

Para evitarlo, se utilizaron comandos como:

```bash
git branch
git status
```

Estos comandos permitieron confirmar la rama activa y el estado del repositorio antes de continuar.

---

## 21. Solución aplicada

La solución fue establecer como práctica revisar siempre la rama actual antes de modificar archivos o crear commits.

Flujo recomendado:

```bash
git status
git branch
git checkout docs/actualizacion
git add .
git commit -m "docs: actualizar documentacion"
git push
```

---

## 22. Resultado final

Como resultado, el repositorio quedó organizado con documentación técnica, análisis de proyectos Open Source, aprendizajes relevantes y troubleshooting.

El workflow permitió demostrar:

- Uso de Git.
- Uso de GitHub.
- Manejo de ramas.
- Creación de commits.
- Organización de documentación.
- Gestión de cambios.
- Publicación de repositorio remoto.
- Integración de cambios a la rama principal.

---

## 23. Evidencias sugeridas

Para comprobar la aplicación de este workflow, se pueden incluir las siguientes evidencias:

- Captura del repositorio publicado en GitHub.
- Captura de `git remote -v`.
- Captura de `git status`.
- Captura del historial de commits.
- Captura de la rama `docs/actualizacion`.
- Captura de la estructura del proyecto en VS Code.
- Captura de la carpeta `docs/` con los archivos creados.

---

## 24. Conclusión

El workflow utilizado permitió trabajar de manera ordenada durante la fase de documentación e investigación. El uso de ramas facilitó separar los cambios de documentación de la rama principal, mientras que los commits ayudaron a registrar el avance del proyecto.

Además, el proceso permitió reforzar buenas prácticas de Git y GitHub, como verificar la rama activa, escribir commits descriptivos, mantener una estructura organizada y subir los cambios al repositorio remoto.

Este flujo puede aplicarse en futuros proyectos escolares o profesionales para mantener un control claro de los cambios y mejorar la organización del trabajo.
