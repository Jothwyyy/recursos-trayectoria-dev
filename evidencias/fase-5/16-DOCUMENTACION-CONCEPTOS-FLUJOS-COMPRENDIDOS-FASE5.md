# 04 - Conceptos y flujos comprendidos en AWS

## Actividad 4: Documentar conceptos y flujos comprendidos

---

## 1. Introducción

Después de explorar servicios principales de AWS, analizar casos de uso reales e identificar servicios dentro de arquitecturas modernas, es importante documentar los conceptos y flujos comprendidos.

Esta actividad tiene como propósito reunir los aprendizajes técnicos más importantes sobre cloud computing, servicios AWS, arquitecturas modernas, flujos de datos, seguridad, monitoreo, despliegue y escalabilidad.

Documentar estos conceptos permite demostrar comprensión del funcionamiento general de una arquitectura cloud y cómo los servicios AWS se conectan entre sí para construir soluciones reales.

---

## 2. Objetivo de la actividad

El objetivo principal es documentar los conceptos y flujos comprendidos durante la investigación de AWS.

Esta actividad permite:

- Explicar conceptos básicos de cloud computing.
- Comprender la función de servicios AWS dentro de una arquitectura.
- Documentar flujos técnicos de funcionamiento.
- Relacionar servicios con casos de uso reales.
- Identificar buenas prácticas de seguridad, monitoreo y escalabilidad.
- Consolidar el aprendizaje de las actividades anteriores.

---

## 3. Concepto de Cloud Computing

Cloud Computing, o computación en la nube, consiste en utilizar recursos tecnológicos mediante internet sin necesidad de comprar o administrar infraestructura física directamente.

En lugar de mantener servidores propios, las organizaciones pueden usar servicios cloud para ejecutar aplicaciones, almacenar datos, crear bases de datos, distribuir contenido, proteger recursos y automatizar procesos.

### Características principales

- Recursos bajo demanda.
- Pago por uso.
- Escalabilidad.
- Alta disponibilidad.
- Acceso mediante internet.
- Servicios administrados.
- Automatización.
- Reducción de infraestructura física.

---

## 4. Modelos de servicio cloud

Los servicios cloud pueden clasificarse según el nivel de administración que ofrece el proveedor.

| Modelo | Significado | Descripción | Ejemplo en AWS |
|---|---|---|---|
| IaaS | Infraestructura como servicio | El usuario administra servidores virtuales, sistema operativo y aplicaciones. | Amazon EC2 |
| PaaS | Plataforma como servicio | El proveedor administra gran parte de la infraestructura y el usuario se enfoca en la aplicación. | AWS Elastic Beanstalk |
| SaaS | Software como servicio | El usuario consume una aplicación lista para usar. | Amazon WorkMail |
| FaaS | Función como servicio | El usuario ejecuta funciones sin administrar servidores. | AWS Lambda |
| BaaS | Backend como servicio | Servicios backend listos para integrarse con aplicaciones. | AWS Amplify, Cognito, AppSync |

---

## 5. Conceptos fundamentales comprendidos

### 5.1 Escalabilidad

La escalabilidad es la capacidad de una aplicación para aumentar o disminuir recursos según la demanda.

Existen dos tipos principales:

| Tipo | Descripción | Ejemplo |
|---|---|---|
| Escalabilidad vertical | Aumentar recursos de un servidor, como CPU o RAM. | Instancia EC2 más grande |
| Escalabilidad horizontal | Agregar más servidores o instancias. | Varias instancias EC2 con Auto Scaling |

---

### 5.2 Alta disponibilidad

La alta disponibilidad busca que una aplicación continúe funcionando aunque ocurra una falla.

Se logra mediante:

- Múltiples zonas de disponibilidad.
- Balanceadores de carga.
- Réplicas de bases de datos.
- Monitoreo.
- Recuperación ante fallos.
- Arquitecturas distribuidas.

---

### 5.3 Seguridad cloud

