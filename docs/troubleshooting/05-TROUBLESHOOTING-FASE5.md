# Troubleshooting de la fase Cloud Computing y AWS

## Investigación, análisis de servicios, casos de uso y arquitecturas cloud

## 1. Descripción general

Durante esta fase se realizaron actividades de investigación, análisis y documentación sobre Cloud Computing y servicios de AWS.

Las actividades principales fueron:

- Explorar servicios principales de AWS.
- Analizar casos de uso reales.
- Identificar servicios utilizados en arquitecturas modernas.
- Documentar conceptos y flujos comprendidos.
- Crear comparativas entre servicios AWS.
- Generar prompts para infografías y resúmenes.

Debido a que esta fase fue principalmente de investigación y documentación, no se presentaron errores técnicos relacionados con instalación, configuración, despliegue o ejecución de servicios en AWS.

Sin embargo, sí se identificó una dificultad relacionada con el análisis y diferenciación de servicios AWS que cumplen funciones parecidas o que suelen aparecer juntos dentro de una misma arquitectura.

## 2. Problema identificado

### Dificultad para diferenciar servicios AWS con funciones similares o complementarias

Durante la investigación se presentó cierta confusión al comparar servicios que forman parte de una misma arquitectura, pero que cumplen funciones diferentes.

Algunos servicios pueden trabajar juntos, pero no significan lo mismo ni reemplazan directamente a otros.

Por ejemplo, en una arquitectura web estática, S3 y CloudFront pueden aparecer juntos, pero S3 almacena archivos mientras que CloudFront distribuye contenido mediante una CDN.

## 3. Ejemplos de confusión identificados

| Servicios comparados | Confusión inicial | Aclaración |
|---|---|---|
| EC2 y Lambda | Ambos pueden ejecutar lógica o aplicaciones | EC2 ofrece servidores virtuales persistentes; Lambda ejecuta funciones bajo demanda sin administrar servidores. |
| S3 y IAM | Ambos aparecen en arquitecturas AWS | S3 almacena objetos y archivos; IAM administra usuarios, roles y permisos. |
| RDS y DynamoDB | Ambos son servicios de base de datos | RDS es una base de datos relacional basada en SQL; DynamoDB es una base de datos NoSQL. |
| S3 y CloudFront | Ambos participan en sitios estáticos | S3 almacena archivos; CloudFront los distribuye globalmente mediante CDN. |
| ECS, EKS y Fargate | Todos se relacionan con contenedores | ECS y EKS orquestan contenedores; Fargate permite ejecutarlos sin administrar servidores. |
| CloudWatch y CloudTrail | Ambos registran información | CloudWatch monitorea métricas y logs; CloudTrail registra acciones y eventos dentro de la cuenta. |
| Route 53 y CloudFront | Ambos participan en el acceso a sitios web | Route 53 administra DNS y dominios; CloudFront distribuye contenido desde ubicaciones cercanas al usuario. |

## 4. Causa del problema

La causa principal fue que AWS cuenta con una gran cantidad de servicios y varios de ellos se relacionan dentro de las mismas arquitecturas.

Esto puede generar confusión porque muchos servicios aparecen juntos en diagramas o flujos, aunque cada uno cumple una función específica.

Por ejemplo:

```text
Usuario → CloudFront → S3
```

En este flujo:

- CloudFront no almacena el sitio.
- S3 no funciona como CDN.
- S3 almacena los archivos estáticos.
- CloudFront distribuye esos archivos al usuario desde ubicaciones cercanas.

Otro ejemplo:

```text
Usuario → API Gateway → Lambda → DynamoDB
```

En este flujo:

- API Gateway expone la API.
- Lambda ejecuta la lógica.
- DynamoDB almacena los datos.
- IAM controla los permisos.
- CloudWatch registra logs y métricas.

## 5. Impacto del problema

El problema no afectó una configuración técnica, ya que no se desplegaron servicios reales en AWS.

El impacto principal fue a nivel de comprensión y organización de la información.

La dificultad podía provocar:

- Mezclar funciones de servicios distintos.
- Confundir servicios de almacenamiento con servicios de seguridad.
- Pensar que servicios complementarios cumplen la misma tarea.
- Documentar arquitecturas de forma poco clara.
- Elegir servicios incorrectos para un caso de uso.

## 6. Solución aplicada

Para resolver la confusión, se decidió organizar los servicios por categorías principales.

Las categorías utilizadas fueron:

- Cómputo.
- Almacenamiento.
- Bases de datos.
- Redes y CDN.
- Seguridad e identidad.
- Monitoreo.
- Serverless.
- Contenedores.
- Analítica.
- Inteligencia artificial.
- DevOps.

Esta clasificación permitió identificar mejor la función de cada servicio y evitar confundirlos entre sí.

## 7. Estrategia de organización utilizada

La documentación se dividió en archivos separados según el número de actividad.

```text
docs/
├── 01-exploracion-servicios-aws.md
├── 02-casos-uso-reales-aws.md
├── 03-servicios-arquitecturas-modernas-aws.md
├── 04-conceptos-flujos-comprendidos-aws.md
└── troubleshooting-cloud-aws.md
```

Esta organización permitió separar los temas y mantener la documentación clara.

## 8. Tablas comparativas utilizadas

