# Aprendizajes relevantes de la fase Cloud Computing y AWS

## Exploración de servicios, casos de uso, arquitecturas modernas y flujos cloud

## 1. Descripción general

Durante esta fase se trabajaron actividades relacionadas con Cloud Computing y servicios de AWS. El objetivo principal fue comprender cómo se organizan los servicios en la nube, cómo se aplican en casos reales y cómo se combinan para construir arquitecturas modernas.

Las actividades realizadas fueron:

- Exploración de servicios principales de AWS.
- Análisis de casos de uso reales.
- Identificación de servicios en arquitecturas modernas.
- Documentación de conceptos y flujos comprendidos.
- Comparación entre servicios AWS.
- Elaboración de prompts para infografías y resúmenes.
- Documentación de troubleshooting de investigación.

Esta fase permitió fortalecer la comprensión sobre infraestructura cloud, modelos de servicio, arquitecturas serverless, almacenamiento, seguridad, monitoreo, redes y despliegue moderno.

## 2. Objetivo del documento

El objetivo de este documento es registrar los aprendizajes más importantes obtenidos durante la fase de investigación y documentación sobre Cloud Computing y AWS.

Este archivo funciona como evidencia de reflexión técnica y permite demostrar qué conocimientos fueron adquiridos durante el proceso.

## 3. Aprendizaje sobre Cloud Computing

Uno de los aprendizajes principales fue comprender que Cloud Computing no significa únicamente usar servidores en internet.

Cloud Computing es un modelo que permite acceder a recursos tecnológicos bajo demanda, como servidores, almacenamiento, bases de datos, redes, seguridad y herramientas de desarrollo, sin necesidad de administrar infraestructura física propia.

También se comprendió que la nube permite:

- Reducir costos iniciales.
- Escalar recursos según demanda.
- Automatizar procesos.
- Mejorar disponibilidad.
- Usar servicios administrados.
- Desplegar aplicaciones más rápido.
- Acceder a tecnologías avanzadas.

Este aprendizaje fue importante porque permitió entender por qué muchas empresas utilizan servicios cloud en lugar de depender únicamente de centros de datos tradicionales.

## 4. Aprendizaje sobre AWS como plataforma cloud

Durante la fase se aprendió que AWS no es un solo servicio, sino un ecosistema amplio de herramientas cloud.

AWS ofrece servicios para distintas necesidades, como:

- Cómputo.
- Almacenamiento.
- Bases de datos.
- Redes.
- Seguridad.
- Monitoreo.
- Serverless.
- Contenedores.
- Analítica.
- Inteligencia artificial.
- DevOps.

Esto permitió comprender que una arquitectura cloud moderna se construye combinando varios servicios especializados, donde cada uno cumple una función específica.

## 5. Aprendizaje sobre categorías de servicios AWS

Un aprendizaje relevante fue clasificar los servicios AWS por categorías.

Esta clasificación ayudó a entender mejor qué función cumple cada servicio.

| Categoría | Servicios aprendidos |
|---|---|
| Cómputo | EC2, Lambda, Fargate |
| Almacenamiento | S3, EBS, EFS, S3 Glacier |
| Bases de datos | RDS, Aurora, DynamoDB, Redshift |
| Redes y CDN | VPC, CloudFront, Route 53, API Gateway |
| Seguridad | IAM, KMS, WAF, Shield |
| Monitoreo | CloudWatch, CloudTrail |
| Contenedores | ECS, EKS, Fargate, ECR |
| DevOps | CodePipeline, CodeBuild, CodeDeploy |
| Analítica | Glue, Athena, Redshift, QuickSight |

Comprender estas categorías ayudó a evitar confusiones entre servicios que aparecen juntos en una arquitectura, pero que cumplen funciones diferentes.

## 6. Aprendizaje sobre modelos de servicio cloud

Durante la investigación se reforzó la diferencia entre IaaS, PaaS, SaaS y Serverless.

| Modelo | Aprendizaje principal | Ejemplo |
|---|---|---|
| IaaS | Ofrece infraestructura virtual con mayor control | Amazon EC2 |
| PaaS | Permite desplegar aplicaciones sin administrar toda la infraestructura | AWS Elastic Beanstalk |
| SaaS | Proporciona aplicaciones listas para usar | Google Workspace |
| Serverless / FaaS | Ejecuta funciones por evento sin administrar servidores | AWS Lambda |

El aprendizaje principal fue que cada modelo ofrece un nivel distinto de control y responsabilidad.

Mientras IaaS ofrece más control, también requiere más administración. Serverless reduce la administración, pero puede tener límites de ejecución y depende más del diseño basado en eventos.

## 7. Aprendizaje sobre EC2 y Lambda

