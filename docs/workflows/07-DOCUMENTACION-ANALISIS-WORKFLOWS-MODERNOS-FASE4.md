# Workflows modernos de desarrollo

## GitHub, Jamstack, CI/CD, despliegue automático y backend desacoplado

---

## 1. Introducción

Los workflows modernos de desarrollo son procesos organizados que permiten crear, revisar, probar y desplegar proyectos de software de manera más rápida, segura y eficiente.

En el desarrollo web actual, especialmente en arquitecturas Jamstack, es común utilizar herramientas como Git, GitHub, Vercel, Netlify, Supabase, CMS headless y servicios de CI/CD para automatizar tareas y mantener un flujo de trabajo ordenado.

Este documento describe diferentes workflows modernos que pueden aplicarse en proyectos web actuales y que ayudan a comprender cómo trabajan los equipos de desarrollo en entornos profesionales.

---

## 2. Objetivo del documento

El objetivo de este documento es identificar y explicar workflows modernos de desarrollo utilizados en proyectos web reales.

Este documento cumple con la actividad:

> Identificar workflows modernos de desarrollo.

Además, permite relacionar estos workflows con tecnologías como:

- Git
- GitHub
- Next.js
- Astro
- Supabase
- Netlify
- Vercel
- CMS headless
- CI/CD
- Jamstack

---

## 3. ¿Qué es un workflow moderno?

Un workflow moderno es una secuencia de pasos que organiza el trabajo de desarrollo desde la creación de código hasta su publicación.

Un workflow moderno normalmente incluye:

- Control de versiones.
- Uso de ramas.
- Commits descriptivos.
- Pull Requests.
- Revisión de código.
- Pruebas automáticas.
- Builds automáticos.
- Despliegue continuo.
- Entrega mediante CDN.
- Integración con APIs o servicios externos.

---

## 4. Workflow Git + GitHub + Deploy automático

Este es uno de los flujos más utilizados en proyectos web modernos. Se basa en conectar un repositorio de GitHub con una plataforma de despliegue como Vercel o Netlify.

### Flujo general

```text
Desarrollador
     ↓
Crea o modifica archivos
     ↓
Hace commit con Git
     ↓
Sube cambios a GitHub
     ↓
La plataforma detecta los cambios
     ↓
Ejecuta un build automático
     ↓
Despliega el sitio
     ↓
El usuario accede mediante CDN
```

### Herramientas utilizadas

| Herramienta | Función |
|---|---|
| Git | Control de versiones local. |
| GitHub | Repositorio remoto y colaboración. |
| Vercel | Despliegue automático de proyectos web. |
| Netlify | Hosting moderno con CI/CD integrado. |
| CDN | Distribución rápida del contenido al usuario. |

### Ventajas

- Automatiza la publicación del sitio.
- Reduce errores manuales.
- Permite actualizar el proyecto con cada push.
- Facilita el trabajo individual y colaborativo.
- Es ideal para sitios Jamstack.

### Ejemplo de comandos

```bash
git add .
git commit -m "docs: actualizar documentacion"
git push
```

Después del `push`, plataformas como Vercel o Netlify pueden detectar los cambios y desplegar automáticamente el sitio.

---

## 5. Workflow con Pull Request

El workflow con Pull Request es muy utilizado en equipos de desarrollo porque permite revisar los cambios antes de integrarlos a la rama principal.

### Flujo general

```text
Crear rama
     ↓
Modificar archivos
     ↓
Hacer commit
     ↓
Subir rama a GitHub
     ↓
Crear Pull Request
     ↓
Revisión del código
     ↓
Aprobación
     ↓
Merge a main
     ↓
Deploy automático
```

### Ejemplo de comandos

```bash
git checkout -b feature/nueva-seccion
git add .
git commit -m "feat: agregar nueva seccion"
git push -u origin feature/nueva-seccion
```

Después se crea un Pull Request desde GitHub.

### Ventajas

- Evita modificar directamente la rama principal.
- Permite revisión de código.
- Facilita comentarios y sugerencias.
- Mejora la calidad del proyecto.
- Permite ejecutar pruebas antes del merge.
- Mantiene un historial más organizado.

### Uso recomendado

Este workflow es recomendable para:

- Equipos de desarrollo.
- Proyectos colaborativos.
- Repositorios Open Source.
- Proyectos con despliegue automático.
- Proyectos donde se requiere revisión antes de publicar.

---

## 6. Workflow Jamstack moderno

El workflow Jamstack moderno se basa en separar el frontend, los datos y el despliegue. Generalmente utiliza frameworks como Next.js, Astro, Gatsby o Eleventy.

### Flujo general

```text
Desarrollador
     ↓
Código en Next.js, Astro o framework similar
     ↓
Contenido desde Markdown, CMS o APIs
     ↓
Commit en Git
     ↓
Push a GitHub
     ↓
Build automático
     ↓
Generación de sitio optimizado
     ↓
Deploy en Vercel o Netlify
     ↓
Entrega mediante CDN
```

### Tecnologías comunes

| Área | Tecnologías |
|---|---|
| Frameworks | Next.js, Astro, Gatsby, Eleventy |
| Control de versiones | Git y GitHub |
| Hosting | Netlify, Vercel, Cloudflare Pages |
| Contenido | Markdown, MDX, CMS headless |
| APIs | REST, GraphQL, servicios externos |
| Distribución | CDN |

### Ventajas

- Mayor velocidad de carga.
- Mejor seguridad.
- Menor dependencia del servidor.
- Despliegue automático.
- Buena escalabilidad.
- Fácil integración con APIs.
- Mejor experiencia para el usuario.

### Casos de uso

- Blogs.
- Portafolios.
- Documentación.
- Landing pages.
- Sitios empresariales.
- Sitios educativos.
- Catálogos de contenido.

---

## 7. Workflow con CMS Headless

Este workflow se utiliza cuando el contenido del sitio es administrado desde una plataforma externa, separada del frontend.

### ¿Qué es un CMS Headless?

Un CMS headless es un sistema de gestión de contenido que no está unido directamente a una interfaz visual específica. El contenido se entrega mediante APIs y puede ser consumido por diferentes aplicaciones.

### Flujo general

```text
Editor crea contenido en CMS
     ↓
CMS guarda el contenido
     ↓
Frontend consulta contenido mediante API
     ↓
Build automático o renderizado dinámico
     ↓
Sitio actualizado
     ↓
Usuario ve el contenido desde CDN
```

### Ejemplos de CMS Headless

| CMS | Uso |
|---|---|
| Contentful | Gestión de contenido para sitios y aplicaciones. |
| Sanity | Contenido estructurado con APIs flexibles. |
| Strapi | CMS Open Source basado en Node.js. |
| DatoCMS | CMS para sitios Jamstack. |
| Hygraph | CMS basado en GraphQL. |
| WordPress Headless | WordPress usado solo como backend de contenido. |

### Ventajas

- El contenido puede actualizarse sin modificar directamente el código.
- Permite separar frontend y contenido.
- Facilita el trabajo de editores y desarrolladores.
- Puede conectarse con Next.js, Astro o Gatsby.
- Es útil para blogs, documentación y sitios empresariales.

---

## 8. Workflow con Supabase como backend desacoplado

Este workflow combina un frontend moderno con un backend como servicio. Supabase puede proporcionar base de datos, autenticación, APIs, almacenamiento y tiempo real.

### Flujo técnico

```text
Frontend con Next.js, Astro o React
     ↓
Cliente Supabase
     ↓
API de Supabase
     ↓
PostgreSQL
     ↓
Supabase Auth / Storage / Realtime
     ↓
Respuesta al frontend
```

### Flujo de desarrollo

```text
Crear frontend
     ↓
Crear proyecto en Supabase
     ↓
Configurar base de datos
     ↓
Configurar autenticación
     ↓
Conectar frontend con Supabase
     ↓
Guardar cambios en GitHub
     ↓
Desplegar en Vercel o Netlify
```

### Tecnologías relacionadas

| Área | Tecnología |
|---|---|
| Frontend | Next.js, Astro, React |
| Backend | Supabase |
| Base de datos | PostgreSQL |
| Autenticación | Supabase Auth |
| Almacenamiento | Supabase Storage |
| Tiempo real | Supabase Realtime |
| Funciones | Supabase Edge Functions |
| Despliegue | Vercel, Netlify |
| Control de versiones | GitHub |

