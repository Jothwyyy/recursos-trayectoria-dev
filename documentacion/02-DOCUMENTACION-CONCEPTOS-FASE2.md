# Documentación técnica: Branches, Merges y Versionado en Git

## 1. Introducción

El control de versiones en Git se basa en el registro ordenado de los cambios realizados dentro de un proyecto. Para lograrlo, Git utiliza principalmente tres elementos fundamentales: **branches**, **merges** y **versionado**.

Estos conceptos permiten trabajar de forma organizada, colaborar con otros desarrolladores, mantener una línea principal estable y conservar un historial claro de la evolución del proyecto.

En términos generales:

| Concepto | Función principal |
|---|---|
| **Branches** | Permiten trabajar en líneas de desarrollo separadas. |
| **Merges** | Integran los cambios de una rama en otra. |
| **Versionado** | Registra la evolución del proyecto mediante commits y versiones. |

---

## 2. Branches o ramas en Git

## 2.1 ¿Qué es una branch?

En Git, una **branch** o rama es un apuntador móvil que señala a un commit específico dentro del historial del proyecto.

A diferencia de otros sistemas de control de versiones, crear una rama en Git no implica copiar todos los archivos del proyecto. En realidad, Git solo crea una referencia ligera hacia un commit, por lo que el proceso es muy rápido y eficiente.

Las ramas permiten desarrollar nuevas funcionalidades, corregir errores o experimentar con cambios sin afectar directamente la rama principal del proyecto, que normalmente se llama `main` o `master`.

---

## 2.2 Importancia de las ramas

Las ramas son importantes porque permiten separar el trabajo en diferentes líneas de desarrollo. Esto ayuda a mantener el proyecto organizado y reduce el riesgo de afectar el código estable.

Por ejemplo, si se necesita agregar una nueva funcionalidad, se puede crear una rama específica para trabajar en ella. Una vez que la funcionalidad está terminada y revisada, se puede fusionar con la rama principal.

### Ventajas de usar ramas

- Permiten trabajar en nuevas funcionalidades sin modificar directamente la rama principal.
- Facilitan la colaboración entre varios desarrolladores.
- Ayudan a organizar el trabajo por tareas, errores o versiones.
- Permiten probar cambios sin comprometer la estabilidad del proyecto.
- Facilitan la revisión de código antes de integrar cambios.

---

## 2.3 El apuntador HEAD

En Git existe un apuntador especial llamado **HEAD**. Este indica en qué rama o commit se encuentra actualmente el usuario.

Cuando se trabaja normalmente en una rama, `HEAD` apunta a la rama activa. Por ejemplo, si el usuario está trabajando en la rama `main`, entonces `HEAD` apunta a `main`.

Cuando se cambia de rama, Git mueve `HEAD` hacia la nueva rama seleccionada.

### Ejemplo

```bash
git checkout feature/login
```

En este caso, `HEAD` pasa a apuntar a la rama `feature/login`.

Actualmente también se recomienda usar:

```bash
git switch feature/login
```

El comando `git switch` está orientado específicamente al cambio de ramas, mientras que `git checkout` puede utilizarse para varias operaciones adicionales.

---

## 2.4 Creación y cambio de ramas

Para crear una rama nueva se utiliza el comando:

```bash
git branch nombre-rama
```

Ejemplo:

```bash
git branch feature/login
```

Este comando crea la rama, pero no cambia automáticamente hacia ella.

Para cambiar a esa rama se puede usar:

```bash
git checkout feature/login
```

O también:

```bash
git switch feature/login
```

También es posible crear una rama y cambiarse a ella en un solo paso:

```bash
git checkout -b feature/login
```

O con el comando moderno:

```bash
git switch -c feature/login
```

---

## 2.5 Aislamiento y divergencia

Cuando se crea una rama y se comienzan a realizar commits en ella, el historial puede empezar a separarse de la rama principal. A esto se le conoce como **divergencia**.

