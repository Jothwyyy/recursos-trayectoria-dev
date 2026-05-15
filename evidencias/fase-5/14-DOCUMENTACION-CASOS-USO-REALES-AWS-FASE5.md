# 02 - Casos de uso reales con servicios AWS

## Actividad 2: Analizar casos de uso reales

---

## 1. Introducción

AWS ofrece servicios cloud que pueden combinarse para resolver diferentes necesidades dentro del desarrollo moderno. Estos servicios no se utilizan de forma aislada, sino como parte de arquitecturas que responden a casos de uso reales.

En esta actividad se analizan diferentes escenarios donde pueden aplicarse servicios de AWS, identificando qué servicios participan, qué función cumple cada uno y qué beneficios aporta la arquitectura.

Los casos seleccionados permiten comprender cómo AWS puede utilizarse para sitios estáticos, APIs serverless, aplicaciones empresariales, contenedores, almacenamiento de archivos y análisis de datos.

---

## 2. Objetivo de la actividad

El objetivo principal es analizar casos de uso reales donde se apliquen servicios de AWS.

Esta actividad permite:

- Comprender cómo se combinan los servicios AWS.
- Relacionar servicios cloud con necesidades reales.
- Identificar arquitecturas comunes en la nube.
- Analizar ventajas y consideraciones de cada caso.
- Documentar flujos técnicos de funcionamiento.
- Preparar una base para identificar servicios en arquitecturas modernas.

---

## 3. Caso de uso 1: Sitio web estático

Un sitio web estático es una aplicación compuesta principalmente por archivos HTML, CSS, JavaScript, imágenes y otros recursos estáticos.

Este tipo de sitio puede utilizarse para:

- Portafolios.
- Landing pages.
- Sitios informativos.
- Documentación.
- Blogs estáticos.
- Páginas de productos.

---

## 3.1 Arquitectura propuesta

```text
Usuario
   ↓
Amazon Route 53
   ↓
Amazon CloudFront
   ↓
Amazon S3
   ↓
Archivos HTML, CSS, JS e imágenes
```

---

## 3.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon S3 | Almacena los archivos estáticos del sitio. |
| Amazon CloudFront | Distribuye el contenido mediante CDN para reducir latencia. |
| Amazon Route 53 | Administra el dominio del sitio. |
| AWS IAM | Controla permisos de acceso al bucket y recursos. |
| AWS Certificate Manager | Puede administrar certificados SSL/TLS para HTTPS. |

---

## 3.3 Flujo de funcionamiento

1. El usuario escribe el dominio del sitio en el navegador.
2. Route 53 resuelve el dominio.
3. CloudFront entrega el contenido desde una ubicación cercana al usuario.
4. Si el archivo no está en caché, CloudFront lo solicita a S3.
5. S3 entrega los archivos estáticos.
6. El usuario visualiza el sitio.

---

## 3.4 Ventajas

- Bajo costo para sitios simples.
- Alta disponibilidad.
- Distribución rápida mediante CDN.
- No requiere administrar servidores.
- Escalable para muchas visitas.
- Buena opción para arquitecturas Jamstack.

---

## 3.5 Consideraciones

- No es ideal para lógica backend compleja por sí solo.
- Requiere configurar permisos correctamente.
- Para contenido dinámico se necesitan APIs externas o funciones adicionales.
- Es importante proteger el acceso al bucket de S3.

---

## 4. Caso de uso 2: API serverless

Una API serverless permite ejecutar lógica backend sin administrar servidores directamente.

Este tipo de arquitectura es útil para:

- Formularios.
- Webhooks.
- APIs pequeñas.
- Automatizaciones.
- Procesamiento de eventos.
- Aplicaciones con tráfico variable.

---

## 4.1 Arquitectura propuesta

```text
Usuario o Frontend
   ↓
Amazon API Gateway
   ↓
AWS Lambda
   ↓
Amazon DynamoDB
   ↓
Amazon CloudWatch
```

---