### Ventajas

- Permite crear aplicaciones con backend real.
- Reduce la necesidad de programar todo el backend desde cero.
- Se integra con frameworks modernos.
- Funciona bien con arquitecturas desacopladas.
- Es útil para proyectos con login, base de datos y datos en tiempo real.

### Casos de uso

- Aplicaciones con usuarios.
- Dashboards.
- Chats.
- Formularios conectados a base de datos.
- Blogs con panel de administración.
- Sistemas de comentarios.
- Aplicaciones educativas.

---

## 9. Workflow CI/CD

CI/CD significa Integración Continua y Despliegue Continuo.

Este workflow permite automatizar pruebas, builds y despliegues después de cada cambio en el repositorio.

### Significado

| Concepto | Descripción |
|---|---|
| CI | Integración continua. Consiste en validar cambios con pruebas y builds automáticos. |
| CD | Despliegue continuo. Consiste en publicar automáticamente los cambios aprobados. |

### Flujo general

```text
Commit
     ↓
Push
     ↓
Pruebas automáticas
     ↓
Build
     ↓
Validación
     ↓
Deploy
```

### Herramientas comunes

- GitHub Actions.
- Vercel.
- Netlify.
- GitLab CI.
- CircleCI.
- Jenkins.
- Cloudflare Pages.

### Ventajas

- Detecta errores antes de publicar.
- Ahorra tiempo.
- Reduce procesos manuales.
- Mejora la calidad del código.
- Facilita la colaboración.
- Permite despliegues frecuentes y seguros.

---

## 10. Workflow con Preview Deployments

Este workflow es muy utilizado en plataformas como Vercel y Netlify. Permite generar una URL temporal para revisar los cambios antes de publicarlos oficialmente.

### Flujo general

```text
Crear rama
     ↓
Subir cambios
     ↓
Crear Pull Request
     ↓
Se genera una URL temporal
     ↓
El equipo revisa el sitio
     ↓
Se aprueba el Pull Request
     ↓
Merge a main
     ↓
Deploy final
```

### Ejemplo

```text
Rama: feature/landing-page
Preview: https://landing-page-preview.vercel.app
Producción: https://sitio-final.com
```

### Ventajas

- Permite revisar visualmente los cambios.
- Ayuda a detectar errores antes de publicar.
- Facilita la revisión por parte de clientes o profesores.
- Es útil para equipos de diseño y desarrollo.
- Mejora la calidad antes del despliegue final.

---

## 11. Workflow con ramas por tipo de tarea

Este workflow organiza las ramas según el tipo de cambio que se va a realizar.

### Estructura de ramas

```text
main
├── feature/nueva-funcion
├── fix/corregir-error
├── docs/actualizar-documentacion
└── hotfix/error-urgente
```

### Tipos comunes de ramas

| Tipo de rama | Uso |
|---|---|
| `feature/` | Nueva funcionalidad. |
| `fix/` | Corrección de errores. |
| `docs/` | Cambios de documentación. |
| `hotfix/` | Corrección urgente. |
| `chore/` | Tareas de mantenimiento o configuración. |

### Ejemplo de comandos

```bash
git checkout -b docs/actualizar-jamstack
git add .
git commit -m "docs: agregar analisis de astro"
git push -u origin docs/actualizar-jamstack
```

### Ventajas

- Permite organizar mejor el trabajo.
- Facilita identificar el propósito de cada rama.
- Ayuda a mantener `main` estable.
- Es útil para equipos y proyectos individuales.
- Mejora el control de cambios.

---

## 12. Comparación de workflows modernos

| Workflow | Uso principal | Herramientas comunes | Ventaja principal |
|---|---|---|---|
| Git + GitHub + Deploy automático | Publicar sitios rápidamente | GitHub, Vercel, Netlify | Automatiza el despliegue |
| Pull Request | Revisar cambios antes del merge | GitHub, GitLab, Bitbucket | Mejora la calidad del código |
| Jamstack moderno | Crear sitios rápidos y escalables | Next.js, Astro, Netlify, Vercel | Alto rendimiento |
| CMS Headless | Gestionar contenido externo | Contentful, Sanity, Strapi | Separa contenido y frontend |
| Supabase backend | Agregar backend desacoplado | Supabase, PostgreSQL, Auth | Backend rápido de configurar |
| CI/CD | Automatizar pruebas y despliegues | GitHub Actions, Netlify, Vercel | Reduce errores manuales |
| Preview Deployments | Revisar cambios visualmente | Vercel, Netlify | Permite validar antes de publicar |
| Ramas por tipo de tarea | Organizar cambios | Git, GitHub | Mantiene ordenado el desarrollo |

