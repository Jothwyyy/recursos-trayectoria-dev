# Troubleshooting de la fase de investigación y gestión del repositorio

## Descripción general

Durante esta fase no se presentaron problemas graves en la investigación ni en la organización de la documentación. La mayor dificultad ocurrió durante el trabajo con ramas en Git, específicamente al momento de cambiar de branch antes de realizar commits correspondientes a esa rama.

Este problema fue útil para comprender mejor la importancia de verificar la rama activa antes de modificar archivos, agregar cambios o crear commits.

---

## Problema identificado

### Cambio de branch antes de realizar commits en la rama correspondiente

Durante el proceso de actualización de la documentación, se presentó una confusión al trabajar con ramas. El problema consistió en cambiar de branch sin confirmar primero si los cambios pertenecían realmente a esa rama.

Esto pudo ocasionar que un archivo o modificación quedara registrado en una rama distinta a la esperada.

---

## Causa del problema

La causa principal fue no verificar la rama activa antes de comenzar a modificar archivos o antes de crear un commit.

En Git, cada commit se registra en la rama donde se encuentra el usuario en ese momento. Por lo tanto, si se realizan cambios estando en una rama incorrecta, esos cambios pueden quedar asociados a un flujo de trabajo diferente.

---

## Ejemplo del problema

El flujo incorrecto pudo ocurrir de la siguiente manera:

```bash
git checkout main
# Se realizan cambios en archivos de documentación
git add .
git commit -m "docs: actualizar documentacion"
```

En este caso, si los cambios debían hacerse en una rama como `docs/actualizacion`, el commit quedaría registrado en `main` por error.

---

## Solución aplicada

Para solucionar esta situación, se decidió revisar la rama activa antes de realizar cambios importantes y antes de ejecutar un commit.

El comando utilizado fue:

```bash
git branch
```

También se puede utilizar:

```bash
git status
```

Este comando muestra información importante como:

- Rama actual.
- Archivos modificados.
- Archivos sin seguimiento.
- Cambios preparados para commit.
- Estado general del repositorio.

---

## Flujo correcto recomendado

Antes de hacer cambios en una rama específica, se debe seguir este flujo:

```bash
git status
git branch
git checkout docs/actualizacion
```

Después de confirmar que se está en la rama correcta, se pueden realizar los cambios:

```bash
git add .
git commit -m "docs: agregar actualizacion de documentacion"
git push
```

---

## Comandos útiles para evitar el problema

### Verificar la rama actual

```bash
git branch
```

La rama activa aparece marcada con un asterisco.

Ejemplo:

```bash
* docs/actualizacion
  main
```

---

### Verificar el estado del repositorio

```bash
git status
```

Este comando permite confirmar si hay archivos modificados, archivos sin seguimiento o cambios listos para commit.

---

### Cambiar a la rama correcta

```bash
git checkout docs/actualizacion
```

O usando el comando más actual:

```bash
git switch docs/actualizacion
```

---

### Crear una rama nueva y cambiarse a ella

```bash
git checkout -b docs/actualizacion
```

O también:

```bash
git switch -c docs/actualizacion
```

---

## Prevención del problema

Para evitar cometer cambios en la rama incorrecta, se establecieron las siguientes prácticas:

1. Revisar siempre la rama activa antes de modificar archivos.
2. Usar `git status` antes de hacer `git add`.
3. Usar `git branch` antes de hacer commit.
4. Nombrar las ramas de forma clara según su propósito.
5. Hacer commits pequeños y específicos.
6. Confirmar que el mensaje del commit coincida con la tarea realizada.

---

## Buenas prácticas aprendidas

Durante esta situación se reforzaron varias buenas prácticas relacionadas con Git:

- No trabajar directamente en `main` si los cambios pertenecen a una rama de actualización.
- Crear ramas con nombres descriptivos.
- Verificar el estado del repositorio frecuentemente.
- Hacer commits solo cuando los cambios estén correctamente ubicados.
- Mantener un historial de cambios ordenado.
- Utilizar ramas para separar tareas de documentación, corrección o desarrollo.

---

## Ejemplo de flujo correcto aplicado

```bash
git status
git branch
git checkout -b docs/actualizacion
```

Después de crear o modificar archivos:

```bash
git add .
git commit -m "docs: agregar troubleshooting"
git push -u origin docs/actualizacion
```

Posteriormente, para integrar los cambios a la rama principal:

```bash
git checkout main
git merge docs/actualizacion
git push
```

---

## Impacto del problema

El problema no afectó gravemente el proyecto, pero permitió identificar la importancia de tener mayor cuidado al trabajar con ramas.

El impacto principal fue de aprendizaje, ya que ayudó a comprender que Git registra los cambios según la rama activa al momento del commit.

---

## Aprendizaje obtenido

El aprendizaje más importante fue entender que antes de realizar un commit es necesario revisar en qué rama se está trabajando. Esto evita que los cambios se registren en una rama incorrecta y mantiene el historial del proyecto más limpio y organizado.

También se comprendió que comandos como `git status` y `git branch` deben usarse constantemente durante el flujo de trabajo, especialmente cuando se manejan varias ramas.

---

## Conclusión

Aunque no se presentaron errores graves durante la fase, la dificultad al cambiar de branch antes de realizar commits fue una experiencia útil para mejorar el manejo de Git.

Este troubleshooting demuestra que incluso los problemas pequeños pueden ayudar a fortalecer buenas prácticas de control de versiones, organización del repositorio y gestión de cambios.