La divergencia ocurre cuando dos ramas tienen cambios diferentes a partir de un mismo punto del historial.

Por ejemplo:

```text
main:     A---B---C
               \
feature:        D---E
```

En este caso, la rama `feature` se separó desde el commit `B` y después recibió nuevos commits `D` y `E`.

Esto permite que el desarrollo de una funcionalidad avance de manera independiente sin afectar el contenido de `main`.

---

## 2.6 Tipos comunes de ramas

En proyectos reales, las ramas suelen organizarse de acuerdo con su propósito. Esto ayuda a que el equipo comprenda rápidamente para qué sirve cada rama.

| Tipo de rama | Propósito | Ejemplo |
|---|---|---|
| **Feature branch** | Desarrollar una nueva funcionalidad. | `feature/login` |
| **Hotfix branch** | Corregir errores urgentes en producción. | `hotfix/error-login` |
| **Release branch** | Preparar una nueva versión del proyecto. | `release/v1.0` |
| **Bugfix branch** | Corregir errores no necesariamente urgentes. | `bugfix/navbar-responsive` |
| **Main branch** | Contener el código estable o principal. | `main` |

---

## 2.7 Nomenclatura recomendada para ramas

Usar nombres claros en las ramas facilita la organización del repositorio y el trabajo en equipo.

### Ejemplos recomendados

```bash
feature/agregar-login
feature/registro-usuarios
hotfix/corregir-error-login
bugfix/menu-responsive
release/v1.0.0
```

### Buenas prácticas

- Usar nombres descriptivos.
- Separar palabras con guiones.
- Incluir el tipo de rama al inicio.
- Evitar nombres genéricos como `cambios`, `prueba` o `rama1`.
- Mantener una estructura consistente en todo el equipo.

---

## 3. Merges o fusiones en Git

## 3.1 ¿Qué es un merge?

Un **merge** o fusión es la operación que permite combinar los cambios de una rama con otra.

Normalmente, se utiliza para integrar el trabajo realizado en una rama secundaria dentro de la rama principal.

Por ejemplo, si se trabajó en una rama llamada `feature/login`, al terminar la funcionalidad se puede fusionar con `main`.

```bash
git switch main
git merge feature/login
```

En este caso, los cambios de `feature/login` se integran en `main`.

---

## 3.2 Importancia de los merges

Los merges son importantes porque permiten unir el trabajo desarrollado en diferentes ramas. Gracias a ellos, los equipos pueden trabajar en paralelo y después integrar sus avances en una línea común.

### Ventajas de los merges

- Permiten integrar nuevas funcionalidades.
- Conservan el historial de trabajo.
- Facilitan la colaboración en equipo.
- Permiten combinar cambios desarrollados de forma independiente.
- Ayudan a mantener una rama principal actualizada.

---

## 3.3 Fast-forward merge

Un **fast-forward merge** ocurre cuando la rama actual no tiene nuevos commits desde que se creó la rama que se desea fusionar.

En este caso, Git no necesita crear un nuevo commit de fusión. Simplemente mueve el apuntador de la rama hacia adelante.

### Ejemplo visual

```text
Antes del merge:

main:     A---B
               \
feature:        C---D

Después del merge:

main:     A---B---C---D
```

En este caso, Git solo avanza el puntero de `main` hasta el último commit de `feature`.

### Comando

```bash
git switch main
git merge feature/login
```

Si el historial permite un avance rápido, Git aplicará automáticamente el fast-forward.

---

## 3.4 Fusión a tres bandas

La **fusión a tres bandas** se utiliza cuando dos ramas han avanzado de forma independiente y sus historiales han divergido.

Git identifica tres elementos:

1. El commit común más reciente entre ambas ramas.
2. El último commit de la rama actual.
3. El último commit de la rama que se desea fusionar.

Con esta información, Git crea un nuevo commit de fusión que une ambos historiales.