La seguridad en la nube consiste en proteger recursos, datos, accesos, aplicaciones y comunicaciones.

Servicios relacionados:

- AWS IAM.
- AWS KMS.
- AWS WAF.
- AWS Shield.
- AWS CloudTrail.
- Amazon VPC.

Buenas prácticas:

- Aplicar mínimo privilegio.
- No compartir claves.
- Usar roles en lugar de credenciales fijas.
- Cifrar datos sensibles.
- Registrar actividad.
- Revisar permisos periódicamente.

---

### 5.4 Monitoreo y observabilidad

El monitoreo permite revisar el estado de aplicaciones y servicios.

Servicios relacionados:

- Amazon CloudWatch.
- AWS CloudTrail.
- AWS X-Ray.

Permite observar:

- Errores.
- Logs.
- Métricas.
- Uso de CPU.
- Latencia.
- Solicitudes.
- Eventos de seguridad.

---

### 5.5 Despliegue automático

El despliegue automático consiste en publicar cambios mediante procesos automatizados.

Un flujo común es:

```text
Commit
   ↓
Push al repositorio
   ↓
Pipeline CI/CD
   ↓
Build
   ↓
Pruebas
   ↓
Deploy
```

Servicios relacionados:

- AWS CodePipeline.
- AWS CodeBuild.
- AWS CodeDeploy.
- GitHub Actions.
- AWS Amplify.

---

## 6. Flujo general de una aplicación web en AWS

Una aplicación web básica puede utilizar diferentes servicios para recibir solicitudes, procesarlas y devolver una respuesta.

```text
Usuario
   ↓
Route 53
   ↓
CloudFront
   ↓
Load Balancer / API Gateway
   ↓
EC2 / Lambda / ECS
   ↓
RDS / DynamoDB / S3
   ↓
CloudWatch
```

### Explicación del flujo

1. El usuario accede a un dominio.
2. Route 53 resuelve el nombre del dominio.
3. CloudFront distribuye contenido o redirige la solicitud.
4. Un balanceador o API Gateway recibe la solicitud.
5. EC2, Lambda o ECS ejecuta la lógica.
6. La aplicación consulta datos en RDS, DynamoDB o S3.
7. CloudWatch registra métricas y logs.
8. La respuesta vuelve al usuario.

---

## 7. Flujo de sitio estático

Un sitio estático puede alojarse usando S3 y distribuirse con CloudFront.

```text
Usuario
   ↓
Route 53
   ↓
CloudFront
   ↓
Amazon S3
   ↓
HTML, CSS, JavaScript e imágenes
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| Route 53 | Administra el dominio. |
| CloudFront | Distribuye el contenido globalmente. |
| S3 | Almacena archivos estáticos. |
| IAM | Controla permisos. |
| Certificate Manager | Permite usar HTTPS. |

### Concepto comprendido

Este flujo demuestra cómo AWS puede servir sitios sin necesidad de administrar servidores tradicionales.

---

## 8. Flujo de API serverless

Una API serverless utiliza servicios administrados para recibir solicitudes, ejecutar lógica y guardar datos.

```text
Cliente o frontend
      ↓
API Gateway
      ↓
AWS Lambda
      ↓
DynamoDB
      ↓
CloudWatch
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| API Gateway | Expone endpoints HTTP. |
| Lambda | Ejecuta lógica backend. |
| DynamoDB | Almacena datos NoSQL. |
| CloudWatch | Registra logs y métricas. |
| IAM | Controla permisos entre servicios. |

### Concepto comprendido

Este flujo demuestra cómo construir backend sin administrar servidores, usando funciones bajo demanda y bases de datos administradas.

---

## 9. Flujo de aplicación tradicional en cloud

Una aplicación tradicional puede migrarse a AWS usando servidores virtuales y bases de datos administradas.

