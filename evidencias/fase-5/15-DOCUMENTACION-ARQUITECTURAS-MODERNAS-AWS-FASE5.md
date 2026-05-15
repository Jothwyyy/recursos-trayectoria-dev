# 03 - Servicios AWS utilizados en arquitecturas modernas

## Actividad 3: Identificar servicios utilizados en arquitecturas modernas

---

## 1. Introducción

Las arquitecturas modernas en la nube se construyen combinando diferentes servicios especializados. En AWS, cada servicio cumple una función específica dentro de la arquitectura: ejecutar código, almacenar datos, distribuir contenido, administrar permisos, monitorear recursos o automatizar procesos.

Esta actividad tiene como propósito identificar qué servicios de AWS se utilizan en diferentes tipos de arquitecturas modernas, como serverless, Jamstack, microservicios, contenedores, aplicaciones tradicionales en la nube, analítica de datos y arquitecturas con alta disponibilidad.

---

## 2. Objetivo de la actividad

El objetivo principal es reconocer los servicios AWS que forman parte de arquitecturas modernas y comprender el rol de cada uno.

Esta actividad permite:

- Identificar servicios AWS por tipo de arquitectura.
- Comprender cómo se conectan los servicios dentro de un flujo.
- Relacionar servicios con necesidades reales de desarrollo.
- Diferenciar arquitecturas tradicionales, serverless, Jamstack y basadas en contenedores.
- Documentar patrones comunes utilizados en la nube.
- Comprender la importancia de servicios transversales como IAM y CloudWatch.

---

## 3. ¿Qué es una arquitectura moderna en la nube?

Una arquitectura moderna en la nube es una forma de diseñar aplicaciones utilizando servicios administrados, escalables, automatizados y distribuidos.

Estas arquitecturas buscan mejorar:

- Escalabilidad.
- Disponibilidad.
- Seguridad.
- Rendimiento.
- Automatización.
- Reducción de administración manual.
- Facilidad de despliegue.
- Resiliencia ante fallos.

En lugar de depender de un solo servidor, las arquitecturas modernas combinan múltiples servicios especializados.

---

## 4. Servicios transversales en arquitecturas AWS

Antes de analizar arquitecturas específicas, es importante identificar servicios que aparecen en muchos escenarios.

| Servicio | Función transversal |
|---|---|
| AWS IAM | Controla usuarios, roles, políticas y permisos. |
| Amazon CloudWatch | Monitorea métricas, logs y alarmas. |
| Amazon VPC | Proporciona red privada para recursos cloud. |
| AWS CloudTrail | Registra actividad y eventos dentro de la cuenta. |
| AWS KMS | Administra claves de cifrado. |
| Amazon Route 53 | Administra dominios y DNS. |
| AWS Certificate Manager | Administra certificados SSL/TLS. |

Estos servicios no siempre son el centro de la arquitectura, pero son necesarios para seguridad, monitoreo, conectividad y operación.

---

## 5. Arquitectura serverless

La arquitectura serverless permite ejecutar aplicaciones sin administrar servidores directamente. El proveedor cloud se encarga de la infraestructura, escalado y disponibilidad.

### 5.1 Flujo general

```text
Usuario o cliente
      ↓
Amazon API Gateway
      ↓
AWS Lambda
      ↓
Amazon DynamoDB
      ↓
Amazon CloudWatch
```

### 5.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon API Gateway | Expone endpoints HTTP para el frontend o clientes externos. |
| AWS Lambda | Ejecuta la lógica de negocio bajo demanda. |
| Amazon DynamoDB | Almacena datos NoSQL de forma escalable. |
| Amazon S3 | Puede almacenar archivos o recursos estáticos. |
| Amazon CloudWatch | Registra logs, métricas y errores. |
| AWS IAM | Controla permisos entre servicios. |
| Amazon EventBridge | Permite trabajar con eventos entre servicios. |
| AWS Step Functions | Orquesta procesos compuestos por varios pasos. |

### 5.3 Casos de uso

- APIs pequeñas.
- Formularios de contacto.
- Webhooks.
- Procesamiento de archivos.
- Automatización de tareas.
- Aplicaciones con tráfico variable.
- Backends para aplicaciones web o móviles.

### 5.4 Ventajas

- No requiere administrar servidores.
- Escala automáticamente.
- Pago por uso.
- Reduce administración de infraestructura.
- Se integra fácilmente con otros servicios AWS.

### 5.5 Consideraciones

- Lambda tiene límites de tiempo y recursos.
- Requiere buen diseño de permisos IAM.
- La observabilidad es importante.
- La arquitectura puede volverse compleja si hay muchas funciones.