### Ejemplo visual

```text
Antes del merge:

main:     A---B---C
               \
feature:        D---E

Después del merge:

main:     A---B---C---M
               \     /
feature:        D---E
```

El commit `M` representa el commit de merge.

---

## 3.5 Squash merge

Un **squash merge** permite combinar todos los commits de una rama secundaria en un solo commit antes de integrarlos a la rama principal.

Esto es útil cuando una rama contiene muchos commits pequeños, experimentales o intermedios que no aportan claridad al historial.

### Ejemplo

```text
Rama feature:
D---E---F

Después de squash:
S
```

Los commits `D`, `E` y `F` se comprimen en un solo commit `S`.

### Comando

```bash
git switch main
git merge --squash feature/login
git commit -m "feat: agregar inicio de sesión"
```

### Ventajas del squash

- Mantiene el historial más limpio.
- Reduce commits innecesarios.
- Facilita la lectura del historial.
- Resume una funcionalidad completa en un solo commit.

---

## 3.6 Conflictos de fusión

Un **conflicto de fusión** ocurre cuando Git no puede combinar automáticamente los cambios de dos ramas.

Esto sucede generalmente cuando dos ramas modifican la misma línea del mismo archivo o cuando una rama elimina un archivo que otra modificó.

Cuando ocurre un conflicto, Git marca el archivo afectado con indicadores especiales.

### Ejemplo de conflicto

```text
<<<<<<< HEAD
console.log("Versión de la rama actual");
=======
console.log("Versión de la rama entrante");
>>>>>>> feature/login
```

### Significado de los marcadores

| Marcador | Significado |
|---|---|
| `<<<<<<< HEAD` | Inicio de los cambios de la rama actual. |
| `=======` | Separación entre ambas versiones. |
| `>>>>>>> nombre-rama` | Fin de los cambios de la rama entrante. |

---

## 3.7 Resolución de conflictos

Para resolver un conflicto de fusión, el desarrollador debe editar manualmente el archivo afectado.

### Pasos generales

1. Abrir el archivo con conflicto.
2. Revisar los cambios de ambas ramas.
3. Decidir qué versión conservar o combinar.
4. Eliminar los marcadores de conflicto.
5. Guardar el archivo.
6. Agregar el archivo al área de preparación.
7. Crear el commit de resolución.

### Comandos

```bash
git status
```

Permite ver los archivos en conflicto.

```bash
git add archivo-resuelto
```

Agrega el archivo corregido al área de preparación.

```bash
git commit
```

Finaliza el merge creando el commit correspondiente.

---

## 4. Versionado y commits

## 4.1 ¿Qué es el versionado?

El **versionado** es el proceso de registrar y organizar los cambios realizados en un proyecto a lo largo del tiempo.

En Git, el versionado se realiza principalmente mediante commits. Cada commit representa una instantánea del estado del proyecto en un momento específico.

Esto permite regresar a versiones anteriores, comparar cambios, identificar errores y entender cómo ha evolucionado el proyecto.

---

## 4.2 Commits como instantáneas

Git no almacena los cambios como simples diferencias entre archivos. En su lugar, guarda una representación del proyecto en forma de **instantánea**.

Cada commit contiene información como:

- Los archivos modificados.
- El autor del cambio.
- La fecha del cambio.
- El mensaje descriptivo.
- La referencia al commit anterior.

Gracias a esto, Git puede reconstruir el historial completo del proyecto.

---

## 4.3 Commits atómicos

Un **commit atómico** es un commit que representa un solo cambio lógico, completo y funcional.

La idea es que cada commit tenga un propósito claro y no mezcle cambios no relacionados.

### Ejemplo incorrecto

```text
Se modificó el login, se cambió el diseño del menú y se actualizó la documentación.
```

Este commit mezcla varios cambios distintos.

### Ejemplo correcto

```text
feat: agregar formulario de inicio de sesión
```

