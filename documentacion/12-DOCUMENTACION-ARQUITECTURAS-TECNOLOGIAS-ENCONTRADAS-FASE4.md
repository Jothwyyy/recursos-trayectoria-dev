# Arquitecturas y tecnologías encontradas

## Documentación técnica de proyectos modernos relacionados con Jamstack

---

## 1. Introducción

Este documento reúne las arquitecturas y tecnologías identificadas durante el análisis de proyectos modernos relacionados con Jamstack.

Los proyectos analizados fueron:

- Next.js
- Astro
- Supabase

El objetivo es documentar cómo se organizan sus arquitecturas, qué tecnologías utilizan y cómo se relacionan con workflows modernos de desarrollo web.

Este documento corresponde a la actividad:

> Documentar arquitectura y tecnologías encontradas.

---

## 2. Objetivo del documento

El objetivo principal es describir de forma organizada las tecnologías, componentes y estructuras arquitectónicas encontradas en los proyectos analizados.

Esta documentación permite:

- Identificar tecnologías utilizadas en sitios y proyectos reales.
- Comprender cómo se organiza una arquitectura Jamstack.
- Comparar frameworks modernos como Next.js y Astro.
- Analizar el uso de un backend desacoplado como Supabase.
- Relacionar frontend, APIs, backend, base de datos, build y CDN.
- Documentar buenas prácticas aplicables a proyectos escolares o profesionales.

---

## 3. Concepto general de arquitectura Jamstack

Jamstack es una arquitectura moderna para el desarrollo web que se basa en la separación entre la interfaz, los datos y los servicios externos.

El término Jamstack se relaciona con:

| Elemento | Significado |
|---|---|
| JavaScript | Lógica e interactividad en el frontend. |
| APIs | Comunicación con servicios externos o backend. |
| Markup | Contenido preconstruido, normalmente HTML generado durante el build. |

En una arquitectura Jamstack, el sitio puede generarse previamente y entregarse al usuario mediante una CDN. Esto mejora el rendimiento, la seguridad y la escalabilidad.

---

## 4. Arquitectura general encontrada

De forma general, las tecnologías analizadas siguen una arquitectura similar:

```text
Usuario
   ↓
CDN / Hosting moderno
   ↓
Frontend preconstruido o renderizado
   ↓
Framework web
   ↓
APIs externas o internas
   ↓
Servicios backend / CMS / base de datos
```

Esta arquitectura permite que el frontend se mantenga separado del backend, facilitando el mantenimiento, el despliegue y la integración con diferentes servicios.

---

## 5. Tecnologías principales encontradas

Durante el análisis se identificaron las siguientes tecnologías principales:

| Categoría | Tecnologías encontradas |
|---|---|
| Frameworks frontend | Next.js, Astro |
| Librerías UI | React |
| Lenguajes | JavaScript, TypeScript |
| Estilos | CSS, Tailwind CSS |
| Contenido | Markdown, MDX, CMS Headless |
| Backend desacoplado | Supabase |
| Base de datos | PostgreSQL |
| Autenticación | Supabase Auth |
| APIs | REST, GraphQL, APIs automáticas |
| Funciones serverless | Supabase Edge Functions |
| Runtime serverless | Deno |
| Hosting | Vercel, Netlify, Cloudflare Pages |
| Distribución | CDN |
| Control de versiones | Git, GitHub |
| Automatización | Builds automáticos, CI/CD, Deploy automático |

---

## 6. Arquitectura identificada en Next.js

Next.js es un framework basado en React que permite construir aplicaciones web modernas, sitios estáticos, aplicaciones renderizadas del lado del servidor y proyectos full-stack.

### 6.1 Arquitectura general de Next.js

```text
Usuario
   ↓
CDN / Plataforma de despliegue
   ↓
Aplicación Next.js
   ↓
Rutas y componentes React
   ↓
APIs internas o externas
   ↓
CMS / base de datos / servicios externos
```

### 6.2 Tecnologías encontradas en Next.js

| Categoría | Tecnología |
|---|---|
| Framework | Next.js |
| Librería base | React |
| Lenguaje | JavaScript / TypeScript |
| Rutas | App Router / Pages Router |
| Renderizado | SSG, SSR, CSR, Server Components |
| Estilos | CSS, Tailwind CSS u otros frameworks |
| APIs | Route Handlers, REST, GraphQL |
| Hosting común | Vercel, Netlify |
| Control de versiones | Git y GitHub |

