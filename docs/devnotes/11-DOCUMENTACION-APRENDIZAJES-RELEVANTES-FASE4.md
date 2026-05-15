# Aprendizajes relevantes de la fase de investigación Jamstack

## Next.js, Astro, Supabase, workflows modernos y arquitecturas web

---

## 1. Descripción general

Durante esta fase se realizó una investigación técnica sobre tecnologías modernas relacionadas con Jamstack, análisis de stacks utilizados en sitios reales, workflows modernos de desarrollo y arquitecturas web actuales.

Los temas principales investigados fueron:

- Next.js como framework moderno basado en React.
- Astro como framework orientado a sitios rápidos y contenido.
- Supabase como backend desacoplado.
- Workflows modernos de desarrollo.
- Arquitecturas Jamstack.
- Tecnologías utilizadas en sitios reales.
- Organización de documentación técnica en Markdown.

Esta fase permitió comprender cómo se estructuran los proyectos web modernos y cómo se conectan distintas tecnologías para crear aplicaciones rápidas, escalables y organizadas.

---

## 2. Objetivo del documento

El objetivo de este documento es registrar los aprendizajes más importantes obtenidos durante la fase de investigación y análisis.

Este archivo sirve como evidencia de reflexión técnica sobre las actividades realizadas y demuestra la comprensión de los temas investigados.

---

## 3. Aprendizaje sobre Jamstack

Uno de los aprendizajes principales fue comprender que Jamstack no es una sola tecnología, sino una arquitectura moderna de desarrollo web.

Jamstack se basa en:

- JavaScript.
- APIs.
- Markup.

Esto significa que una aplicación puede construirse separando la interfaz visual, los datos y los servicios externos.

Antes de la investigación, podía entenderse Jamstack únicamente como sitios estáticos. Sin embargo, durante el análisis se comprendió que Jamstack también puede incluir frameworks modernos, APIs, CMS headless, backend desacoplado, despliegue automático y CDN.

---

## 4. Aprendizaje sobre la separación entre frontend y backend

Otro aprendizaje importante fue entender la separación entre frontend y backend en arquitecturas modernas.

En una arquitectura tradicional, el servidor suele encargarse de generar la página, consultar la base de datos y responder al usuario.

En una arquitectura moderna o Jamstack, el frontend puede estar separado del backend y comunicarse con servicios externos mediante APIs.

Ejemplo:

```text
Frontend
   ↓
API
   ↓
Backend o servicio externo
   ↓
Base de datos
```

Esta separación permite que cada parte del sistema pueda desarrollarse, mantenerse y escalarse de forma más independiente.

---

## 5. Aprendizaje sobre Next.js

Durante el análisis de Next.js se aprendió que este framework no solo sirve para crear interfaces con React, sino que también permite construir aplicaciones modernas con diferentes estrategias de renderizado.

Next.js puede trabajar con:

- Static Site Generation.
- Server-Side Rendering.
- Client-Side Rendering.
- Server Components.
- APIs internas.
- Rutas basadas en archivos.
- Despliegue automático en plataformas como Vercel.

También se comprendió que Next.js es útil en arquitecturas Jamstack porque puede generar páginas optimizadas, consumir APIs externas y desplegar sitios mediante CDN.

---

## 6. Aprendizaje sobre Astro

Astro permitió comprender otro enfoque dentro del desarrollo web moderno.

A diferencia de otros frameworks que pueden enviar mucho JavaScript al navegador, Astro se enfoca en generar HTML ligero y cargar JavaScript solo donde se necesita.

El aprendizaje más relevante sobre Astro fue su arquitectura de islas, conocida como Islands Architecture.

Esta arquitectura permite que la mayoría de la página sea estática, mientras que solo algunos componentes específicos se vuelven interactivos.

Ejemplo:

```text
Página estática
├── Header estático
├── Contenido estático
├── Componente interactivo
└── Footer estático
```

Esto ayuda a mejorar el rendimiento, reducir la carga del navegador y crear sitios más rápidos.

---

## 7. Aprendizaje sobre Supabase

El análisis de Supabase permitió comprender cómo funciona un backend desacoplado dentro de una arquitectura moderna.

Supabase ofrece servicios como:

- Base de datos PostgreSQL.
- Autenticación.
- APIs automáticas.
- Almacenamiento.
- Tiempo real.
- Edge Functions.

Se aprendió que Supabase puede funcionar como backend externo para proyectos desarrollados con Next.js, Astro, React u otros frameworks frontend.

También se comprendió que Supabase se relaciona con Jamstack porque permite que el frontend consuma servicios mediante APIs, sin necesidad de construir todo el backend desde cero.

---

## 8. Aprendizaje sobre stacks tecnológicos

