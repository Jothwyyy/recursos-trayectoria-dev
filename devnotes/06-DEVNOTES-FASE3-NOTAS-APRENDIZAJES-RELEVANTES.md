# Aprendizajes Relevantes de la Fase de Investigación

## Proyecto: Git, GitHub y Workflows Corporativos

---

## 1. Introducción

Durante la fase de investigación se analizaron temas relacionados con GitHub en entornos profesionales, organización de repositorios, documentación técnica, proyectos Open Source, workflows corporativos y buenas prácticas utilizadas en el desarrollo de software.

Esta fase permitió comprender que el uso de Git y GitHub no se limita únicamente a guardar código, sino que también implica organización, colaboración, documentación, seguridad y control de cambios.

El objetivo de este documento es registrar los aprendizajes más importantes obtenidos durante la investigación y explicar cómo pueden aplicarse en proyectos académicos, personales o profesionales.

---

## 2. Aprendizaje sobre GitHub en entornos profesionales

Uno de los aprendizajes más importantes fue entender que GitHub es una plataforma de colaboración profesional, no solamente un repositorio para almacenar archivos.

En empresas y equipos de desarrollo, GitHub permite:

- Administrar repositorios.
- Controlar versiones del proyecto.
- Coordinar equipos de trabajo.
- Revisar cambios mediante Pull Requests.
- Automatizar procesos con GitHub Actions.
- Proteger ramas importantes.
- Gestionar permisos de acceso.

Esto permitió comprender que GitHub es una herramienta clave dentro del ciclo de vida del desarrollo de software.

---

## 3. Aprendizaje sobre organización de repositorios

Durante la investigación se comprendió que un repositorio bien organizado facilita el trabajo en equipo y mejora la comprensión del proyecto.

Un repositorio profesional debe tener una estructura clara, con carpetas y archivos bien nombrados. Por ejemplo:

```text
proyecto/
├── README.md
├── docs/
├── src/
├── tests/
├── LICENSE
└── CONTRIBUTING.md
```

Este aprendizaje es importante porque una estructura ordenada permite que cualquier persona pueda entender rápidamente el propósito del proyecto y localizar la información necesaria.

También se aprendió que nombres claros para archivos, carpetas y ramas ayudan a evitar confusiones durante el desarrollo.

---

## 4. Aprendizaje sobre documentación técnica

Otro aprendizaje relevante fue reconocer que la documentación técnica es una parte fundamental de cualquier proyecto.

La documentación no solo sirve para explicar el código, también permite:

- Registrar decisiones importantes.
- Explicar cómo instalar y ejecutar el proyecto.
- Facilitar la integración de nuevos integrantes.
- Evitar errores repetidos.
- Reducir la dependencia de una sola persona.
- Mantener el conocimiento del proyecto disponible.

Se comprendió que una buena documentación puede mejorar la calidad del proyecto y facilitar su mantenimiento a largo plazo.

---

## 5. Aprendizaje sobre archivos importantes en un repositorio

Durante la investigación se identificaron varios archivos importantes que suelen estar presentes en repositorios profesionales y Open Source.

| Archivo | Aprendizaje obtenido |
|---|---|
| `README.md` | Es la presentación principal del proyecto y debe explicar su propósito, instalación y uso. |
| `LICENSE` | Define los permisos legales para usar, modificar o distribuir el proyecto. |
| `CONTRIBUTING.md` | Explica cómo otras personas pueden colaborar correctamente. |
| `CODE_OF_CONDUCT.md` | Establece normas de comportamiento dentro de la comunidad. |
| `SECURITY.md` | Indica cómo reportar vulnerabilidades o problemas de seguridad. |
| `CHANGELOG.md` | Permite registrar cambios importantes entre versiones. |
| `CODEOWNERS` | Ayuda a asignar revisores automáticos en proyectos grandes. |