```text
Usuario
   ↓
Route 53
   ↓
Elastic Load Balancer
   ↓
Amazon EC2
   ↓
Amazon RDS
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| Route 53 | Administra el dominio. |
| Elastic Load Balancer | Distribuye tráfico entre instancias. |
| EC2 | Ejecuta la aplicación. |
| RDS | Administra la base de datos relacional. |
| VPC | Aísla los recursos de red. |
| CloudWatch | Monitorea recursos. |
| IAM | Controla permisos. |

### Concepto comprendido

Este flujo demuestra cómo una arquitectura tradicional puede trasladarse a la nube manteniendo control sobre servidores, pero aprovechando servicios administrados.

---

## 10. Flujo de aplicación con contenedores

Los contenedores permiten empaquetar aplicaciones y ejecutarlas de forma consistente.

```text
Desarrollador
   ↓
Imagen Docker
   ↓
Amazon ECR
   ↓
ECS / EKS / Fargate
   ↓
Load Balancer
   ↓
Usuario
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| Amazon ECR | Guarda imágenes Docker. |
| Amazon ECS | Ejecuta contenedores en AWS. |
| Amazon EKS | Ejecuta Kubernetes administrado. |
| AWS Fargate | Ejecuta contenedores sin administrar servidores. |
| Load Balancer | Distribuye tráfico. |
| CloudWatch | Registra logs y métricas. |
| IAM | Controla permisos. |

### Concepto comprendido

Este flujo demuestra cómo AWS permite ejecutar aplicaciones modernas basadas en contenedores, útiles para microservicios y sistemas distribuidos.

---

## 11. Flujo de almacenamiento de archivos

Muchas aplicaciones necesitan permitir que usuarios suban y consulten archivos.

```text
Usuario
   ↓
Aplicación web
   ↓
Amazon S3
   ↓
IAM / Políticas de acceso
   ↓
CloudFront opcional
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| S3 | Guarda archivos y objetos. |
| IAM | Controla acceso a los archivos. |
| KMS | Cifra datos sensibles. |
| CloudFront | Distribuye archivos globalmente. |
| CloudWatch | Puede registrar métricas y eventos. |

### Concepto comprendido

Este flujo demuestra que S3 puede funcionar como almacenamiento central para imágenes, documentos, videos, respaldos o recursos estáticos.

---

## 12. Flujo de análisis de datos

AWS también permite construir flujos para análisis de información.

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

### Servicios involucrados

| Servicio | Función |
|---|---|
| S3 | Almacena datos en bruto o procesados. |
| Glue | Transforma, prepara y cataloga datos. |
| Athena | Consulta datos en S3 usando SQL. |
| Redshift | Analiza grandes volúmenes de datos. |
| QuickSight | Genera dashboards y visualizaciones. |
| IAM | Controla acceso a los datos. |
| KMS | Cifra información sensible. |

### Concepto comprendido

Este flujo muestra cómo AWS puede utilizarse para almacenar, procesar y visualizar datos en arquitecturas de analítica.

---

## 13. Flujo orientado a eventos

Una arquitectura orientada a eventos permite que servicios reaccionen automáticamente cuando ocurre una acción.

```text
Evento
   ↓
EventBridge / SNS / SQS
   ↓
Lambda
   ↓
Acción automática
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| EventBridge | Enruta eventos entre servicios. |
| SNS | Publica mensajes a suscriptores. |
| SQS | Administra colas de mensajes. |
| Lambda | Procesa eventos. |
| Step Functions | Orquesta flujos complejos. |
| CloudWatch | Monitorea eventos y ejecuciones. |

### Concepto comprendido

Este flujo demuestra cómo los servicios pueden comunicarse de forma desacoplada, reduciendo dependencias directas entre componentes.

---

## 14. Flujo de seguridad y permisos

La seguridad en AWS se basa en controlar identidades, permisos y accesos.