## 4.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon API Gateway | Expone endpoints HTTP para recibir solicitudes. |
| AWS Lambda | Ejecuta la lógica backend bajo demanda. |
| Amazon DynamoDB | Guarda datos de forma escalable. |
| Amazon CloudWatch | Registra logs, métricas y errores. |
| AWS IAM | Controla permisos entre API Gateway, Lambda y DynamoDB. |

---

## 4.3 Flujo de funcionamiento

1. El frontend o usuario realiza una solicitud HTTP.
2. API Gateway recibe la solicitud.
3. API Gateway invoca una función Lambda.
4. Lambda procesa la lógica solicitada.
5. Lambda consulta o guarda datos en DynamoDB.
6. CloudWatch registra logs y métricas.
7. La respuesta regresa al usuario o frontend.

---

## 4.4 Ventajas

- No requiere administrar servidores.
- Escala automáticamente.
- Pago por uso.
- Ideal para tráfico variable.
- Se integra bien con otros servicios AWS.
- Reduce la administración de infraestructura.

---

## 4.5 Consideraciones

- Lambda tiene límites de tiempo de ejecución.
- Requiere diseñar correctamente permisos IAM.
- Puede existir latencia inicial en algunos escenarios.
- DynamoDB requiere definir correctamente claves y patrones de consulta.

---

## 5. Caso de uso 3: Aplicación web empresarial tradicional

Una aplicación web empresarial tradicional puede requerir servidores, base de datos relacional, balanceo de carga y monitoreo.

Este tipo de arquitectura es útil para:

- Sistemas administrativos.
- Aplicaciones internas.
- ERPs.
- CRMs.
- Sistemas de inventario.
- Aplicaciones con base de datos SQL.

---

## 5.1 Arquitectura propuesta

```text
Usuario
   ↓
Amazon Route 53
   ↓
Elastic Load Balancer
   ↓
Amazon EC2
   ↓
Amazon RDS
   ↓
Amazon CloudWatch
```

---

## 5.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon Route 53 | Administra el dominio de la aplicación. |
| Elastic Load Balancer | Distribuye el tráfico entre instancias. |
| Amazon EC2 | Ejecuta la aplicación web o backend. |
| Amazon RDS | Administra la base de datos relacional. |
| Amazon VPC | Aísla los recursos dentro de una red privada. |
| AWS IAM | Controla permisos de acceso. |
| Amazon CloudWatch | Monitorea rendimiento, logs y métricas. |

---

## 5.3 Flujo de funcionamiento

1. El usuario accede al dominio de la aplicación.
2. Route 53 dirige la solicitud hacia el balanceador de carga.
3. El Load Balancer distribuye la solicitud a una instancia EC2 disponible.
4. La aplicación en EC2 procesa la solicitud.
5. EC2 consulta o actualiza datos en RDS.
6. La respuesta regresa al usuario.
7. CloudWatch registra métricas y eventos.

---

## 5.4 Ventajas

- Permite mayor control sobre el servidor.
- Es compatible con aplicaciones tradicionales.
- RDS reduce la administración de bases de datos.
- El balanceador mejora disponibilidad.
- Puede escalarse agregando más instancias EC2.

---

## 5.5 Consideraciones

- Requiere mayor administración que serverless.
- Es necesario configurar seguridad, red y actualizaciones.
- Puede generar costos constantes aunque haya poco tráfico.
- La arquitectura debe diseñarse para evitar puntos únicos de falla.

---

## 6. Caso de uso 4: Aplicación basada en contenedores

Los contenedores permiten empaquetar una aplicación con sus dependencias para ejecutarla de manera consistente en diferentes entornos.

Este caso es útil para:

- Microservicios.
- APIs.
- Aplicaciones distribuidas.
- Sistemas con varios módulos.
- Migración de aplicaciones modernas.

---

## 6.1 Arquitectura propuesta

```text
Desarrollador
   ↓
Imagen Docker
   ↓
Amazon ECR
   ↓
Amazon ECS / Amazon EKS / AWS Fargate
   ↓
Elastic Load Balancer
   ↓
Usuario
```

---

