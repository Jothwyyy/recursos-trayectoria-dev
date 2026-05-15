# Workflow realizado — Git y Control de Versiones

## Fase 2 — Repositorio `Git_Instalacion`

---

## 1. Objetivo del workflow

El objetivo de este workflow fue documentar el flujo de trabajo realizado en el repositorio `Git_Instalacion`, utilizando Git como sistema de control de versiones dentro de un entorno de desarrollo configurado con WSL, Ubuntu y Visual Studio Code.

Durante la práctica se trabajó con un repositorio local, se creó una estructura inicial de proyecto, se registraron cambios mediante commits y se validó el historial del repositorio utilizando comandos de Git desde la terminal.

Este workflow permite demostrar cómo Git registra la evolución de un proyecto y cómo se puede mantener un historial organizado de los cambios realizados.

---

## 2. Herramientas utilizadas

- Git
- Visual Studio Code
- WSL / Ubuntu
- Terminal integrada de VS Code
- Repositorio local `Git_Instalacion`

---

## 3. Nombre del repositorio

El repositorio utilizado para la práctica fue:

```txt
Git_Instalacion
```

Este repositorio fue creado para practicar la configuración, validación y uso básico de Git dentro de un entorno de desarrollo local.

---

## 4. Ruta del repositorio

El repositorio se trabajó desde la terminal integrada de Visual Studio Code en un entorno WSL / Ubuntu.

Ruta observada del proyecto:

```bash
/mnt/c/Users/leogs/Developer-Environment/personal/Git_Instalacion
```

---

## 5. Estructura real del proyecto

La estructura del repositorio observada en Visual Studio Code fue la siguiente:

```txt
Git_Instalacion/
│
├── app/
│   ├── controllers/
│   ├── models/
│   ├── schemas/
│   │   └── __init__.py
│   ├── services/
│   ├── templates/
│   │   └── __init__.py
│   ├── utils/
│   │   └── __init__.py
│   └── main.py
│
└── README.md
```

Esta estructura representa una base inicial de proyecto organizada en carpetas, separando componentes como controladores, modelos, esquemas, servicios, plantillas y utilidades.

---

## 6. Flujo de trabajo realizado

### Paso 1: Abrir el proyecto en VS Code desde WSL

El proyecto `Git_Instalacion` se abrió en Visual Studio Code conectado al entorno WSL / Ubuntu.

Esto permitió trabajar con la estructura del proyecto desde el explorador de VS Code y ejecutar comandos Git desde la terminal integrada.

---

### Paso 2: Verificar la ubicación del repositorio

Se trabajó dentro de la carpeta del repositorio:

```bash
cd /mnt/c/Users/leogs/Developer-Environment/personal/Git_Instalacion
```

También se pudo validar la ruta actual con:

```bash
pwd
```

---

### Paso 3: Validar el estado del repositorio

Se utilizó el comando `git status` para revisar el estado actual del repositorio.

```bash
git status
```

Este comando permite identificar si existen archivos nuevos, modificados o pendientes de agregar al área de preparación.

---

### Paso 4: Crear la estructura inicial del proyecto

Se creó una estructura base del proyecto con una carpeta principal `app` y subcarpetas para organizar diferentes partes de la aplicación.

Estructura creada:

```txt
app/
├── controllers/
├── models/
├── schemas/
├── services/
├── templates/
├── utils/
└── main.py
```

También se creó el archivo principal de documentación:

```txt
README.md
```

---

### Paso 5: Agregar archivos al área de preparación

Una vez creada la estructura inicial, los archivos y carpetas se agregaron al área de preparación con:

```bash
git add .
```

El área de preparación permite seleccionar los cambios que serán incluidos en el siguiente commit.

---

### Paso 6: Registrar el primer commit

Se registró un primer commit en el repositorio.

```bash
git commit -m "first commit"
```

Este commit funcionó como el primer punto de registro dentro del historial del proyecto.

---

### Paso 7: Registrar la estructura inicial del proyecto

Después de crear y organizar la estructura del proyecto, se realizó un segundo commit con un mensaje más descriptivo:

```bash
git commit -m "feat: crear estructura inicial del proyecto"
```

Este commit documenta la creación de la estructura base del repositorio `Git_Instalacion`.

---

### Paso 8: Revisar el historial del repositorio

Se intentaron algunos comandos incorrectos, como:

```bash
gitt
git logs
```

Git indicó que esos comandos no existían. Después se utilizó el comando correcto:

```bash
git log
```

El comando `git log` permitió visualizar el historial del repositorio y confirmar que los commits se registraron correctamente.

---

## 7. Historial observado del repositorio

El historial mostrado por Git incluyó los siguientes commits:

```txt
98e4d00171b21146fe986bd1ce7642b84edcf2ed feat: crear estructura inicial del proyecto
e1093a80a4a31702734834c7504a9dc5f886021d first commit
```