```text
Usuario / Servicio
      ↓
IAM
      ↓
Políticas y roles
      ↓
Acceso permitido o denegado
      ↓
Recurso AWS
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| IAM | Administra usuarios, roles y permisos. |
| KMS | Cifra datos y administra claves. |
| CloudTrail | Registra acciones realizadas. |
| WAF | Protege aplicaciones web. |
| Shield | Protege contra ataques DDoS. |

### Concepto comprendido

Este flujo demuestra que ningún servicio debe acceder a recursos sin permisos adecuados. IAM es fundamental para aplicar seguridad en cualquier arquitectura AWS.

---

## 15. Flujo de monitoreo

El monitoreo permite observar el comportamiento de recursos y aplicaciones.

```text
Servicio AWS
   ↓
Métricas y logs
   ↓
CloudWatch
   ↓
Alarmas / Dashboard
   ↓
Acción correctiva
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| CloudWatch | Recibe métricas y logs. |
| CloudTrail | Registra acciones de usuarios y servicios. |
| X-Ray | Permite rastrear solicitudes distribuidas. |
| SNS | Puede enviar alertas. |

### Concepto comprendido

Este flujo permite detectar errores, medir rendimiento y responder a problemas antes de que afecten gravemente a los usuarios.

---

## 16. Flujo de CI/CD en AWS

CI/CD permite automatizar la entrega de software.

```text
Desarrollador
   ↓
Repositorio
   ↓
CodePipeline
   ↓
CodeBuild
   ↓
Pruebas y build
   ↓
CodeDeploy
   ↓
Aplicación publicada
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| CodePipeline | Orquesta el pipeline. |
| CodeBuild | Compila y prueba el código. |
| CodeDeploy | Automatiza el despliegue. |
| CloudFormation | Crea infraestructura como código. |
| CDK | Define infraestructura usando lenguajes de programación. |

### Concepto comprendido

Este flujo muestra cómo los cambios de código pueden probarse y desplegarse automáticamente, reduciendo errores manuales.

---

## 17. Relación entre conceptos y servicios

| Concepto | Servicios AWS relacionados |
|---|---|
| Cómputo | EC2, Lambda, ECS, EKS, Fargate |
| Almacenamiento | S3, EBS, EFS, Glacier |
| Base de datos | RDS, Aurora, DynamoDB, Redshift |
| Seguridad | IAM, KMS, WAF, Shield, CloudTrail |
| Redes | VPC, Route 53, CloudFront, Load Balancer |
| Serverless | Lambda, API Gateway, DynamoDB, EventBridge |
| Contenedores | ECS, EKS, Fargate, ECR |
| Monitoreo | CloudWatch, CloudTrail, X-Ray |
| DevOps | CodePipeline, CodeBuild, CodeDeploy, CloudFormation |
| Analítica | S3, Glue, Athena, Redshift, QuickSight |

---

## 18. Comparación de flujos comprendidos

| Flujo | Servicios principales | Tipo de arquitectura |
|---|---|---|
| Sitio estático | S3, CloudFront, Route 53 | Jamstack / estática |
| API serverless | API Gateway, Lambda, DynamoDB | Serverless |
| App tradicional | EC2, RDS, Load Balancer | Tradicional en cloud |
| Contenedores | ECR, ECS, EKS, Fargate | Contenedores / microservicios |
| Archivos | S3, IAM, KMS, CloudFront | Almacenamiento cloud |
| Analítica | S3, Glue, Athena, Redshift | Data analytics |
| Eventos | EventBridge, SNS, SQS, Lambda | Event-driven architecture |
| CI/CD | CodePipeline, CodeBuild, CodeDeploy | DevOps |

---

## 19. Buenas prácticas comprendidas

Durante la documentación de conceptos y flujos se identificaron las siguientes buenas prácticas:

- Aplicar el principio de mínimo privilegio con IAM.
- Usar CloudWatch para monitorear recursos.
- Usar CloudTrail para auditoría.
- Cifrar datos sensibles con KMS.
- Distribuir contenido con CloudFront cuando se requiera baja latencia.
- Usar S3 para archivos estáticos y objetos.
- Usar Lambda para funciones bajo demanda.
- Usar RDS cuando se requiere una base relacional.
- Usar DynamoDB para alto tráfico y datos NoSQL.
- Usar Load Balancer para distribuir tráfico.
- Usar Auto Scaling para ajustar capacidad.
- Automatizar despliegues mediante CI/CD.
- Diseñar arquitecturas con tolerancia a fallos.
- Separar responsabilidades entre servicios.
- Documentar los flujos de arquitectura.

---

## 20. Aplicación en un proyecto escolar

Los conceptos comprendidos pueden aplicarse en un proyecto escolar documentando una arquitectura simple.

### Ejemplo de proyecto: portafolio web

```text
Usuario
   ↓