## 6.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon ECR | Almacena imágenes de contenedores. |
| Amazon ECS | Orquesta contenedores en AWS. |
| Amazon EKS | Ejecuta Kubernetes administrado. |
| AWS Fargate | Ejecuta contenedores sin administrar servidores. |
| Elastic Load Balancer | Distribuye tráfico hacia contenedores. |
| Amazon CloudWatch | Monitorea logs y métricas. |
| AWS IAM | Controla permisos entre servicios. |

---

## 6.3 Flujo de funcionamiento

1. El desarrollador crea una imagen Docker de la aplicación.
2. La imagen se sube a Amazon ECR.
3. ECS, EKS o Fargate ejecuta los contenedores.
4. El Load Balancer distribuye tráfico hacia los contenedores.
5. La aplicación responde al usuario.
6. CloudWatch registra logs y métricas.

---

## 6.4 Ventajas

- Facilita despliegues consistentes.
- Ayuda a trabajar con microservicios.
- Permite escalar servicios de forma independiente.
- Fargate reduce la administración de servidores.
- EKS permite usar Kubernetes en AWS.

---

## 6.5 Consideraciones

- Requiere conocimientos de Docker.
- Kubernetes puede ser complejo.
- Se necesita configurar redes, permisos y balanceadores.
- El monitoreo es importante para controlar errores y consumo.

---

## 7. Caso de uso 5: Almacenamiento de archivos de una aplicación

Muchas aplicaciones necesitan permitir que los usuarios suban archivos, imágenes, documentos o videos.

Este caso puede aplicarse en:

- Redes sociales.
- Portafolios.
- Sistemas escolares.
- Tiendas en línea.
- Aplicaciones con perfil de usuario.
- Plataformas de contenido.

---

## 7.1 Arquitectura propuesta

```text
Usuario
   ↓
Aplicación web
   ↓
Amazon S3
   ↓
AWS IAM / políticas de acceso
   ↓
Amazon CloudFront opcional
```

---

## 7.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon S3 | Guarda archivos subidos por usuarios. |
| AWS IAM | Controla permisos de acceso. |
| Amazon CloudFront | Distribuye archivos con menor latencia. |
| AWS KMS | Puede cifrar archivos sensibles. |
| Amazon CloudWatch | Puede monitorear actividad y eventos. |

---

## 7.3 Flujo de funcionamiento

1. El usuario sube un archivo desde la aplicación.
2. La aplicación valida el archivo.
3. El archivo se almacena en S3.
4. IAM controla los permisos de lectura o escritura.
5. Si se usa CloudFront, el archivo se distribuye mediante CDN.
6. El usuario o la aplicación puede consultar el archivo según permisos.

---

## 7.4 Ventajas

- Almacenamiento escalable.
- Buena durabilidad.
- Permite organizar archivos por buckets y carpetas.
- Puede integrarse con CloudFront.
- Permite configurar permisos detallados.
- Compatible con aplicaciones web modernas.

---

## 7.5 Consideraciones

- Se deben configurar políticas de acceso correctamente.
- No se deben dejar buckets públicos sin necesidad.
- Es recomendable usar cifrado para datos sensibles.
- Se debe controlar el tamaño y tipo de archivos permitidos.

---

## 8. Caso de uso 6: Análisis de datos

Las empresas pueden usar AWS para almacenar, procesar y analizar grandes volúmenes de datos.

Este caso es útil para:

- Reportes.
- Inteligencia de negocios.
- Análisis de ventas.
- Métricas de usuarios.
- Procesamiento de logs.
- Dashboards.

---

## 8.1 Arquitectura propuesta

```text
Fuentes de datos
   ↓
Amazon S3
   ↓
AWS Glue
   ↓
Amazon Athena / Amazon Redshift
   ↓
Amazon QuickSight
```

---

## 8.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon S3 | Almacena datos en bruto o procesados. |
| AWS Glue | Prepara, transforma y cataloga datos. |
| Amazon Athena | Consulta datos en S3 usando SQL. |
| Amazon Redshift | Analiza grandes volúmenes de datos en un data warehouse. |
| Amazon QuickSight | Crea dashboards y visualizaciones. |
| AWS IAM | Controla acceso a datos y servicios. |

---

## 8.3 Flujo de funcionamiento