---

## 6. Arquitectura Jamstack o sitio estático moderno

Jamstack se basa en JavaScript, APIs y Markup. En AWS, puede implementarse utilizando S3, CloudFront y servicios complementarios.

### 6.1 Flujo general

```text
Usuario
   ↓
Amazon Route 53
   ↓
Amazon CloudFront
   ↓
Amazon S3
   ↓
Archivos HTML, CSS, JavaScript e imágenes
```

Si se requiere funcionalidad dinámica:

```text
Frontend estático
      ↓
Amazon API Gateway
      ↓
AWS Lambda
      ↓
DynamoDB / RDS / Servicios externos
```

### 6.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon S3 | Almacena archivos estáticos del sitio. |
| Amazon CloudFront | Distribuye el contenido mediante CDN. |
| Amazon Route 53 | Administra el dominio. |
| AWS Certificate Manager | Permite usar HTTPS con certificados. |
| AWS IAM | Controla permisos de acceso a buckets y servicios. |
| API Gateway | Expone APIs si el sitio necesita datos dinámicos. |
| AWS Lambda | Ejecuta lógica backend opcional. |
| DynamoDB | Puede almacenar datos dinámicos. |

### 6.3 Casos de uso

- Portafolios.
- Blogs.
- Landing pages.
- Documentación.
- Sitios empresariales.
- Catálogos estáticos.
- Sitios con contenido preconstruido.

### 6.4 Ventajas

- Alto rendimiento.
- Bajo costo.
- Menor administración de servidores.
- Buena seguridad.
- Escalabilidad mediante CDN.
- Ideal para sitios de contenido.

### 6.5 Consideraciones

- No es suficiente para aplicaciones con lógica compleja si no se agregan APIs.
- Se deben configurar correctamente permisos de S3.
- La invalidación de caché en CloudFront debe manejarse con cuidado.
- Para datos dinámicos se requiere integrar backend externo o serverless.

---

## 7. Arquitectura tradicional en la nube

Una arquitectura tradicional en la nube utiliza servidores virtuales, bases de datos administradas, redes privadas y balanceadores de carga.

### 7.1 Flujo general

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
```

### 7.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon EC2 | Ejecuta la aplicación o backend. |
| Amazon RDS | Administra la base de datos relacional. |
| Elastic Load Balancer | Distribuye tráfico entre instancias. |
| Auto Scaling | Ajusta la cantidad de instancias según demanda. |
| Amazon VPC | Aísla los recursos en una red privada. |
| Amazon Route 53 | Administra dominio y resolución DNS. |
| Amazon CloudWatch | Monitorea la aplicación. |
| AWS IAM | Controla permisos. |

### 7.3 Casos de uso

- Aplicaciones empresariales.
- Sistemas administrativos.
- Migración de aplicaciones existentes.
- Aplicaciones monolíticas en la nube.
- Sistemas con bases de datos relacionales.
- Plataformas internas.

### 7.4 Ventajas

- Alto control sobre servidores.
- Compatible con aplicaciones existentes.
- Buen soporte para bases de datos SQL.
- Escalable mediante Auto Scaling.
- Flexible para configuraciones personalizadas.

### 7.5 Consideraciones

- Requiere administrar servidores.
- Puede generar costos constantes.
- Es necesario aplicar parches y mantenimiento.
- La seguridad de red debe configurarse correctamente.
- Puede ser menos eficiente que serverless para cargas variables.

---

## 8. Arquitectura basada en contenedores

Las arquitecturas basadas en contenedores permiten ejecutar aplicaciones empaquetadas con sus dependencias.

### 8.1 Flujo general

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

### 8.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon ECR | Almacena imágenes de contenedores. |
| Amazon ECS | Orquesta contenedores de forma administrada. |
| Amazon EKS | Ejecuta Kubernetes administrado. |
| AWS Fargate | Ejecuta contenedores sin administrar servidores. |
| Elastic Load Balancer | Distribuye tráfico a contenedores. |
| Amazon CloudWatch | Monitorea logs y métricas. |
| AWS IAM | Controla permisos. |
| Amazon VPC | Proporciona red privada para los servicios. |

### 8.3 Casos de uso

- Microservicios.
- APIs contenerizadas.
- Aplicaciones distribuidas.
- Plataformas empresariales.
- Migración de aplicaciones Docker.
- Sistemas que requieren portabilidad.

### 8.4 Ventajas

- Consistencia entre entornos.
- Escalabilidad por servicio.
- Facilita microservicios.
- Mayor portabilidad.
- Fargate reduce administración de servidores.
- EKS permite usar Kubernetes.

### 8.5 Consideraciones

- Requiere conocimientos de Docker.
- Kubernetes puede ser complejo.
- Se deben configurar redes, permisos y balanceadores.
- Es importante monitorear consumo de recursos.
- Puede requerir pipelines CI/CD más elaborados.

---

## 9. Arquitectura de microservicios

Los microservicios dividen una aplicación en servicios pequeños e independientes. En AWS, pueden implementarse con contenedores, serverless o una combinación de ambos.

### 9.1 Flujo general

```text
Usuario
   ↓