Una de las comparativas más importantes fue entre Amazon EC2 y AWS Lambda.

Se aprendió que ambos pueden ejecutar lógica o aplicaciones, pero no funcionan de la misma manera.

| Servicio | Aprendizaje |
|---|---|
| EC2 | Permite crear servidores virtuales persistentes con mayor control. |
| Lambda | Permite ejecutar funciones bajo demanda sin administrar servidores. |

EC2 es útil cuando se necesita control del sistema operativo, procesos constantes o aplicaciones tradicionales.

Lambda es útil para tareas event-driven, APIs pequeñas, automatizaciones, webhooks y procesamiento bajo demanda.

Este aprendizaje fue importante porque permitió entender la diferencia entre infraestructura persistente y ejecución serverless.

## 8. Aprendizaje sobre S3 e IAM

Otra comparativa relevante fue entre Amazon S3 y AWS IAM.

Se aprendió que estos servicios no compiten entre sí, sino que trabajan juntos.

| Servicio | Función |
|---|---|
| S3 | Almacena objetos, archivos, imágenes, backups o sitios estáticos. |
| IAM | Administra usuarios, roles, políticas y permisos. |

El aprendizaje principal fue que S3 guarda recursos, mientras que IAM define quién puede acceder a esos recursos y qué acciones puede realizar.

Por ejemplo, una aplicación puede subir imágenes a S3, pero los permisos para hacerlo deben controlarse con IAM.

## 9. Aprendizaje sobre bases de datos en AWS

Durante la fase se comprendió que AWS ofrece diferentes servicios de bases de datos según el tipo de datos y el caso de uso.

| Servicio | Tipo | Uso recomendado |
|---|---|---|
| RDS | Relacional | Aplicaciones con SQL, usuarios, inventarios o ventas |
| Aurora | Relacional optimizada | Aplicaciones críticas con alto rendimiento |
| DynamoDB | NoSQL | Alto tráfico, baja latencia, sesiones o carritos |
| Redshift | Data warehouse | Analítica y reportes empresariales |

El aprendizaje principal fue que no todas las bases de datos sirven para lo mismo. La elección depende del modelo de datos, el nivel de tráfico, la necesidad de escalabilidad y el tipo de consultas.

## 10. Aprendizaje sobre arquitecturas modernas en AWS

Durante la investigación se identificaron diferentes arquitecturas modernas que pueden construirse con servicios AWS.

Entre ellas:

- Arquitectura serverless.
- Arquitectura Jamstack.
- Arquitectura tradicional en cloud.
- Arquitectura basada en contenedores.
- Arquitectura de microservicios.
- Arquitectura orientada a eventos.
- Arquitectura de analítica de datos.

Este aprendizaje permitió entender que AWS puede adaptarse a diferentes tipos de proyectos, desde un sitio estático simple hasta sistemas empresariales complejos.

## 11. Aprendizaje sobre arquitectura serverless

La arquitectura serverless fue uno de los conceptos más importantes de esta fase.

Un flujo básico aprendido fue:

```text
Usuario
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
   ↓
CloudWatch
```

Se comprendió que en este tipo de arquitectura no se administran servidores directamente. El proveedor cloud se encarga de la infraestructura, mientras el desarrollador se enfoca en la lógica de negocio.

Servicios clave:

- API Gateway.
- Lambda.
- DynamoDB.
- IAM.
- CloudWatch.

Este aprendizaje fue relevante porque mostró una forma moderna de crear aplicaciones escalables con menor administración de infraestructura.

## 12. Aprendizaje sobre arquitectura Jamstack en AWS

También se aprendió cómo AWS puede usarse para sitios estáticos o Jamstack.

Un flujo simple sería:

```text
Usuario
   ↓
CloudFront
   ↓
S3
```

En este flujo:

- S3 almacena archivos estáticos.
- CloudFront distribuye contenido mediante CDN.
- Route 53 puede administrar el dominio.
- IAM controla permisos.

Este aprendizaje permitió relacionar AWS con conceptos modernos como sitios preconstruidos, distribución global y bajo mantenimiento.

## 13. Aprendizaje sobre arquitectura tradicional en cloud

Se comprendió que las aplicaciones tradicionales también pueden migrarse a AWS.

Un flujo común es:

```text
Usuario
   ↓
Load Balancer
   ↓
EC2
   ↓
RDS
```

En esta arquitectura:

- EC2 ejecuta la aplicación.
- RDS administra la base de datos.
- Load Balancer distribuye tráfico.
- CloudWatch monitorea.
- IAM controla permisos.

El aprendizaje principal fue que la nube no reemplaza de inmediato todos los modelos tradicionales, sino que también permite modernizarlos y administrarlos mejor.