1. Los datos llegan desde distintas fuentes.
2. S3 almacena los datos.
3. Glue prepara y transforma la información.
4. Athena o Redshift consulta los datos.
5. QuickSight muestra dashboards.
6. IAM controla el acceso a la información.

---

## 8.4 Ventajas

- Permite analizar grandes volúmenes de datos.
- S3 funciona como base de almacenamiento escalable.
- Athena permite consultar datos sin administrar servidores.
- Redshift es útil para análisis empresarial.
- QuickSight facilita visualización de información.

---

## 8.5 Consideraciones

- Se debe controlar el costo de consultas y almacenamiento.
- Es importante organizar los datos correctamente.
- La seguridad y permisos son fundamentales.
- El diseño depende del volumen y tipo de datos.

---

## 9. Caso de uso 7: Aplicación con autenticación y permisos

Muchas aplicaciones necesitan controlar usuarios, roles y permisos.

Este caso puede aplicarse en:

- Paneles administrativos.
- Aplicaciones empresariales.
- Sistemas internos.
- Plataformas educativas.
- Aplicaciones con diferentes niveles de acceso.

---

## 9.1 Arquitectura propuesta

```text
Usuario
   ↓
Aplicación web
   ↓
Amazon Cognito
   ↓
API Gateway / Backend
   ↓
IAM / Servicios AWS
```

---

## 9.2 Servicios utilizados

| Servicio | Función dentro del caso |
|---|---|
| Amazon Cognito | Administra registro, login y sesiones de usuarios. |
| AWS IAM | Controla permisos sobre servicios AWS. |
| API Gateway | Expone APIs protegidas. |
| AWS Lambda | Ejecuta lógica backend. |
| DynamoDB o RDS | Guarda datos de la aplicación. |

---

## 9.3 Flujo de funcionamiento

1. El usuario inicia sesión en la aplicación.
2. Cognito valida la identidad del usuario.
3. La aplicación obtiene credenciales o tokens.
4. El usuario accede a recursos permitidos.
5. API Gateway y Lambda procesan solicitudes.
6. IAM limita los permisos según configuración.

---

## 9.4 Ventajas

- Permite manejar autenticación de usuarios.
- Reduce la necesidad de crear un sistema de login desde cero.
- Se integra con APIs y servicios AWS.
- Permite control de roles y permisos.
- Mejora la seguridad de aplicaciones modernas.

---

## 9.5 Consideraciones

- Requiere configurar correctamente flujos de autenticación.
- Se deben proteger tokens y credenciales.
- Los permisos deben seguir el principio de mínimo privilegio.
- La configuración inicial puede ser compleja.

---

## 10. Comparativa de casos de uso

| Caso de uso | Servicios principales | Tipo de arquitectura |
|---|---|---|
| Sitio web estático | S3, CloudFront, Route 53, IAM | Jamstack / estática |
| API serverless | API Gateway, Lambda, DynamoDB, CloudWatch | Serverless |
| Aplicación empresarial | EC2, RDS, Load Balancer, VPC | Tradicional en cloud |
| Aplicación con contenedores | ECR, ECS, EKS, Fargate | Contenedores / microservicios |
| Almacenamiento de archivos | S3, IAM, CloudFront, KMS | Almacenamiento cloud |
| Análisis de datos | S3, Glue, Athena, Redshift, QuickSight | Analítica |
| Autenticación y permisos | Cognito, IAM, API Gateway, Lambda | Seguridad / identidad |

---

## 11. Servicios más repetidos en los casos analizados

Durante el análisis se observó que algunos servicios aparecen en varios casos de uso.

| Servicio | Motivo por el que aparece frecuentemente |
|---|---|
| IAM | Controla permisos y accesos en casi cualquier arquitectura. |
| CloudWatch | Permite monitorear aplicaciones y servicios. |
| S3 | Es útil para archivos, sitios estáticos, backups y datos. |
| Lambda | Permite ejecutar lógica sin servidores. |
| API Gateway | Expone APIs para frontend o clientes externos. |
| DynamoDB | Se usa en arquitecturas serverless y de alto tráfico. |
| RDS | Se usa en aplicaciones tradicionales con SQL. |
| CloudFront | Mejora velocidad de entrega global. |