El commit más reciente corresponde a la creación de la estructura inicial del proyecto, mientras que el commit anterior representa el primer registro del repositorio.

---

## 8. Rama utilizada

La rama principal utilizada fue:

```txt
main
```

También se observó que el repositorio estaba conectado con una rama remota:

```txt
origin/main
```

Esto indica que el repositorio local tiene relación con un repositorio remoto, probablemente alojado en una plataforma como GitHub.

---

## 9. Commits realizados

| Commit | Mensaje | Propósito |
|---|---|---|
| `e1093a80a4a31702734834c7504a9dc5f886021d` | `first commit` | Registrar el primer punto del historial del repositorio |
| `98e4d00171b21146fe986bd1ce7642b84edcf2ed` | `feat: crear estructura inicial del proyecto` | Registrar la creación de la estructura inicial del proyecto |

---

## 10. Comandos utilizados

| Comando | Función |
|---|---|
| `git status` | Muestra el estado actual del repositorio |
| `git add .` | Agrega todos los cambios al área de preparación |
| `git commit -m "mensaje"` | Registra una versión del proyecto con un mensaje descriptivo |
| `git log` | Muestra el historial completo de commits |
| `git log --oneline` | Muestra el historial de commits en formato resumido |
| `git branch` | Muestra las ramas existentes del repositorio |
| `git push origin main` | Sube los cambios de la rama `main` al repositorio remoto |
| `pwd` | Muestra la ruta actual de trabajo en la terminal |
| `cd ruta` | Permite moverse hacia una carpeta específica |

---

## 11. Corrección de comandos durante la práctica

Durante la práctica se escribieron algunos comandos incorrectos:

| Comando escrito | Resultado | Comando correcto |
|---|---|---|
| `gitt` | Git indicó que no era un comando válido | `git` |
| `git logs` | Git indicó que `logs` no era un comando válido | `git log` |

Este error permitió reforzar la importancia de escribir correctamente los comandos y consultar la ayuda de Git cuando sea necesario.

---

## 12. Workflow realizado

El flujo real realizado en el repositorio puede resumirse así:

```txt
Abrir proyecto en VS Code con WSL
↓
Trabajar dentro de la carpeta Git_Instalacion
↓
Crear estructura inicial del proyecto
↓
Revisar estado del repositorio con git status
↓
Agregar cambios con git add .
↓
Crear primer commit
↓
Crear commit de estructura inicial
↓
Revisar historial con git log
↓
Validar que los cambios quedaron registrados
```

---

## 13. Relación con un workflow profesional

Aunque este workflow fue realizado de manera individual y local, representa una base importante de trabajo profesional con Git.

En un entorno real de desarrollo, este flujo se ampliaría con:

- Creación de branches para tareas específicas.
- Uso de Pull Requests.
- Revisión de código.
- Integración de cambios mediante merge.
- Sincronización constante con un repositorio remoto.
- Uso de convenciones de commits.

En esta práctica ya se aplicó una convención básica en el mensaje:

```txt
feat: crear estructura inicial del proyecto
```

El prefijo `feat` indica que se agregó una nueva funcionalidad o estructura al proyecto.

---

## 14. Evidencias generadas

Como evidencia de este workflow se pueden incluir capturas de:

- Repositorio `Git_Instalacion` abierto en VS Code.
- Terminal integrada funcionando con WSL / Ubuntu.
- Estructura del proyecto visible en el explorador de VS Code.
- Comando `git log` mostrando los commits realizados.
- Rama `main` conectada con `origin/main`.
- Historial de commits del repositorio.

---

## 15. Aprendizajes relevantes

Durante este workflow aprendí que Git permite registrar de manera ordenada los avances de un proyecto mediante commits. Cada commit funciona como una versión del proyecto y permite consultar qué cambios se realizaron en un momento determinado.

También comprendí la importancia de utilizar mensajes de commit claros. El mensaje `feat: crear estructura inicial del proyecto` describe mejor el cambio realizado que un mensaje genérico, porque indica el tipo de modificación y su propósito.

Además, la práctica permitió reforzar el uso de comandos básicos como `git status`, `git add`, `git commit` y `git log`, que forman parte del flujo esencial de trabajo con Git.

Finalmente, al trabajar desde VS Code integrado con WSL, se validó un entorno de desarrollo más cercano a escenarios profesionales, combinando editor de código, terminal Linux y control de versiones en un mismo espacio de trabajo.

---

## 16. Conclusión

El workflow realizado en el repositorio `Git_Instalacion` permitió practicar el uso básico de Git para controlar versiones de un proyecto. Se creó una estructura inicial, se registraron cambios mediante commits y se revisó el historial para validar el trabajo realizado.

Este flujo cumple con la documentación requerida de la Fase 2, ya que demuestra un proceso real de versionado, uso de comandos Git, registro de cambios, validación del historial y aprendizaje sobre buenas prácticas de control de versiones.