## 14. Aprendizaje sobre contenedores

Durante la investigación se comprendió que los contenedores permiten ejecutar aplicaciones empaquetadas con sus dependencias.

Servicios relacionados:

- Amazon ECS.
- Amazon EKS.
- AWS Fargate.
- Amazon ECR.

Un flujo aprendido fue:

```text
Desarrollador
   ↓
Imagen Docker
   ↓
Amazon ECR
   ↓
ECS / EKS / Fargate
   ↓
Aplicación en producción
```

Este aprendizaje fue importante porque permitió entender cómo AWS soporta aplicaciones modernas basadas en contenedores y microservicios.

## 15. Aprendizaje sobre seguridad cloud

La seguridad fue uno de los puntos más importantes de la fase.

Se aprendió que AWS utiliza un modelo de responsabilidad compartida.

En este modelo:

- AWS protege la infraestructura física y la seguridad de la nube.
- El cliente protege sus datos, usuarios, permisos, configuraciones y aplicaciones dentro de la nube.

También se aprendió que IAM es uno de los servicios más importantes, porque permite controlar quién puede acceder a cada recurso.

Buenas prácticas aprendidas:

- Aplicar mínimo privilegio.
- No compartir credenciales.
- Usar roles cuando sea posible.
- Proteger buckets de S3.
- Cifrar datos sensibles.
- Revisar permisos constantemente.

## 16. Aprendizaje sobre monitoreo y observabilidad

Se comprendió que una arquitectura cloud necesita monitoreo constante.

Servicios importantes:

- CloudWatch.
- CloudTrail.
- X-Ray.

CloudWatch permite revisar métricas, logs y alarmas. CloudTrail permite registrar acciones realizadas dentro de una cuenta AWS.

El aprendizaje principal fue que no basta con desplegar una aplicación; también es necesario observar su comportamiento, detectar errores y responder a incidentes.

## 17. Aprendizaje sobre redes y CDN

Durante la fase se aprendió que los servicios de red son fundamentales para conectar y proteger recursos.

Servicios relevantes:

- VPC.
- Route 53.
- CloudFront.
- API Gateway.
- Load Balancer.

Se comprendió que CloudFront mejora la entrega de contenido al acercarlo al usuario mediante una CDN.

También se aprendió que VPC permite crear redes virtuales aisladas para proteger recursos como servidores y bases de datos.

## 18. Aprendizaje sobre escalabilidad y elasticidad

Se aprendió la diferencia entre escalabilidad y elasticidad.

| Concepto | Descripción |
|---|---|
| Escalabilidad | Capacidad de crecer para soportar mayor demanda. |
| Elasticidad | Capacidad de crecer o reducir recursos automáticamente según la demanda. |

También se aprendió la diferencia entre escalabilidad vertical y horizontal.

- Escalabilidad vertical: aumentar potencia a una máquina.
- Escalabilidad horizontal: agregar más máquinas o instancias.

Este aprendizaje fue importante porque la nube permite ajustar recursos de forma más flexible que la infraestructura tradicional.

## 19. Aprendizaje sobre infraestructura como código

Durante la fase se comprendió que la infraestructura puede gestionarse mediante código.

Este concepto se conoce como Infraestructura como Código o IaC.

Herramientas relacionadas:

- Terraform.
- AWS CloudFormation.
- AWS CDK.

El aprendizaje principal fue que IaC permite crear infraestructura de forma reproducible, versionada y menos propensa a errores manuales.

## 20. Aprendizaje sobre estrategias de despliegue

Se aprendieron estrategias modernas para publicar nuevas versiones reduciendo riesgos.

| Estrategia | Aprendizaje |
|---|---|
| Blue-Green | Usa dos entornos para cambiar tráfico de una versión a otra. |
| Canary | Libera cambios gradualmente a un pequeño porcentaje de usuarios. |
| Rolling Release | Actualiza instancias de forma progresiva. |

Estas estrategias ayudan a evitar interrupciones y permiten controlar mejor los cambios en producción.

## 21. Aprendizaje sobre casos de uso reales

Los casos de uso analizados permitieron entender cómo se aplican los servicios AWS en situaciones reales.

Casos estudiados:

- Sitio web estático.
- API serverless.
- Aplicación empresarial tradicional.
- Aplicación con contenedores.
- Almacenamiento de archivos.
- Análisis de datos.
- Aplicación con autenticación y permisos.

Este aprendizaje fue importante porque ayudó a pasar de memorizar servicios a comprender cómo se usan en arquitecturas reales.

## 22. Aprendizaje sobre flujos de arquitectura

Los diagramas de flujo en texto ayudaron a comprender cómo viajan las solicitudes dentro de una arquitectura.