API Gateway / Load Balancer
   ↓
Servicio de usuarios
Servicio de pagos
Servicio de inventario
Servicio de notificaciones
   ↓
Bases de datos independientes
```

### 9.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| API Gateway | Expone APIs para microservicios. |
| Lambda | Ejecuta microservicios serverless. |
| ECS / EKS / Fargate | Ejecuta microservicios en contenedores. |
| DynamoDB | Base NoSQL para servicios específicos. |
| RDS / Aurora | Base relacional para servicios que requieren SQL. |
| EventBridge | Comunicación basada en eventos. |
| SQS | Cola de mensajes entre servicios. |
| SNS | Publicación y notificación de eventos. |
| CloudWatch | Monitoreo de servicios. |
| IAM | Seguridad y permisos. |

### 9.3 Casos de uso

- E-commerce.
- Plataformas bancarias.
- Sistemas de inventario.
- Aplicaciones empresariales grandes.
- Plataformas con equipos independientes.
- Sistemas que requieren escalado por módulo.

### 9.4 Ventajas

- Servicios independientes.
- Escalabilidad granular.
- Mejor aislamiento de fallos.
- Mayor autonomía de equipos.
- Posibilidad de usar diferentes tecnologías.

### 9.5 Consideraciones

- Mayor complejidad operativa.
- Requiere observabilidad.
- La comunicación entre servicios debe diseñarse cuidadosamente.
- Puede aumentar la dificultad de depuración.
- Requiere una buena estrategia de seguridad.

---

## 10. Arquitectura orientada a eventos

Una arquitectura orientada a eventos permite que los servicios se comuniquen mediante eventos asíncronos.

### 10.1 Flujo general

```text
Servicio A
   ↓
Evento
   ↓
Amazon EventBridge / SNS / SQS
   ↓
Servicio B
   ↓
Acción automática
```

### 10.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon EventBridge | Enruta eventos entre aplicaciones y servicios. |
| Amazon SNS | Publica mensajes a múltiples suscriptores. |
| Amazon SQS | Administra colas de mensajes. |
| AWS Lambda | Procesa eventos. |
| Step Functions | Coordina flujos con múltiples pasos. |
| CloudWatch | Monitorea eventos y ejecuciones. |
| IAM | Controla permisos. |

### 10.3 Casos de uso

- Notificaciones.
- Procesamiento de pedidos.
- Automatización de procesos.
- Integración entre sistemas.
- Procesamiento asíncrono.
- Flujos con varios servicios.

### 10.4 Ventajas

- Bajo acoplamiento entre servicios.
- Mejor tolerancia a fallos.
- Escalabilidad.
- Procesamiento asíncrono.
- Mayor flexibilidad.

### 10.5 Consideraciones

- Puede ser difícil rastrear eventos.
- Requiere buen monitoreo.
- Es necesario definir eventos claramente.
- La consistencia de datos debe diseñarse cuidadosamente.

---

## 11. Arquitectura de analítica de datos

Las arquitecturas de analítica permiten almacenar, procesar, consultar y visualizar grandes volúmenes de información.

### 11.1 Flujo general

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

### 11.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon S3 | Almacena datos en bruto y procesados. |
| AWS Glue | Cataloga, transforma y prepara datos. |
| Amazon Athena | Consulta datos en S3 mediante SQL. |
| Amazon Redshift | Data warehouse para análisis empresarial. |
| Amazon QuickSight | Visualiza datos mediante dashboards. |
| Amazon Kinesis | Procesa datos en tiempo real. |
| IAM | Controla acceso a datos. |
| KMS | Cifra datos sensibles. |

### 11.3 Casos de uso

- Reportes empresariales.
- Inteligencia de negocios.
- Análisis de ventas.
- Métricas de usuarios.
- Procesamiento de logs.
- Dashboards ejecutivos.
- Data lakes.

### 11.4 Ventajas

- Permite analizar grandes volúmenes de datos.
- S3 funciona como almacenamiento escalable.
- Athena permite consultas sin administrar servidores.
- QuickSight facilita visualizaciones.
- Redshift es útil para análisis de alto volumen.

### 11.5 Consideraciones

- Es importante organizar datos correctamente.
- Las consultas pueden generar costos.
- Se deben configurar permisos de acceso.
- La calidad de los datos afecta los resultados.

---

## 12. Arquitectura con inteligencia artificial

AWS también permite construir arquitecturas que integran servicios de inteligencia artificial y machine learning.

### 12.1 Flujo general

```text
Aplicación
   ↓