CloudFront
   ↓
S3
   ↓
Archivos HTML, CSS y JavaScript
```

Servicios usados:

- S3 para almacenar archivos del sitio.
- CloudFront para distribuir el contenido.
- Route 53 para dominio.
- IAM para permisos.

### Ejemplo de proyecto: formulario de contacto

```text
Usuario
   ↓
Frontend
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```

Servicios usados:

- API Gateway para recibir la solicitud.
- Lambda para procesar el formulario.
- DynamoDB para guardar los datos.
- CloudWatch para logs.
- IAM para permisos.

---

## 21. Evidencias sugeridas

Para comprobar esta actividad se pueden incluir:

- Captura del archivo Markdown dentro de `docs/`.
- Captura de diagramas de flujos.
- Captura de la documentación oficial de AWS.
- Captura de tablas comparativas.
- Captura del repositorio en GitHub.
- Captura del commit donde se agregó este archivo.
- Captura de infografías o resúmenes generados en NotebookLM.

---

## 22. Aprendizajes obtenidos

Esta actividad permitió consolidar el conocimiento adquirido durante la exploración de AWS.

Los aprendizajes principales fueron:

- AWS organiza sus servicios por categorías especializadas.
- Una arquitectura cloud combina varios servicios, no depende de uno solo.
- IAM es fundamental para la seguridad.
- CloudWatch permite monitorear recursos y aplicaciones.
- S3 es útil para archivos, objetos y sitios estáticos.
- Lambda y API Gateway son claves en arquitecturas serverless.
- EC2 y RDS son comunes en aplicaciones tradicionales.
- ECS, EKS y Fargate se relacionan con contenedores.
- CloudFront mejora la distribución de contenido.
- Los flujos ayudan a comprender cómo viajan las solicitudes y datos.

---

## 23. Conclusión

Documentar conceptos y flujos comprendidos permitió integrar los aprendizajes de las actividades anteriores.

Se comprendió que AWS funciona como un ecosistema de servicios que pueden combinarse para crear soluciones cloud modernas. Cada servicio cumple una función específica dentro de la arquitectura, como ejecutar código, almacenar datos, proteger recursos, monitorear aplicaciones o distribuir contenido.

Los flujos documentados ayudan a visualizar cómo interactúan los servicios y permiten comprender mejor arquitecturas como Jamstack, serverless, tradicional en cloud, contenedores, eventos, analítica y CI/CD.

Esta documentación sirve como cierre de las actividades prácticas, ya que resume los conceptos principales y demuestra comprensión sobre el funcionamiento general de AWS en el desarrollo moderno.

---

## 24. Referencias consultadas

- AWS Products: https://aws.amazon.com/products/
- AWS Architecture Center: https://aws.amazon.com/architecture/
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS Serverless: https://aws.amazon.com/serverless/
- AWS Lambda: https://aws.amazon.com/lambda/
- Amazon S3: https://aws.amazon.com/s3/
- Amazon EC2: https://aws.amazon.com/ec2/
- Amazon RDS: https://aws.amazon.com/rds/
- Amazon DynamoDB: https://aws.amazon.com/dynamodb/
- Amazon CloudFront: https://aws.amazon.com/cloudfront/
- AWS IAM: https://aws.amazon.com/iam/
- Amazon CloudWatch: https://aws.amazon.com/cloudwatch/