Otra solución fue crear tablas comparativas entre servicios.

Estas tablas permitieron comparar:

- Categoría.
- Función principal.
- Casos de uso.
- Ventajas.
- Limitaciones.
- Ejemplo práctico.

Ejemplo de tabla comparativa:

| Servicio | Categoría | Función principal | Caso de uso |
|---|---|---|---|
| EC2 | Cómputo | Ejecutar servidores virtuales | Aplicaciones persistentes |
| Lambda | Serverless | Ejecutar funciones bajo demanda | Webhooks, eventos y APIs pequeñas |
| S3 | Almacenamiento | Guardar objetos y archivos | Sitios estáticos, imágenes y backups |
| IAM | Seguridad | Administrar permisos y accesos | Control de usuarios y roles |

## 9. Comparativas que ayudaron a resolver la dificultad

### 9.1 EC2 vs Lambda

| Aspecto | EC2 | Lambda |
|---|---|---|
| Tipo de servicio | Máquina virtual | Función serverless |
| Administración | Mayor administración | Menor administración |
| Uso recomendado | Aplicaciones persistentes | Eventos y tareas bajo demanda |
| Escalabilidad | Configurable con Auto Scaling | Automática |
| Costo | Puede generar costo constante | Pago por ejecución |

### 9.2 S3 vs IAM

| Aspecto | S3 | IAM |
|---|---|---|
| Categoría | Almacenamiento | Seguridad e identidad |
| Función | Guardar objetos y archivos | Controlar permisos |
| Recurso principal | Buckets y objetos | Usuarios, roles y políticas |
| Uso recomendado | Archivos, imágenes, backups | Accesos y permisos |
| Relación | Guarda recursos | Define quién puede acceder a ellos |

### 9.3 RDS vs DynamoDB

| Aspecto | RDS | DynamoDB |
|---|---|---|
| Tipo de base de datos | Relacional | NoSQL |
| Modelo de datos | Tablas relacionales | Clave-valor/documentos |
| Uso recomendado | Sistemas con SQL | Alto tráfico y baja latencia |
| Escalabilidad | Administrada, pero más estructurada | Muy escalable |
| Ejemplo | Inventario o usuarios | Sesiones o carritos de compra |

## 10. Flujos utilizados para aclarar conceptos

Los diagramas de flujo en texto ayudaron a entender la función de cada servicio.

### 10.1 Sitio web estático

```text
Usuario
   ↓
Route 53
   ↓
CloudFront
   ↓
S3
```

Función de cada servicio:

- Route 53 administra el dominio.
- CloudFront distribuye el contenido.
- S3 almacena los archivos del sitio.

### 10.2 API serverless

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

Función de cada servicio:

- API Gateway recibe solicitudes.
- Lambda ejecuta lógica.
- DynamoDB almacena datos.
- CloudWatch registra métricas y logs.

### 10.3 Aplicación tradicional en cloud

```text
Usuario
   ↓
Load Balancer
   ↓
EC2
   ↓
RDS
```

Función de cada servicio:

- Load Balancer distribuye tráfico.
- EC2 ejecuta la aplicación.
- RDS almacena datos relacionales.

## 11. Buenas prácticas aplicadas

Durante la fase se aplicaron las siguientes buenas prácticas:

- Clasificar servicios por categoría.
- Diferenciar servicios que trabajan juntos, pero cumplen funciones distintas.
- Utilizar tablas comparativas.
- Documentar casos de uso reales.
- Crear flujos de arquitectura en texto.
- Separar los documentos por actividad.
- No inventar errores técnicos que no ocurrieron.
- Aclarar que la dificultad fue de investigación y análisis.
- Relacionar cada servicio con un ejemplo práctico.

## 12. Prevención para futuras actividades

Para evitar confusiones en futuras investigaciones sobre servicios cloud, se recomienda:

1. Identificar primero la categoría del servicio.
2. Definir qué problema resuelve el servicio.
3. Compararlo con servicios similares.
4. Revisar en qué arquitecturas aparece.
5. Documentar su función con un ejemplo práctico.
6. Usar diagramas de flujo para visualizar relaciones.
7. Separar servicios principales de servicios complementarios.
8. Verificar información en documentación oficial.

## 13. Aprendizaje obtenido

El aprendizaje principal fue comprender que los servicios AWS deben analizarse según su función dentro de una arquitectura.

No basta con memorizar el nombre del servicio. Es necesario identificar:

- Qué problema resuelve.
- A qué categoría pertenece.
- Con qué servicios se relaciona.
- En qué casos conviene utilizarlo.
- Qué limitaciones tiene.
- Qué rol cumple dentro del flujo.

También se aprendió que servicios como IAM y CloudWatch son transversales porque aparecen en muchas arquitecturas aunque no sean el componente principal.

## 14. Conclusión

Durante esta fase no hubo errores técnicos de configuración, instalación o despliegue, ya que el trabajo fue principalmente de investigación y documentación.

La dificultad principal fue diferenciar servicios AWS con funciones similares o complementarias. Esta dificultad se resolvió organizando los servicios por categorías, elaborando tablas comparativas y documentando flujos de arquitectura.

Este troubleshooting demuestra que incluso en una fase de investigación pueden existir retos importantes relacionados con la comprensión, clasificación y análisis de conceptos técnicos.