API o backend
   ↓
Servicio de IA AWS
   ↓
Resultado procesado
   ↓
Usuario
```

### 12.2 Servicios utilizados

| Servicio AWS | Rol dentro de la arquitectura |
|---|---|
| Amazon Bedrock | Permite usar modelos fundacionales e IA generativa. |
| Amazon SageMaker | Crea, entrena y despliega modelos de machine learning. |
| Amazon Rekognition | Analiza imágenes y video. |
| Amazon Comprehend | Analiza lenguaje natural. |
| Amazon Polly | Convierte texto a voz. |
| Amazon Transcribe | Convierte audio a texto. |
| Amazon S3 | Almacena datos, imágenes o archivos. |
| Lambda | Ejecuta lógica de integración. |

### 12.3 Casos de uso

- Chatbots.
- Análisis de imágenes.
- Reconocimiento de texto.
- Análisis de sentimientos.
- Generación de contenido.
- Automatización inteligente.
- Procesamiento de audio.

### 12.4 Ventajas

- Permite integrar IA sin construir modelos desde cero.
- Ofrece servicios administrados.
- Se integra con almacenamiento y APIs.
- Puede automatizar procesos complejos.
- Escala según necesidad.

### 12.5 Consideraciones

- Puede generar costos altos según uso.
- Se debe cuidar la privacidad de datos.
- Requiere evaluar resultados del modelo.
- Es importante controlar permisos y acceso.

---

## 13. Comparación de arquitecturas modernas

| Arquitectura | Servicios principales | Uso recomendado |
|---|---|---|
| Serverless | API Gateway, Lambda, DynamoDB, CloudWatch | APIs, eventos y tráfico variable |
| Jamstack | S3, CloudFront, Route 53, Lambda opcional | Sitios estáticos, blogs y portafolios |
| Tradicional en cloud | EC2, RDS, Load Balancer, VPC | Apps empresariales y migraciones |
| Contenedores | ECR, ECS, EKS, Fargate | Microservicios y apps Docker |
| Microservicios | API Gateway, ECS, Lambda, SQS, SNS | Sistemas grandes y modulares |
| Orientada a eventos | EventBridge, SNS, SQS, Lambda | Automatización y procesos asíncronos |
| Analítica | S3, Glue, Athena, Redshift, QuickSight | Reportes, BI y data lakes |
| Inteligencia artificial | Bedrock, SageMaker, Rekognition, Comprehend | Apps con IA y automatización inteligente |

---

## 14. Servicios más importantes por capa de arquitectura

### 14.1 Capa de entrada

| Servicio | Función |
|---|---|
| Route 53 | Administra DNS y dominios. |
| CloudFront | Distribuye contenido globalmente. |
| API Gateway | Expone APIs. |
| Elastic Load Balancer | Distribuye tráfico hacia servidores o contenedores. |

### 14.2 Capa de cómputo

| Servicio | Función |
|---|---|
| EC2 | Ejecuta servidores virtuales. |
| Lambda | Ejecuta funciones serverless. |
| ECS | Ejecuta contenedores. |
| EKS | Ejecuta Kubernetes administrado. |
| Fargate | Ejecuta contenedores sin servidores administrados. |

### 14.3 Capa de datos

| Servicio | Función |
|---|---|
| S3 | Almacena objetos y archivos. |
| RDS | Base de datos relacional administrada. |
| Aurora | Base relacional optimizada para AWS. |
| DynamoDB | Base de datos NoSQL escalable. |
| Redshift | Data warehouse para analítica. |

### 14.4 Capa de seguridad

| Servicio | Función |
|---|---|
| IAM | Administra identidades y permisos. |
| KMS | Administra claves de cifrado. |
| WAF | Protege aplicaciones web. |
| Shield | Protege contra ataques DDoS. |
| CloudTrail | Registra acciones de cuenta. |

### 14.5 Capa de observabilidad

| Servicio | Función |
|---|---|
| CloudWatch | Monitorea métricas y logs. |
| CloudTrail | Registra actividad. |
| X-Ray | Ayuda a rastrear solicitudes distribuidas. |

---

## 15. Ejemplo de arquitectura moderna combinada

Una aplicación moderna puede combinar varios enfoques:

```text
Usuario
   ↓