Este aprendizaje ayuda a comprender que un repositorio profesional no depende únicamente del código, sino también de los documentos que lo acompañan.

---

## 6. Aprendizaje sobre workflows corporativos

La investigación permitió comprender que los workflows son formas organizadas de trabajar con Git dentro de un proyecto.

Los workflows ayudan a definir:

- Cómo se crean las ramas.
- Cómo se integran los cambios.
- Cómo se revisa el código.
- Cómo se manejan versiones.
- Cómo se protege la rama principal.

También se aprendió que no todos los equipos utilizan el mismo flujo de trabajo. La elección del workflow depende del tamaño del equipo, la frecuencia de entregas y la complejidad del proyecto.

Algunos workflows importantes son:

- Git Flow.
- GitHub Flow.
- GitLab Flow.
- Trunk-Based Development.

Este aprendizaje es útil porque permite elegir una estrategia de trabajo adecuada según las necesidades del proyecto.

---

## 7. Aprendizaje sobre ramas y control de cambios

Se reforzó la importancia de trabajar con ramas para evitar modificar directamente la rama principal del proyecto.

Las ramas permiten separar cambios según su propósito. Por ejemplo:

```text
feature/login
fix/error-validacion
docs/actualizacion-readme
hotfix/security-patch
```

También se aprendió que los commits deben tener mensajes claros y descriptivos para facilitar el seguimiento del historial del proyecto.

Ejemplos de buenos mensajes de commit:

```bash
git commit -m "docs: agregar documentacion tecnica"
git commit -m "fix: corregir error en validacion"
git commit -m "feat: agregar formulario de login"
```

Este aprendizaje es importante porque permite mantener un historial limpio y comprensible.

---

## 8. Aprendizaje sobre Pull Requests

Los Pull Requests son una herramienta fundamental en proyectos colaborativos.

Se aprendió que un Pull Request permite proponer cambios antes de integrarlos a la rama principal. Esto ayuda a revisar el código, detectar errores y mejorar la calidad del proyecto.

Un flujo básico con Pull Request puede ser:

```text
Crear rama
    ↓
Realizar cambios
    ↓
Hacer commit
    ↓
Subir rama a GitHub
    ↓
Crear Pull Request
    ↓
Revisar cambios
    ↓
Hacer merge
```

Este aprendizaje muestra la importancia de revisar los cambios antes de integrarlos definitivamente.

---

## 9. Aprendizaje sobre seguridad en repositorios

Durante la investigación se comprendió que la seguridad también forma parte del trabajo con repositorios.

Algunas buenas prácticas identificadas fueron:

- Proteger la rama principal.
- Evitar subir contraseñas o tokens.
- Activar revisiones obligatorias antes del merge.
- Usar herramientas como Dependabot.
- Revisar permisos de colaboradores.
- Configurar reglas de protección de ramas.

Este aprendizaje es relevante porque un error de seguridad en un repositorio puede afectar a todo el proyecto o a la organización.

---

## 10. Aprendizaje sobre proyectos Open Source

La investigación permitió entender que los proyectos Open Source son proyectos abiertos a la comunidad, donde otras personas pueden revisar, usar, modificar o contribuir al código.

También se aprendió que un proyecto Open Source necesita reglas claras para funcionar correctamente, como documentación, licencia, normas de contribución y modelos de gobernanza.

Analizar proyectos Open Source ayuda a identificar buenas prácticas reales usadas por comunidades grandes de desarrollo.

---

## 11. Aprendizaje sobre gobernanza Open Source

Se aprendió que los proyectos Open Source pueden tener diferentes modelos de organización y toma de decisiones.

Algunos modelos identificados fueron:

| Modelo | Aprendizaje |
|---|---|
| Dictadura benevolente | Un líder principal toma las decisiones finales del proyecto. |
| Meritocracia | Los colaboradores ganan influencia según el valor de sus aportaciones. |
| Gobernanza delegada | Un grupo o consejo supervisa diferentes áreas del proyecto. |
| Sociocracia | Las decisiones se toman mediante consenso y responsabilidades distribuidas. |