### 6.3 Características arquitectónicas

Next.js permite diferentes formas de renderizado:

- Static Site Generation: genera páginas estáticas durante el build.
- Server-Side Rendering: genera páginas en el servidor al recibir una solicitud.
- Client-Side Rendering: carga datos e interactividad desde el navegador.
- Server Components: renderiza componentes desde el servidor para reducir JavaScript en el cliente.

### 6.4 Relación con Jamstack

Next.js se relaciona con Jamstack porque permite generar páginas previamente, consumir APIs externas, conectarse con CMS headless y desplegar el sitio mediante CDN.

Ejemplo de flujo:

```text
GitHub
   ↓
Vercel / Netlify
   ↓
Build automático
   ↓
Sitio Next.js optimizado
   ↓
CDN
   ↓
Usuario
```

---

## 7. Arquitectura identificada en Astro

Astro es un framework moderno enfocado en sitios rápidos, ligeros y orientados al contenido. Es ideal para blogs, documentación, portafolios, landing pages y sitios informativos.

### 7.1 Arquitectura general de Astro

```text
Usuario
   ↓
CDN / Hosting moderno
   ↓
Sitio Astro preconstruido
   ↓
HTML estático optimizado
   ↓
Islas interactivas con JavaScript
   ↓
APIs externas / CMS / contenido Markdown
```

### 7.2 Tecnologías encontradas en Astro

| Categoría | Tecnología |
|---|---|
| Framework | Astro |
| Lenguaje | JavaScript / TypeScript |
| Componentes | `.astro`, React, Vue, Svelte, Solid |
| Contenido | Markdown, MDX, Content Collections |
| Estilos | CSS, Tailwind CSS |
| Arquitectura | Islands Architecture |
| Hosting común | Netlify, Vercel, Cloudflare Pages, GitHub Pages |
| Control de versiones | Git y GitHub |

### 7.3 Características arquitectónicas

La característica más importante de Astro es la arquitectura de islas.

Esta arquitectura consiste en entregar la mayor parte del sitio como HTML estático y cargar JavaScript únicamente en los componentes que necesitan interactividad.

Ejemplo:

```text
Página Astro
├── Header estático
├── Contenido estático
├── Imagen estática
├── Componente interactivo
└── Footer estático
```

### 7.4 Relación con Jamstack

Astro se relaciona fuertemente con Jamstack porque genera contenido optimizado, permite trabajar con Markdown, consume APIs y puede desplegarse fácilmente mediante CDN.

Ejemplo de flujo:

```text
Markdown / CMS / API
        ↓
Astro
        ↓
Build
        ↓
HTML estático
        ↓
CDN
        ↓
Usuario
```

---

## 8. Arquitectura identificada en Supabase

Supabase es una plataforma backend como servicio que permite agregar base de datos, autenticación, almacenamiento, APIs, funciones serverless y tiempo real a una aplicación.

### 8.1 Arquitectura general con Supabase

```text
Frontend moderno
   ↓
Cliente Supabase
   ↓
APIs de Supabase
   ↓
PostgreSQL
   ↓
Auth / Storage / Realtime / Edge Functions
```

### 8.2 Tecnologías encontradas en Supabase

| Categoría | Tecnología |
|---|---|
| Backend como servicio | Supabase |
| Base de datos | PostgreSQL |
| Autenticación | Supabase Auth |
| APIs | APIs automáticas de Supabase |
| Cliente JavaScript | `@supabase/supabase-js` |
| SSR | `@supabase/ssr` |
| Almacenamiento | Supabase Storage |
| Tiempo real | Supabase Realtime |
| Funciones serverless | Supabase Edge Functions |
| Runtime | Deno |
| Integración frontend | Next.js, Astro, React, Vue |
| Control de versiones | GitHub |

### 8.3 Características arquitectónicas

Supabase permite que el backend esté separado del frontend. Esto facilita que una aplicación Jamstack o frontend moderno consuma datos mediante APIs sin necesidad de crear manualmente toda la infraestructura backend.

Servicios principales:

- Base de datos PostgreSQL.
- Autenticación de usuarios.
- APIs automáticas.
- Almacenamiento de archivos.
- Datos en tiempo real.
- Funciones Edge.
- Integración con frameworks modernos.

### 8.4 Relación con Jamstack

Supabase se relaciona con Jamstack porque puede funcionar como backend desacoplado para aplicaciones frontend desarrolladas con Next.js, Astro o React.

Ejemplo de flujo:

```text
Usuario
   ↓
Frontend con Next.js o Astro
   ↓
API de Supabase
   ↓
PostgreSQL
   ↓
Respuesta al frontend
   ↓
Usuario
```

---

## 9. Comparación de arquitecturas encontradas

| Aspecto | Next.js | Astro | Supabase |
|---|---|---|---|
| Tipo de tecnología | Framework React | Framework web de contenido | Backend como servicio |
| Enfoque principal | Aplicaciones web modernas | Sitios rápidos y ligeros | Servicios backend desacoplados |
| Relación con Jamstack | Alta | Muy alta | Complementaria |
| Renderizado | Estático, servidor y cliente | Estático, islas y servidor | No aplica directamente |
| Uso de APIs | Sí | Sí | Provee APIs |
| Base de datos | Externa o integrada según proyecto | Externa o CMS | PostgreSQL |
| Hosting común | Vercel, Netlify | Netlify, Vercel, Cloudflare | Plataforma propia + frontend externo |
| Ideal para | Apps web, dashboards, e-commerce | Blogs, docs, portafolios | Apps con login, datos y backend |

---

## 10. Tecnologías clasificadas por capa

### 10.1 Capa de presentación

La capa de presentación corresponde a lo que ve e interactúa el usuario.

Tecnologías encontradas:

- HTML
- CSS
- JavaScript
- TypeScript
- React
- Astro Components
- Tailwind CSS

### 10.2 Capa de framework

El framework organiza la estructura del proyecto, rutas, componentes y renderizado.

Tecnologías encontradas:

- Next.js
- Astro

### 10.3 Capa de datos

La capa de datos se encarga de almacenar y entregar información.

Tecnologías encontradas:

- PostgreSQL
- Markdown
- MDX
- CMS headless
- APIs REST
- APIs GraphQL

### 10.4 Capa de backend

El backend se encarga de la lógica, autenticación, almacenamiento y servicios.

Tecnologías encontradas:

- Supabase
- Supabase Auth
- Supabase Storage
- Supabase Realtime
- Supabase Edge Functions
- Deno

### 10.5 Capa de despliegue

La capa de despliegue permite publicar y distribuir el sitio.

Tecnologías encontradas:

- Vercel
- Netlify
- Cloudflare Pages
- GitHub Pages
- CDN

### 10.6 Capa de control de versiones

La capa de control de versiones permite registrar cambios y colaborar.

Tecnologías encontradas:

- Git
- GitHub
- Pull Requests
- Branches
- Commits

---

## 11. Arquitectura combinada propuesta

Con las tecnologías encontradas se puede proponer una arquitectura moderna combinada.

```text
Desarrollador
   ↓
Git y GitHub
   ↓
Framework frontend
   ├── Next.js
   └── Astro
   ↓
Build automático
   ↓
Vercel / Netlify / Cloudflare Pages
   ↓
CDN
   ↓
Usuario final
```

Si el proyecto necesita backend:

```text
Frontend
   ↓
Cliente Supabase
   ↓
Supabase Auth
   ↓
Supabase APIs
   ↓
PostgreSQL
   ↓
Storage / Realtime / Edge Functions
```

Esta arquitectura permite crear proyectos modernos, rápidos y escalables.

---

## 12. Ejemplo de arquitectura para un proyecto escolar

Un proyecto escolar podría usar esta arquitectura:

```text
GitHub
   ↓
Vercel
   ↓
Next.js o Astro
   ↓
CDN
   ↓
Usuario
```

Si se requiere guardar datos:

```text
Usuario
   ↓
Sitio en Next.js o Astro
   ↓
Supabase
   ↓
PostgreSQL
```

### Ejemplo práctico

Un portafolio escolar podría estar organizado así:

```text
Portafolio personal
├── Frontend: Astro o Next.js
├── Estilos: Tailwind CSS
├── Contenido: Markdown
├── Repositorio: GitHub
├── Deploy: Vercel o Netlify
└── Backend opcional: Supabase
```

---

## 13. Workflow asociado a la arquitectura

El workflow moderno asociado a estas tecnologías puede documentarse así:

```text
Crear o modificar archivos
        ↓
Guardar cambios con Git
        ↓
Subir cambios a GitHub
        ↓
Ejecutar build automático
        ↓
Desplegar en Vercel o Netlify
        ↓
Entregar el sitio mediante CDN
        ↓
Consumir APIs o backend externo si es necesario
```

Cuando se utiliza Supabase:

```text
Frontend
   ↓
Cliente Supabase
   ↓
API
   ↓
PostgreSQL
   ↓
Respuesta al frontend
```

---

## 14. Buenas prácticas encontradas

Durante el análisis se identificaron las siguientes buenas prácticas:

- Separar el frontend del backend.
- Utilizar APIs para comunicar servicios.
- Desplegar sitios mediante plataformas modernas.
- Usar CDN para mejorar velocidad.
- Usar Git y GitHub para controlar versiones.
- Mantener documentación técnica dentro de `docs/`.
- Usar frameworks modernos según el tipo de proyecto.
- Utilizar Markdown o CMS headless para contenido.
- Automatizar builds y despliegues.
- Usar variables de entorno para proteger claves.
- No subir credenciales al repositorio.
- Elegir la arquitectura según las necesidades del proyecto.

---

## 15. Ventajas de las arquitecturas encontradas

| Ventaja | Descripción |
|---|---|
| Rendimiento | Los sitios pueden entregarse como HTML optimizado mediante CDN. |
| Escalabilidad | La carga se distribuye entre servicios especializados. |
| Seguridad | Se reduce la exposición directa de servidores tradicionales. |
| Flexibilidad | Se pueden combinar diferentes frameworks, APIs y servicios. |
| Automatización | Los despliegues pueden ejecutarse automáticamente desde GitHub. |
| Mantenimiento | La separación de capas facilita actualizar partes del sistema. |
| Colaboración | GitHub permite trabajar con ramas, commits y Pull Requests. |

---

## 16. Retos o consideraciones

También se identificaron algunos retos:

- Elegir correctamente entre Next.js y Astro según el tipo de proyecto.
- Comprender las diferencias entre sitio estático, SSR y cliente.
- Configurar correctamente variables de entorno.
- Evitar exponer claves o tokens.
- Mantener ordenada la estructura del repositorio.
- Documentar APIs, dependencias y decisiones técnicas.
- Aprender a usar servicios externos como Supabase.
- Configurar correctamente permisos y políticas de seguridad en bases de datos.

---

## 17. Tabla resumen de tecnologías encontradas

| Tecnología | Tipo | Uso principal |
|---|---|---|
| Next.js | Framework | Crear aplicaciones React modernas. |
| Astro | Framework | Crear sitios rápidos orientados a contenido. |
| React | Librería | Construir interfaces por componentes. |
| TypeScript | Lenguaje | Agregar tipado al código JavaScript. |
| Tailwind CSS | Estilos | Diseñar interfaces de forma rápida. |
| Markdown | Contenido | Escribir contenido estructurado. |
| MDX | Contenido | Combinar Markdown con componentes. |
| Supabase | Backend as a Service | Agregar base de datos, auth y APIs. |
| PostgreSQL | Base de datos | Almacenar información estructurada. |
| Deno | Runtime | Ejecutar funciones Edge. |
| Vercel | Hosting | Desplegar aplicaciones modernas. |
| Netlify | Hosting | Desplegar sitios Jamstack. |
| GitHub | Plataforma | Control de versiones y colaboración. |
| CDN | Infraestructura | Entregar contenido rápidamente. |

---

## 18. Conclusión

El análisis de Next.js, Astro y Supabase permitió identificar arquitecturas modernas relacionadas con Jamstack y desarrollo web actual.

Next.js destaca por su flexibilidad para crear aplicaciones React modernas con diferentes estrategias de renderizado. Astro destaca por su enfoque en sitios rápidos, contenido estático y arquitectura de islas. Supabase complementa estas arquitecturas al ofrecer un backend desacoplado con PostgreSQL, autenticación, almacenamiento, APIs y funciones serverless.

En conjunto, estas tecnologías permiten construir proyectos modernos, rápidos, escalables y bien organizados. Además, se integran con workflows actuales basados en GitHub, builds automáticos, despliegue continuo y entrega mediante CDN.

Documentar estas arquitecturas ayuda a comprender cómo se desarrollan sitios y aplicaciones web reales, y permite aplicar esas prácticas en proyectos escolares o profesionales.

---

## 19. Referencias generales

- Next.js Docs: https://nextjs.org/docs
- Astro Docs: https://docs.astro.build
- Supabase Docs: https://supabase.com/docs
- Vercel Docs: https://vercel.com/docs
- Netlify Docs: https://docs.netlify.com
- Jamstack: https://jamstack.org
- GitHub Docs: https://docs.github.com