Route 53
   ↓
CloudFront
   ↓
Frontend en S3
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
   ↓
CloudWatch
```

### Servicios involucrados

| Servicio | Función |
|---|---|
| Route 53 | Dominio. |
| CloudFront | CDN. |
| S3 | Frontend estático. |
| API Gateway | API pública. |
| Lambda | Backend serverless. |
| DynamoDB | Base de datos NoSQL. |
| IAM | Permisos entre servicios. |
| CloudWatch | Monitoreo. |

### Tipo de arquitectura

Esta arquitectura puede considerarse:

- Jamstack.
- Serverless.
- Basada en APIs.
- Escalable.
- Moderna.
- De bajo mantenimiento.

---

## 16. Buenas prácticas identificadas

Durante el análisis de arquitecturas modernas en AWS se identifican las siguientes buenas prácticas:

- Usar IAM para aplicar el principio de mínimo privilegio.
- Usar CloudWatch para monitorear recursos.
- Elegir arquitectura según el tipo de aplicación.
- Usar S3 y CloudFront para sitios estáticos.
- Usar Lambda y API Gateway para APIs serverless.
- Usar RDS cuando se requiere SQL.
- Usar DynamoDB cuando se requiere escalabilidad NoSQL.
- Usar ECS, EKS o Fargate para contenedores.
- Usar EventBridge, SNS o SQS para comunicación asíncrona.
- Proteger aplicaciones web con WAF.
- Cifrar datos sensibles con KMS.
- Automatizar despliegues con herramientas DevOps.
- Diseñar para disponibilidad y tolerancia a fallos.

---

## 17. Evidencias sugeridas

Para comprobar esta actividad se pueden incluir:

- Captura de AWS Architecture Center.
- Captura de diagramas de arquitectura serverless.
- Captura de servicios como Lambda, S3, EC2, ECS y DynamoDB.
- Captura de una tabla comparativa de servicios por arquitectura.
- Captura de infografías de arquitectura cloud.
- Captura del archivo dentro de la carpeta `docs/`.
- Captura del commit donde se agrega este documento.

---

## 18. Aprendizajes obtenidos

Esta actividad permitió comprender que las arquitecturas modernas no dependen de un solo servicio, sino de la combinación de varios componentes especializados.

Los aprendizajes principales fueron:

- Serverless reduce la administración de servidores.
- Jamstack mejora rendimiento usando CDN y contenido preconstruido.
- EC2 y RDS permiten migrar aplicaciones tradicionales a la nube.
- Contenedores facilitan microservicios y portabilidad.
- EventBridge, SNS y SQS permiten comunicación desacoplada.
- IAM y CloudWatch son servicios transversales en casi cualquier arquitectura.
- La selección de servicios depende del caso de uso, costo, tráfico, seguridad y complejidad.

---

## 19. Conclusión

La identificación de servicios AWS en arquitecturas modernas permite comprender cómo se construyen aplicaciones cloud reales.

AWS ofrece servicios para distintos enfoques: arquitecturas tradicionales en la nube, serverless, Jamstack, contenedores, microservicios, analítica, eventos e inteligencia artificial.

Cada arquitectura tiene ventajas, retos y servicios recomendados. Por eso, es importante seleccionar los servicios de acuerdo con los requerimientos del proyecto.

Este análisis ayuda a comprender que el diseño cloud moderno consiste en combinar servicios especializados para crear soluciones escalables, seguras y eficientes.

---

## 20. Referencias consultadas

- AWS Architecture Center: https://aws.amazon.com/architecture/
- AWS Products: https://aws.amazon.com/products/
- AWS Serverless: https://aws.amazon.com/serverless/
- Amazon S3: https://aws.amazon.com/s3/
- AWS Lambda: https://aws.amazon.com/lambda/
- Amazon API Gateway: https://aws.amazon.com/api-gateway/
- Amazon DynamoDB: https://aws.amazon.com/dynamodb/
- Amazon EC2: https://aws.amazon.com/ec2/
- Amazon RDS: https://aws.amazon.com/rds/
- Amazon ECS: https://aws.amazon.com/ecs/
- Amazon EKS: https://aws.amazon.com/eks/
- Amazon EventBridge: https://aws.amazon.com/eventbridge/
