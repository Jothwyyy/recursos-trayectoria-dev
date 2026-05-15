# Troubleshooting — Git y Control de Versiones

## Fase 2 — Repositorio `Git_Instalacion`

---

## 1. Introducción

Durante la práctica realizada en el repositorio `Git_Instalacion` no se presentaron errores técnicos graves que impidieran continuar con el flujo de trabajo. La instalación, configuración y validación de Git funcionaron correctamente.

Sin embargo, sí se identificaron dificultades normales durante el aprendizaje de Git, principalmente relacionadas con recordar comandos básicos y cambiar correctamente entre ramas antes de realizar modificaciones.

Estas dificultades forman parte del proceso de aprendizaje y ayudaron a comprender mejor el flujo de trabajo con Git.

---

## 2. Problemas encontrados

### Problema 1: Dificultad para memorizar comandos básicos de Git

#### Descripción

Durante la práctica fue necesario consultar varias veces comandos como `git status`, `git add`, `git commit`, `git log` y `git branch`.

Aunque los comandos son simples, al inicio puede ser confuso recordar cuál se usa en cada etapa del workflow.

#### Causa

La causa principal fue la falta de práctica constante con Git. Cada comando cumple una función específica dentro del flujo de trabajo, por lo que al principio resulta fácil confundir el orden o la utilidad de cada uno.

#### Solución aplicada

Se creó una lista de comandos frecuentes y se practicó el flujo básico varias veces:

```bash
git status
git add .
git commit -m "mensaje del commit"
git log
git branch
```

También se utilizó el comando de ayuda cuando fue necesario:

```bash
git --help
```

#### Aprendizaje

No es necesario memorizar todos los comandos desde el inicio. Lo más importante es comprender el flujo general de Git:

```txt
Revisar cambios
↓
Agregar cambios
↓
Crear commit
↓
Revisar historial
```

Con la práctica, los comandos se vuelven más fáciles de recordar.

---

### Problema 2: Olvidar cambiar de rama antes de trabajar

#### Descripción

En algunas ocasiones existía la posibilidad de realizar cambios estando todavía en la rama principal `main`, cuando lo correcto era trabajar primero en una rama secundaria.

Esto puede causar desorganización en el flujo de trabajo, especialmente si se realizan cambios directamente en la rama principal sin separar las tareas.

#### Causa

La causa fue no verificar la rama actual antes de comenzar a modificar archivos. En Git es común trabajar con varias ramas, por lo que es importante confirmar en qué rama se está trabajando antes de hacer cambios.

#### Solución aplicada

Antes de modificar archivos, se comenzó a verificar la rama actual con:

```bash
git branch
```

También se puede revisar el estado general del repositorio con:

```bash
git status
```

Cuando era necesario crear o cambiar a una rama de trabajo, se utilizó:

```bash
git checkout -b feature/documentacion
```

Para volver a la rama principal:

```bash
git checkout main
```

#### Aprendizaje

Antes de hacer cambios en un proyecto, es importante revisar la rama activa. Esto ayuda a mantener el workflow organizado y evita modificar directamente la rama principal por error.

Una buena práctica es seguir este orden:

```txt
Verificar rama actual
↓
Crear o cambiar a una rama de trabajo
↓
Realizar cambios
↓
Hacer commit
↓
Volver a main
↓
Fusionar cambios
```

---

### Problema 3: Confusión al escribir comandos

#### Descripción

Durante la práctica se escribieron algunos comandos incorrectos, como `gitt` o `git logs`.

Git mostró mensajes indicando que esos comandos no existían.

#### Causa

La dificultad ocurrió por errores de escritura y por asumir que algunos comandos se escribían de forma diferente, como `git logs` en plural.

#### Solución aplicada

Se corrigieron los comandos utilizando la sintaxis correcta:

```bash
git
git log
```

También se reforzó el uso de comandos de consulta como:

```bash
git --help
```

#### Aprendizaje

Git requiere precisión al escribir comandos. Un pequeño error puede hacer que el comando no se ejecute. Por eso es útil consultar la documentación, usar una cheatsheet o revisar el comando antes de ejecutarlo.

---

## 3. Tabla de problemas y soluciones

| Problema | Causa | Solución aplicada | Aprendizaje |
|---|---|---|---|
| Dificultad para memorizar comandos | Falta de práctica inicial con Git | Crear una lista de comandos frecuentes | Comprender el flujo es más importante que memorizar |
| Olvidar cambiar de rama | No verificar la rama activa antes de modificar archivos | Usar `git branch` y `git status` antes de trabajar | Siempre revisar la rama actual antes de hacer cambios |
| Escribir comandos incorrectos | Errores de sintaxis o escritura | Corregir con comandos válidos y consultar ayuda | Git requiere precisión al escribir comandos |

---

## 4. Comandos útiles para evitar errores

| Comando | Función |
|---|---|
| `git status` | Muestra el estado actual del repositorio y la rama activa |
| `git branch` | Lista las ramas existentes e indica la rama actual |
| `git checkout main` | Cambia a la rama principal |
| `git checkout -b nombre-rama` | Crea una nueva rama y cambia a ella |
| `git add .` | Agrega todos los cambios al área de preparación |
| `git commit -m "mensaje"` | Registra una nueva versión del proyecto |
| `git log` | Muestra el historial de commits |
| `git log --oneline` | Muestra el historial de forma resumida |
| `git --help` | Muestra ayuda general de Git |

---

## 5. Buenas prácticas aplicadas

Para reducir errores durante el uso de Git, se aplicaron las siguientes buenas prácticas:

- Revisar la rama activa antes de modificar archivos.
- Usar `git status` con frecuencia.
- Escribir mensajes de commit claros y descriptivos.
- Separar cambios importantes en commits diferentes.
- Consultar una lista de comandos frecuentes cuando exista duda.
- Evitar trabajar directamente en `main` si el cambio corresponde a una tarea específica.

---

## 6. Conclusión

Aunque no se presentaron problemas técnicos graves durante la práctica, sí surgieron dificultades normales relacionadas con el aprendizaje de Git.

Las principales dificultades fueron memorizar comandos, escribirlos correctamente y recordar cambiar de rama antes de trabajar. Estas situaciones ayudaron a comprender mejor el flujo de trabajo con Git y la importancia de mantener una práctica ordenada.

El troubleshooting realizado permitió reforzar comandos básicos, mejorar la organización del workflow y adoptar hábitos más cercanos a un entorno profesional de desarrollo.