---

## 12. Relación con arquitecturas modernas

Los casos de uso analizados muestran que AWS puede adaptarse a diferentes arquitecturas modernas.

### 12.1 Arquitectura Jamstack

Caso relacionado:

- Sitio web estático con S3 y CloudFront.

Características:

- Frontend preconstruido.
- Entrega mediante CDN.
- Bajo mantenimiento.
- Alta velocidad.

### 12.2 Arquitectura serverless

Caso relacionado:

- API serverless con API Gateway, Lambda y DynamoDB.

Características:

- No se administran servidores.
- Escalado automático.
- Pago por uso.
- Ideal para eventos y APIs pequeñas.

### 12.3 Arquitectura tradicional en la nube

Caso relacionado:

- Aplicación empresarial con EC2 y RDS.

Características:

- Mayor control.
- Uso de servidores virtuales.
- Compatible con aplicaciones existentes.
- Requiere más administración.

### 12.4 Arquitectura basada en contenedores

Caso relacionado:

- Aplicación con ECS, EKS, Fargate y ECR.

Características:

- Aplicaciones empaquetadas.
- Escalado por servicio.
- Útil para microservicios.
- Mayor flexibilidad.

---

## 13. Aprendizajes obtenidos

El análisis de casos de uso permitió comprender que los servicios AWS se combinan según las necesidades del proyecto.

No existe un único servicio que resuelva todos los problemas. Cada servicio cumple una función específica dentro de una arquitectura.

Los aprendizajes principales fueron:

- S3 y CloudFront son útiles para sitios estáticos.
- API Gateway, Lambda y DynamoDB forman una arquitectura serverless común.
- EC2 y RDS se usan en aplicaciones tradicionales migradas a la nube.
- ECS, EKS y Fargate son útiles para aplicaciones en contenedores.
- IAM es esencial para controlar permisos.
- CloudWatch es importante para monitorear cualquier arquitectura.
- La elección de servicios depende del tipo de aplicación, nivel de tráfico, presupuesto y necesidad de administración.

---

## 14. Evidencias sugeridas

Para comprobar esta actividad se pueden incluir las siguientes evidencias:

- Captura de la página oficial de AWS S3.
- Captura de la página oficial de AWS Lambda.
- Captura de la página oficial de Amazon EC2.
- Captura de la página oficial de API Gateway.
- Captura de una tabla comparativa hecha en NotebookLM.
- Captura de un diagrama de arquitectura serverless.
- Captura de un diagrama de sitio estático en AWS.
- Captura del archivo Markdown dentro de la carpeta `docs/`.
- Captura del commit donde se agrega este documento.

---

## 15. Conclusión

Los casos de uso analizados muestran cómo AWS puede utilizarse para construir diferentes tipos de soluciones cloud.

Un sitio estático puede apoyarse en S3 y CloudFront. Una API moderna puede construirse con API Gateway, Lambda y DynamoDB. Una aplicación empresarial tradicional puede usar EC2 y RDS. Una arquitectura basada en contenedores puede utilizar ECS, EKS, Fargate y ECR.

También se identificó que servicios como IAM y CloudWatch son transversales, porque participan en la seguridad y monitoreo de muchas arquitecturas.

Esta actividad permitió comprender que el diseño cloud depende de seleccionar correctamente los servicios según el problema que se desea resolver.

---

## 16. Referencias consultadas

- AWS Products: https://aws.amazon.com/products/
- AWS Architecture Center: https://aws.amazon.com/architecture/
- AWS Serverless: https://aws.amazon.com/serverless/
- Amazon S3: https://aws.amazon.com/s3/
- AWS Lambda: https://aws.amazon.com/lambda/
- Amazon EC2: https://aws.amazon.com/ec2/
- Amazon DynamoDB: https://aws.amazon.com/dynamodb/
- Amazon RDS: https://aws.amazon.com/rds/
- Amazon ECS: https://aws.amazon.com/ecs/
- Amazon EKS: https://aws.amazon.com/eks/
- Amazon CloudFront: https://aws.amazon.com/cloudfront/