---

## 13. Workflows recomendados para un proyecto Jamstack escolar

Para un proyecto escolar relacionado con Jamstack, se recomienda documentar y aplicar los siguientes workflows:

### 13.1 Workflow Git + GitHub

Permite demostrar control de versiones y publicación del repositorio.

```text
Crear archivos
     ↓
git add
     ↓
git commit
     ↓
git push
```

---

### 13.2 Workflow con ramas

Permite organizar cambios de documentación, análisis o desarrollo.

```text
main
└── docs/actualizacion
```

---

### 13.3 Workflow Jamstack

Permite explicar cómo se construye y despliega un sitio moderno.

```text
Framework
     ↓
Build
     ↓
Deploy
     ↓
CDN
```

---

### 13.4 Workflow con backend desacoplado

Permite explicar cómo Supabase puede funcionar como backend externo.

```text
Frontend
     ↓
API
     ↓
Supabase
     ↓
PostgreSQL
```

---

## 14. Aplicación en el repositorio del proyecto

Estos workflows pueden documentarse dentro de un repositorio escolar de la siguiente forma:

```text
git_prueba2/
├── README.md
├── docs/
│   ├── workflows-modernos.md
│   ├── analisis-tecnico-nextjs.md
│   ├── analisis-tecnico-astro.md
│   ├── stack-tecnologico-supabase.md
│   └── arquitectura-jamstack.md
└── evidencias/
    ├── capturas-terminal/
    └── jamstack/
```

Esta estructura permite demostrar:

- Organización de documentación.
- Análisis técnico de frameworks.
- Identificación de stacks reales.
- Comprensión de workflows modernos.
- Relación con Jamstack.

---

## 15. Evidencias sugeridas

Para demostrar esta actividad se pueden incluir las siguientes evidencias:

- Captura del repositorio en GitHub.
- Captura de ramas creadas.
- Captura de commits realizados.
- Captura de un Pull Request.
- Captura de Vercel o Netlify.
- Captura de un Preview Deployment.
- Captura de documentación de Next.js o Astro.
- Captura del panel de Supabase.
- Captura de la carpeta `docs/` con los archivos creados.

---

## 16. Aprendizajes obtenidos

Al identificar workflows modernos de desarrollo se comprendió que los proyectos actuales no se limitan a escribir código y subirlo manualmente a un servidor.

Los workflows modernos integran control de versiones, revisión de cambios, automatización, despliegue continuo y servicios externos. Esto permite que los proyectos sean más ordenados, rápidos y seguros.

También se aprendió que Jamstack utiliza flujos modernos donde el frontend, el contenido, las APIs y el despliegue pueden estar separados, pero conectados mediante herramientas como GitHub, Vercel, Netlify, CMS headless y Supabase.

---

## 17. Conclusión

Los workflows modernos de desarrollo permiten organizar mejor el trabajo en proyectos web. Herramientas como Git, GitHub, Vercel, Netlify y Supabase facilitan la colaboración, el control de cambios, la automatización y el despliegue continuo.

En el contexto de Jamstack, estos workflows son especialmente importantes porque permiten construir sitios rápidos, escalables y seguros mediante procesos automatizados. Documentar estos flujos ayuda a comprender cómo se desarrollan proyectos modernos en entornos reales y cómo pueden aplicarse también en proyectos escolares.

---

## 18. Referencias generales

- GitHub Docs: https://docs.github.com
- Vercel Docs: https://vercel.com/docs
- Netlify Docs: https://docs.netlify.com
- Supabase Docs: https://supabase.com/docs
- Astro Docs: https://docs.astro.build
- Next.js Docs: https://nextjs.org/docs
- Jamstack: https://jamstack.org