Este commit representa un cambio específico y fácil de entender.

### Buenas prácticas para commits atómicos

- Hacer commits pequeños y enfocados.
- Evitar mezclar funcionalidades distintas.
- Verificar que el proyecto siga funcionando antes de confirmar.
- Escribir mensajes claros.
- Confirmar cambios relacionados entre sí.

---

## 4.4 Commits convencionales

Los **commits convencionales** son una forma estandarizada de escribir mensajes de commit.

Su estructura general es:

```text
tipo(ámbito): descripción
```

El ámbito es opcional, pero ayuda a indicar qué parte del proyecto fue modificada.

### Ejemplos

```text
feat(auth): agregar inicio de sesión
fix(api): corregir error en validación
docs(readme): actualizar instrucciones de instalación
style(css): ajustar espacios del formulario
refactor(user): simplificar lógica de registro
test(login): agregar pruebas de autenticación
chore(config): actualizar dependencias
```

---

## 4.5 Tipos comunes de commits convencionales

| Tipo | Uso |
|---|---|
| `feat` | Agrega una nueva funcionalidad. |
| `fix` | Corrige un error. |
| `docs` | Cambios en documentación. |
| `style` | Cambios de formato que no afectan la lógica. |
| `refactor` | Reestructuración del código sin cambiar su comportamiento. |
| `test` | Agrega o modifica pruebas. |
| `chore` | Tareas de mantenimiento o configuración. |
| `build` | Cambios relacionados con el sistema de construcción. |
| `ci` | Cambios en integración continua. |
| `perf` | Mejoras de rendimiento. |

---

## 4.6 Relación entre commits convencionales y versionado

Los commits convencionales ayudan a automatizar la creación de versiones y la generación de changelogs.

Por ejemplo, dependiendo del tipo de commit, se puede determinar si el proyecto requiere una actualización de parche, una versión menor o una versión mayor.

| Tipo de cambio | Commit relacionado | Cambio de versión |
|---|---|---|
| Corrección de errores | `fix` | PATCH |
| Nueva funcionalidad compatible | `feat` | MINOR |
| Cambio incompatible | `BREAKING CHANGE` | MAJOR |

---

## 5. Versionado Semántico o SemVer

## 5.1 ¿Qué es SemVer?

El **Versionado Semántico**, también conocido como **SemVer**, es una convención para asignar números de versión a un proyecto.

Su formato general es:

```text
MAJOR.MINOR.PATCH
```

Ejemplo:

```text
1.4.2
```

Cada número tiene un significado específico.

| Parte | Significado |
|---|---|
| `MAJOR` | Cambios grandes que rompen compatibilidad. |
| `MINOR` | Nuevas funcionalidades compatibles con versiones anteriores. |
| `PATCH` | Correcciones de errores compatibles. |

---

## 5.2 Ejemplo de incremento de versiones

Supongamos que el proyecto está en la versión:

```text
1.2.3
```

Dependiendo del cambio realizado, la versión puede cambiar así:

| Cambio realizado | Nueva versión |
|---|---|
| Corrección de error | `1.2.4` |
| Nueva funcionalidad compatible | `1.3.0` |
| Cambio incompatible | `2.0.0` |

---

## 5.3 Relación entre SemVer y commits

Los mensajes de commit pueden ayudar a decidir automáticamente qué tipo de versión generar.

### Ejemplos

```text
fix: corregir validación del formulario
```

Este commit representa una corrección de error, por lo tanto corresponde a un incremento **PATCH**.

```text
feat: agregar recuperación de contraseña
```

Este commit representa una nueva funcionalidad compatible, por lo tanto corresponde a un incremento **MINOR**.

```text
feat!: cambiar estructura de autenticación
```

Este commit indica un cambio incompatible, por lo tanto corresponde a un incremento **MAJOR**.

También se puede indicar un cambio mayor usando:

```text
BREAKING CHANGE: se modificó la estructura de respuesta de la API
```

---

## 6. Flujo básico de trabajo con branches, merges y versionado

Un flujo común de trabajo en Git puede seguir estos pasos:

1. Actualizar la rama principal.
2. Crear una nueva rama para trabajar.
3. Realizar cambios en el proyecto.
4. Hacer commits atómicos.
5. Revisar el historial.
6. Fusionar la rama con `main`.
7. Crear una versión si corresponde.

### Ejemplo práctico

```bash
git switch main
git pull origin main
git switch -c feature/login
```

Después de realizar cambios:

```bash
git add .
git commit -m "feat: agregar formulario de inicio de sesión"
```

Cuando la funcionalidad esté lista:

```bash
git switch main
git merge feature/login
```

Si se desea etiquetar una versión:

```bash
git tag v1.1.0
git push origin v1.1.0
```

---

## 7. Comandos útiles

| Comando | Descripción |
|---|---|
| `git branch` | Muestra las ramas locales. |
| `git branch nombre-rama` | Crea una nueva rama. |
| `git switch nombre-rama` | Cambia a una rama existente. |
| `git switch -c nombre-rama` | Crea una rama y cambia a ella. |
| `git checkout nombre-rama` | Cambia a una rama existente. |
| `git checkout -b nombre-rama` | Crea una rama y cambia a ella. |
| `git merge nombre-rama` | Fusiona una rama con la rama actual. |
| `git merge --squash nombre-rama` | Fusiona los cambios en un solo commit. |
| `git status` | Muestra el estado actual del repositorio. |
| `git log --oneline --graph --all` | Muestra el historial de forma gráfica y resumida. |
| `git tag v1.0.0` | Crea una etiqueta de versión. |
| `git push origin nombre-rama` | Sube una rama al repositorio remoto. |
| `git push origin --tags` | Sube las etiquetas al repositorio remoto. |

---

## 8. Buenas prácticas

## 8.1 Buenas prácticas con ramas

- Crear ramas para cambios específicos.
- Mantener la rama principal estable.
- Usar nombres descriptivos.
- Eliminar ramas que ya fueron fusionadas.
- Actualizar la rama antes de iniciar trabajo nuevo.
- Evitar trabajar directamente sobre `main`.

---

## 8.2 Buenas prácticas con merges

- Revisar los cambios antes de fusionar.
- Resolver conflictos cuidadosamente.
- Probar el proyecto después de un merge.
- Usar squash cuando se quiera mantener un historial más limpio.
- Evitar fusionar ramas incompletas o inestables.

---

## 8.3 Buenas prácticas con versionado

- Usar commits atómicos.
- Escribir mensajes de commit claros.
- Seguir la convención de commits convencionales.
- Utilizar SemVer para numerar versiones.
- Crear etiquetas para versiones importantes.
- Mantener un changelog cuando el proyecto crece.

---

## 9. Ejemplo de historial organizado

Un historial organizado puede verse de la siguiente manera:

```text
*   merge: integrar feature/login
|\
| * feat: agregar formulario de inicio de sesión
| * test: agregar pruebas para login
|/
* docs: actualizar README
* fix: corregir validación de usuario
* chore: configurar estructura inicial del proyecto
```

Este historial permite entender claramente qué cambios se realizaron y en qué orden.

---

## 10. Conclusión

Las ramas, fusiones y el versionado son conceptos fundamentales para trabajar correctamente con Git.

Las **branches** permiten desarrollar cambios de forma aislada y organizada. Los **merges** permiten integrar esos cambios en una rama principal o estable. El **versionado**, por medio de commits y etiquetas, permite registrar la evolución del proyecto y mantener un historial claro.

Aplicar buenas prácticas como usar ramas descriptivas, commits atómicos, commits convencionales y versionado semántico ayuda a mantener proyectos más profesionales, organizados y fáciles de mantener.