Durante la fase se aprendió que un stack tecnológico es el conjunto de herramientas, lenguajes, frameworks y servicios utilizados para construir un sitio o aplicación.

Un stack moderno puede incluir:

| Capa | Ejemplos |
|---|---|
| Frontend | React, Astro, Next.js |
| Lenguaje | JavaScript, TypeScript |
| Estilos | CSS, Tailwind CSS |
| Backend | Supabase |
| Base de datos | PostgreSQL |
| APIs | REST, GraphQL, APIs automáticas |
| Hosting | Vercel, Netlify, Cloudflare Pages |
| Control de versiones | Git y GitHub |

Este aprendizaje fue importante porque permitió analizar sitios reales no solo por su apariencia, sino por las tecnologías que los hacen funcionar.

---

## 9. Aprendizaje sobre workflows modernos

Otro aprendizaje importante fue identificar que los proyectos modernos no se desarrollan únicamente escribiendo código y subiéndolo manualmente a un servidor.

Actualmente se utilizan workflows que integran:

- Git.
- GitHub.
- Ramas.
- Commits.
- Pull Requests.
- Builds automáticos.
- Despliegue continuo.
- Preview Deployments.
- CDN.

Un flujo moderno puede representarse así:

```text
Crear cambios
   ↓
Commit
   ↓
Push a GitHub
   ↓
Build automático
   ↓
Deploy en Vercel o Netlify
   ↓
Entrega mediante CDN
```

Este flujo permite trabajar de forma más rápida, organizada y segura.

---

## 10. Aprendizaje sobre CI/CD

Durante la investigación se comprendió que CI/CD significa integración continua y despliegue continuo.

La integración continua permite validar cambios mediante pruebas, builds o revisiones automáticas.

El despliegue continuo permite publicar cambios de manera automática después de aprobarlos o integrarlos a la rama principal.

Esto ayuda a reducir errores manuales y mejora la calidad del proyecto.

---

## 11. Aprendizaje sobre Preview Deployments

Se aprendió que plataformas como Vercel y Netlify pueden generar versiones temporales de un sitio antes de publicarlo en producción.

Estas versiones se conocen como Preview Deployments.

Son útiles porque permiten revisar visualmente los cambios antes de integrarlos a la versión final.

Ejemplo de flujo:

```text
Crear rama
   ↓
Subir cambios
   ↓
Crear Pull Request
   ↓
Generar preview
   ↓
Revisar cambios
   ↓
Aprobar merge
   ↓
Deploy final
```

Este aprendizaje fue relevante porque muestra cómo los equipos pueden validar cambios antes de publicarlos oficialmente.

---

## 12. Aprendizaje sobre documentación técnica

Durante esta fase también se reforzó la importancia de documentar de forma clara.

La documentación técnica permite explicar:

- Qué tecnologías se investigaron.
- Qué arquitectura se identificó.
- Qué stack tecnológico se encontró.
- Qué workflow se usa.
- Qué ventajas tiene cada herramienta.
- Qué evidencias respaldan el análisis.

También se aprendió que dividir la información en varios archivos Markdown facilita la lectura y organización del repositorio.

---

## 13. Aprendizaje sobre organización de archivos Markdown

Para mantener la documentación ordenada, se generaron archivos separados para cada tema.

Ejemplo:

```text
docs/
├── analisis-tecnico-nextjs.md
├── analisis-tecnico-astro.md
├── stack-tecnologico-supabase.md
├── workflows-modernos-desarrollo.md
├── arquitecturas-tecnologias-encontradas.md
├── troubleshooting-investigacion-jamstack.md
└── aprendizajes-relevantes-jamstack.md
```

Este aprendizaje es importante porque demuestra que la documentación debe organizarse por temas, evitando mezclar toda la información en un solo archivo.

---

## 14. Aprendizaje sobre análisis de sitios reales

Analizar sitios reales permitió comprender que las tecnologías modernas suelen trabajar juntas.

Por ejemplo, un sitio puede usar:

- Next.js para el frontend.
- Supabase para backend.
- PostgreSQL para datos.
- Vercel para despliegue.
- GitHub para control de versiones.
- CDN para distribución.

Esto demuestra que un proyecto real no depende de una sola tecnología, sino de un conjunto de herramientas integradas.

---

## 15. Aprendizaje sobre arquitectura por capas

Durante la investigación se aprendió a clasificar las tecnologías por capas.

| Capa | Función |
|---|---|
| Presentación | Interfaz visual que ve el usuario. |
| Framework | Organización del proyecto y renderizado. |
| Datos | Fuentes de información como APIs, CMS o bases de datos. |
| Backend | Lógica, autenticación y servicios. |
| Despliegue | Publicación del sitio en internet. |
| Control de versiones | Registro y gestión de cambios. |