Este aprendizaje permitió comprender que la colaboración en proyectos grandes necesita reglas claras para evitar desorganización.

---

## 12. Aprendizaje sobre automatización con CI/CD

Se aprendió que la automatización permite mejorar la calidad y velocidad del desarrollo.

Herramientas como GitHub Actions permiten automatizar tareas como:

- Ejecutar pruebas.
- Revisar errores.
- Compilar el proyecto.
- Validar Pull Requests.
- Desplegar aplicaciones.

Este aprendizaje es importante porque demuestra que en proyectos profesionales muchas tareas no se hacen manualmente, sino mediante flujos automatizados.

---

## 13. Aprendizaje sobre portafolios técnicos

La investigación también permitió comprender que un portafolio técnico debe funcionar como evidencia real de las habilidades de un desarrollador.

Un buen portafolio debe incluir:

- Proyectos funcionales.
- Código disponible en GitHub.
- Demostraciones en vivo.
- Diseño responsive.
- Buena presentación visual.
- Explicación de cada proyecto.
- Tecnologías utilizadas.

Este aprendizaje es útil porque muestra que no basta con decir que se tienen habilidades técnicas, sino que es importante demostrarlas mediante proyectos reales.

---

## 14. Aprendizaje aplicado al proyecto personal

Con base en la investigación, se pueden aplicar varias buenas prácticas al repositorio personal o académico.

Algunas acciones aplicables son:

- Crear una carpeta `docs/` para documentación.
- Mantener un `README.md` claro.
- Usar ramas para cambios específicos.
- Hacer commits con mensajes descriptivos.
- Documentar el workflow realizado.
- Registrar problemas y soluciones en un archivo de troubleshooting.
- Analizar repositorios Open Source para comparar estructuras.
- Subir evidencias del trabajo realizado.

Estas acciones permiten que el proyecto tenga una presentación más profesional y organizada.

---

## 15. Dificultades identificadas durante la fase

Durante esta fase, una dificultad común fue recordar algunos comandos de Git y el orden correcto para utilizarlos.

Por ejemplo, es importante recordar que antes de hacer un `push`, normalmente se deben realizar estos pasos:

```bash
git add .
git commit -m "mensaje del commit"
git push
```

También puede ser confuso recordar en qué rama se está trabajando, por lo que es recomendable usar constantemente:

```bash
git status
git branch
```

Estas dificultades forman parte del proceso de aprendizaje y se pueden resolver con práctica y documentación personal.

---

## 16. Conclusión

La fase de investigación permitió comprender la importancia de GitHub, la documentación técnica, los workflows, la seguridad y la organización en proyectos de software.

El aprendizaje más importante fue reconocer que un proyecto profesional no solo depende del código, sino también de su estructura, documentación, historial de cambios, reglas de colaboración y buenas prácticas.

Estos conocimientos pueden aplicarse en proyectos escolares y personales para mejorar la organización, facilitar el mantenimiento y presentar evidencias más claras del trabajo realizado.

---

## 17. Resumen de aprendizajes principales

- GitHub es una plataforma de colaboración, no solo un almacén de código.
- La documentación técnica es esencial para mantener el conocimiento del proyecto.
- Un repositorio organizado facilita el trabajo individual y colaborativo.
- Los workflows ayudan a controlar cómo se crean, revisan e integran los cambios.
- Las ramas permiten trabajar sin afectar directamente la rama principal.
- Los Pull Requests mejoran la calidad del proyecto mediante revisión.
- La seguridad debe considerarse desde la configuración del repositorio.
- Los proyectos Open Source muestran buenas prácticas reales de colaboración.
- Un portafolio técnico debe demostrar habilidades mediante proyectos funcionales.
- La práctica constante ayuda a memorizar comandos y mejorar el uso de Git.