Ejemplo de sitio estático:

```text
Usuario → CloudFront → S3
```

Ejemplo de API serverless:

```text
Usuario → API Gateway → Lambda → DynamoDB
```

Ejemplo de aplicación tradicional:

```text
Usuario → Load Balancer → EC2 → RDS
```

El aprendizaje principal fue que los flujos permiten visualizar el rol de cada servicio y evitar confusiones.

## 23. Aprendizaje sobre servicios transversales

Se identificó que algunos servicios aparecen en muchas arquitecturas aunque no sean el componente principal.

Servicios transversales:

- IAM.
- CloudWatch.
- CloudTrail.
- KMS.
- VPC.
- Route 53.

Estos servicios son importantes porque apoyan seguridad, monitoreo, red, auditoría y administración.

El aprendizaje fue que una arquitectura cloud no solo depende de servicios visibles como EC2 o Lambda, sino también de servicios de soporte que permiten operar de forma segura.

## 24. Aprendizaje sobre documentación técnica

Durante esta fase se reforzó la importancia de documentar de manera clara y organizada.

Se generaron archivos por actividad:

```text
01-exploracion-servicios-aws.md
02-casos-uso-reales-aws.md
03-servicios-arquitecturas-modernas-aws.md
04-conceptos-flujos-comprendidos-aws.md
troubleshooting-cloud-aws.md
aprendizajes-relevantes-cloud-aws.md
```

Esta organización permitió mantener la información separada, ordenada y fácil de consultar.

## 25. Aprendizaje sobre comparativas

Las comparativas ayudaron a diferenciar servicios que pueden confundirse.

Comparativas trabajadas:

- EC2 vs Lambda.
- S3 vs IAM.
- RDS vs DynamoDB.
- S3 vs CloudFront.
- ECS vs EKS vs Fargate.

El aprendizaje principal fue que comparar servicios permite entender no solo qué hace cada uno, sino cuándo conviene utilizarlo.

## 26. Buenas prácticas aprendidas

Durante esta fase se identificaron las siguientes buenas prácticas:

- Clasificar servicios por categoría.
- Usar IAM con principio de mínimo privilegio.
- Monitorear recursos con CloudWatch.
- Registrar actividad con CloudTrail.
- Cifrar datos sensibles con KMS.
- Usar S3 para archivos y sitios estáticos.
- Usar CloudFront para mejorar distribución global.
- Usar Lambda para eventos y tareas bajo demanda.
- Usar EC2 cuando se requiere mayor control.
- Usar RDS para datos relacionales.
- Usar DynamoDB para datos NoSQL y alto tráfico.
- Usar diagramas de flujo para explicar arquitecturas.
- Documentar casos de uso reales.
- Elegir servicios según el problema que se desea resolver.

## 27. Aplicación en proyectos escolares

Los conocimientos adquiridos pueden aplicarse en proyectos escolares de diferentes formas.

Ejemplo 1: portafolio estático.

```text
Usuario
   ↓
CloudFront
   ↓
S3
```

Ejemplo 2: formulario de contacto serverless.

```text
Usuario
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```

Ejemplo 3: aplicación con base de datos relacional.

```text
Usuario
   ↓
EC2
   ↓
RDS
```

Estos ejemplos permiten documentar arquitecturas sencillas pero alineadas con prácticas modernas.

## 28. Reflexión personal

Esta fase permitió comprender que Cloud Computing y AWS no deben estudiarse solo como una lista de servicios, sino como un conjunto de herramientas que se combinan para resolver problemas reales.

El mayor aprendizaje fue identificar el rol de cada servicio dentro de una arquitectura. También fue importante entender que algunos servicios se complementan entre sí, como S3 e IAM, o API Gateway, Lambda y DynamoDB.

La documentación por actividades ayudó a organizar mejor los conceptos y a construir una visión más clara sobre cómo se diseña una solución cloud moderna.

## 29. Conclusión

La fase de Cloud Computing y AWS permitió adquirir aprendizajes importantes sobre infraestructura cloud, servicios administrados, arquitecturas modernas, seguridad, monitoreo, escalabilidad y despliegue.

Se comprendió que AWS ofrece servicios especializados para diferentes necesidades y que el diseño cloud consiste en seleccionar y combinar correctamente esos servicios.

También se aprendió que las arquitecturas modernas pueden adoptar diferentes enfoques, como serverless, Jamstack, contenedores, aplicaciones tradicionales en cloud o analítica de datos.

Finalmente, esta fase reforzó la importancia de documentar conceptos, flujos, comparativas y aprendizajes para demostrar comprensión técnica y aplicar estos conocimientos en proyectos futuros.