Esta clasificación permite comprender mejor el papel que cumple cada tecnología dentro de una aplicación.

---

## 16. Aprendizaje sobre la importancia del rendimiento

Astro y Jamstack permitieron comprender que el rendimiento es una parte importante del desarrollo web moderno.

Un sitio rápido mejora:

- La experiencia del usuario.
- El posicionamiento en buscadores.
- La accesibilidad desde dispositivos móviles.
- La eficiencia del servidor.
- La escalabilidad del proyecto.

También se aprendió que reducir JavaScript innecesario puede mejorar considerablemente el tiempo de carga de un sitio.

---

## 17. Aprendizaje sobre backend como servicio

Supabase permitió comprender el concepto de Backend as a Service.

Esto significa que algunos servicios de backend pueden utilizarse sin tener que programarlos completamente desde cero.

Servicios como autenticación, base de datos, almacenamiento y tiempo real pueden configurarse desde una plataforma y consumirse desde el frontend mediante APIs.

Este aprendizaje es relevante porque permite crear aplicaciones más completas con menos infraestructura inicial.

---

## 18. Aprendizaje sobre seguridad

Aunque la fase no incluyó configuración práctica de seguridad, se comprendió la importancia de cuidar aspectos como:

- No exponer claves en el repositorio.
- Usar variables de entorno.
- Configurar permisos correctamente.
- Proteger bases de datos.
- Revisar políticas de acceso.
- Evitar subir tokens o contraseñas.

Este aprendizaje es especialmente importante al trabajar con servicios como Supabase, APIs o despliegues en la nube.

---

## 19. Aprendizaje sobre selección de tecnologías

Durante la investigación se entendió que no todas las tecnologías sirven para lo mismo.

Por ejemplo:

- Next.js es muy útil para aplicaciones web completas, dinámicas y con React.
- Astro es ideal para sitios rápidos, contenido, documentación y landing pages.
- Supabase es útil cuando se necesita backend, base de datos y autenticación.
- Netlify y Vercel son útiles para despliegue moderno.
- GitHub es esencial para control de versiones y colaboración.

Este aprendizaje ayuda a elegir herramientas según las necesidades del proyecto.

---

## 20. Aplicación en proyectos escolares

Los aprendizajes obtenidos pueden aplicarse en proyectos escolares de varias formas.

Por ejemplo:

- Crear documentación técnica en Markdown.
- Usar GitHub para organizar el repositorio.
- Analizar frameworks modernos.
- Documentar stacks tecnológicos.
- Usar ramas para organizar cambios.
- Crear un portafolio con Astro o Next.js.
- Conectar un formulario o base de datos con Supabase.
- Desplegar un sitio en Vercel o Netlify.

Esto permite que un proyecto académico tenga una estructura más cercana a un proyecto profesional.

---

## 21. Buenas prácticas aprendidas

Durante la fase se identificaron las siguientes buenas prácticas:

- Investigar fuentes oficiales.
- Separar la documentación por temas.
- Usar tablas para comparar tecnologías.
- Crear diagramas de arquitectura.
- No afirmar tecnologías sin evidencia suficiente.
- Diferenciar entre sitio web y producto.
- Documentar workflows modernos.
- Organizar archivos dentro de la carpeta `docs/`.
- Relacionar cada tecnología con su función dentro de la arquitectura.
- Mantener una conclusión clara en cada documento.

---

## 22. Reflexión personal

Esta fase permitió reforzar la idea de que el desarrollo web moderno no se trata solamente de escribir código, sino también de comprender cómo se conectan las herramientas, cómo se organizan los proyectos y cómo se documentan las decisiones técnicas.

Investigar Next.js, Astro y Supabase ayudó a entender diferentes formas de construir sitios y aplicaciones modernas. También permitió identificar que cada tecnología tiene un propósito específico y que la elección correcta depende del tipo de proyecto.

La documentación generada durante esta fase también ayudó a practicar una forma más profesional de registrar información técnica.

---

## 23. Conclusión

La fase de investigación Jamstack permitió adquirir aprendizajes importantes sobre frameworks modernos, arquitecturas web, backend desacoplado, workflows actuales y documentación técnica.

Se comprendió que tecnologías como Next.js, Astro y Supabase pueden combinarse para crear proyectos rápidos, escalables y organizados. También se identificó la importancia de GitHub, Vercel, Netlify, APIs, CDN y CI/CD dentro del desarrollo web moderno.

Estos aprendizajes pueden aplicarse en futuros proyectos escolares y profesionales, especialmente en aquellos que requieran documentación clara, arquitectura moderna y uso de tecnologías actuales.

